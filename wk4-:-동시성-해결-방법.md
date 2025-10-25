### 동시성이란
“여러 스레드(또는 프로세스)가 동일한 자원(메모리, DB 데이터 등)에 동시에 접근하거나 수정할 때 발생하는 비정상적인 상태”

동시성 문제는 다음과 같은 결과를 초래할 수 있다:
- 중복 예매 / 중복 결제
- 데이터 불일치 (Inconsistent State)
- Race Condition (경쟁 상태)
- Lost Update (업데이트 손실)

## 1. Synchronized (서버 단 락)
synchronized를 사용해 문제를 해결하는 방법이다. 
```java
public synchronized void decrease(Long id, Long quantity) {
    Stock stock = stockRepository.findById(id).orElseThrow();
    stock.decrease(quantity);
    stockRepository.saveAndFlush(stock);
}
```
- synchronized는 JVM 단위의 모니터 락으로, 단일 애플리케이션 인스턴스 내에서만 유효하다.
- 단, 멀티 서버 환경(예: 서버 2대 이상) 에서는 각 서버마다 별도 메모리를 사용하므로 서버 간 락이 공유되지 않아 동시성 문제가 여전히 발생한다.
- @Transactional 애노테이션과 함께 사용 시, 트랜잭션 커밋 전에는 DB 반영이 완료되지 않으므로, 다른 스레드가 이미 변경된 데이터를 읽는 경우가 생길 수 있음


## 2. DB Lock (비관적 락, Pessimistic Lock)
비관적 락은 트랜잭션 시작 시점에 해당 row를 잠금(lock)하여 다른 트랜잭션이 해당 row를 수정하거나 읽는 것을 차단
- 데이터베이스의 table, row에 락을 걸어서 스레드에 접근하지 못하도록 해서 동시성 이슈를 해결
- SpringDataJpa에서는 Pessimistic Lock @Lock 애노테이션을 사용하여 구현할 수 있음
```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("select s from Stock s where s.id = :id")
Optional<Stock> findByIdWithPessimisticLock(Long id);
```

- findByIdWithPessimisticLock 을 이용해서 stock을 조회할 수 있다.
- 비관적 락은 데이터 정합성을 보장하는 대신에 조회할 때 매번 락을 사용하므로 데이터베이스 부담

## 3. Optimistic Lock (낙관적 락)
- 스레드에서 데이터에 접근할 때 version을 가지고 접근
```java
@Version
private Long version;
```

- 스레드A, 스레드B가 동시에 version이 1인 데이터에 접근한 경우 스레드A가 작업을 완료하여 데이터를 변경하면 version은 2로 변경, 스레드B가 가지고 있는 version에 변경이 발생했으므로 스레드B는 새로운 version의 데이터를 조회한다.
- SpringDataJpa에서는 Optimistic Lock도 @Lock 애노테이션을 사용해 구현할 수 있다. 
- findByIdWithOptimisticLock 을 이용해서 stock을 조회할 수 있다.
- jakarta.persistence의 @Version 애노테이션을 사용해 version 필드를 Stock 객체 필드에 추가해야 함
- 낙관적 락은 비관적 락이랑 달리 version에 변경이 감지됐을 때 재요청을 하므로 재요청하는 로직도 직접 작성해야 함
- 충돌 발생 시 OptimisticLockException이 발생하며, 이를 catch 후 재시도 로직을 작성해야 하는데, 재시도 로직이나 트랜잭션 제어를 별도 Facade(Service) 계층에서 처리한다.
```java
@Service
public class OptimisticLockStockFacade {
    @Transactional
    public void decrease(Long id, Long quantity) {
        try {
            stockService.decreaseWithOptimisticLock(id, quantity);
        } catch (OptimisticLockException e) {
            // 재시도 로직 (ex: 재귀 호출 or for loop)
        }
    }
}
```
- 비관적 락보다 성능이 좋은 편이나, 버전 충돌이 잦으면 비관적 락보다 성능이 떨어질 수 있음.

## 4. Redis Distributed Lock
분산 환경(멀티 서버) 에서 자원 접근을 제어하기 위해 Redis를 활용.

### 1. Lettuce 기반 구현
- SETNX 명령어(SET key value NX PX 3000)를 이용한 직접 구현 + spin lock 방식을 사용함
- 특징: 여러 서버가 하나의 Redis에 접근하므로 서버 간 락 공유 가능
- 성능이 빠르고 확장성 높음
- 다만, Redis 장애 시 위험 (예: 락이 풀리지 않음) 하고 spin lock에서 lock 획득할 때까지 요청하는 로직을 작성해야한다.
```java
@Component
public class RedisLockRepository {

    private final RedisTemplate<String, String> redisTemplate;

    public RedisLockRepository(RedisTemplate<String, String> redisTemplate) {
        this.redisTemplate = redisTemplate;
    }

    // 락 획득 시도 (SETNX 명령어 활용)
    public Boolean lock(Long key) {
        return redisTemplate
                .opsForValue()
                .setIfAbsent(generateKey(key), "lock", Duration.ofMillis(3000));
    }

    // 락 해제 (해당 키 삭제)
    public Boolean unlock(Long key) {
        return redisTemplate.delete(generateKey(key));
    }

    // key를 문자열로 변환 (Redis key 규칙 통일)
    private String generateKey(Long key) {
        return key.toString();
    }
}
```

```java
@Component
@RequiredArgsConstructor
public class LettuceLockStockFacade {

    private final RedisLockRepository redisLockRepository;
    private final StockService stockService;

    public void decrease(Long id, Long quantity) throws InterruptedException {

        // 락 획득 실패 시 100ms 대기 후 재시도
        while (!redisLockRepository.lock(id)) {
            Thread.sleep(100);
        }

        try {
            // 락을 획득한 스레드만 재고 감소 로직 수행
            stockService.decrease(id, quantity);
        } finally {
            // 작업 완료 후 반드시 락 해제
            redisLockRepository.unlock(id);
        }
    }
}
```
### 2. Reddison 기반 구현
- 별도 라이브러리(redisson-spring-boot-starter) 필요.
- Pub/Sub 기반 Lock을 사용하여 Spin Lock보다 부하가 적음.
- 스레드A가 락을 해제하면 Redis 채널에 메시지를 보내고, 대기 중인 스레드B가 이를 수신하여 락 획득 시도.

- Redis 부하가 적고 효율적.
- 재시도 및 만료시간 관리 자동화.
- 구현 복잡도 높음.
- 별도 라이브러리 필요.

