### 동시성이란
동시성(Concurrency)이란 여러 작업이 같은 자원(데이터, 파일, 메모리 등)에 동시에 접근하거나 실행될 수 있는 상황을 말한다.
예를 들어, 여러 사용자가 동시에 같은 좌석을 예매하거나 같은 계좌를 출금하려는 상황이 대표적이다.

동시성 문제는 다음과 같은 결과를 초래할 수 있다:
- 중복 예매 / 중복 결제
- 데이터 불일치 (Inconsistent State)
- Race Condition (경쟁 상태)
- Lost Update (업데이트 손실)

## 1. Synchronized (서버 단 락)

## 2. DB Lock (비관적 락, Pessimistic Lock)

## 3. Optimistic Lock (낙관적 락)

## 4. Redis Distributed Lock

## 5. 큐 기반 처리 (Message Queue, Kafka 등)