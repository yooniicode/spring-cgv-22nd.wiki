# ORM(Object-Relational Mapping)
- 객체 지향 언어(Object-Oriented Langauge)
: 필드와 메서드를 클래스로 캡슐화하여 객체로 사용함

- 관계형 데이터베이스(Relational Database, RDB)
: 데이터 항목 간 사전 정의를 통해, 속성별로 데이터를 나누어 저장

➡️ ORM: 객체 관계 매핑, 객체와 RDB를 매핑하는 기술을 의미
: 객체 지향적인 방식으로 데이터를 다루도록 도와주는 기술

---

1️⃣ 객체와 테이블 매핑

2️⃣ SQL 대신 메서드 호출로 데이터 조작 (save, findById)

3️⃣ 트랜잭션, 변경 감지의 자동 관리(영속성 컨텍스트 활용)

# JPA(Java Persistence API)
: ORM을 사용하여 데이터를 다루는 자바 표준 인터페이스 모음
- Spring Data JPA(단순화된 추상화 계층) > JPA > Hibernate(구현체)

- JPA를 사용하지 않고 JDBC(java database connectivity)를 사용할 경우
: SQL 명시, DB 커넥션, 트랜잭션 & 커밋, 롤백 과정을 손수 작성
➡️ 이는 객체지향적이지 않으며 중복코드가 발생

## JPA 작성
- 클래스 만들어서 애플리케이션을 실행시에 선언만으로 테이블을 설계하고 생성
- JPARepository를 상속받아서 save 메서드를 호출하면 저장할 수 있음
- 이때, @Transactional로 트랜잭션 관리 & 리소스 해제까지 가능

## JPA가 가능한 이유; 영속성 컨텍스트
- EntityManager와 영속성 컨텍스트로 SQL 생성, 트랜잭션 관리, 데이터 변경을 수행
- DB의 데이터를 객체로 표현한 것을 엔티티 → 엔티티 관리를 엔티티 매니저가 수행함
; 단, 영속성 컨텍스트에 영속화된 엔티티만 관리함

### 영속성 컨텍스트
- 엔티티 매니저가 관리하는 엔티티가 저장되는 공간
- 앱과 DB사이에서 객체를 보관하는 가상의 데이터베이스같은 역할
- 식별자 값으로 엔티티를 구분함

- 1차 캐시
1️⃣ 1차 캐시에서 엔티티를 찾음

2️⃣ 없으면 DB에서 조회하여 엔티티 만들어 1차 캐시에 저장(영속상태)

- 변경 감지(Dirty Checking)
: 최초의 상태(스냅샷)를 저장함, 영속성 컨텍스트 flush 시점에 스냅샷과 비교하여 달라질경우 쓰기지연 SQL 저장소에 Update 쿼리 실행

- 쓰기 지연(Write-Behind)
: persist 호출해도 SQL 즉시 실행이 아니라 쓰기 지연 SQL 저장소에 저장, 트랜잭션 커밋 시점이나 flush 시점에 한번에 실행하여 성능을 최적

## 엔티티 생명 주기
1️⃣ 비영속(new/transient); 생성만 하고 저장되지는 않음

2️⃣ 영속(persist); 저장된 상태, 관리되고있음

3️⃣ 준영속(detached); 저장되었다가 분리, 관리끊김

4️⃣ 삭제(removed); 실제 DB 삭제를 요청했을 경우

- JpaRepository의 기본 구현체 > SimpleJpaRepository > EntityManager를 주입받아 사용함
 
