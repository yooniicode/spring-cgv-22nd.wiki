# ORM(Object-Relational Mapping)
- 객체 지향 언어(Object-Oriented Langauge)
: 필드와 메서드를 클래스로 캡슐화하여 객체로 사용함

- 관계형 데이터베이스(Relational Database, RDB)
: 데이터 항목 간 사전 정의를 통해, 속성별로 데이터를 나누어 저장

➡️ ORM: 객체 관계 매핑, 객체와 RDB를 매핑하는 기술을 의미
: 객체 지향적인 방식으로 데이터를 다루도록 도와주는 기술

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
 