## JPA 연관관계
: 두 도메인이 논리적 의미를 가지며 양쪽을 참조하는 관계

1️⃣ 방향 (단방향, 양방향)
- 관계형 DB에서 방향이라는 개념이 없음. 객체 지향 프로그래밍에서는 참조용 필드가 있는 쪽으로만 참조가 가능

```java
class Member {
	private long id;
    private String username;

    @ManyToOne(fetch = fetchType.LAZY)
    @JoinColumn(name = "team_id", referencedColumnName = "id")
    private Team team; // 팀:멤버 = 1:N, 멤버가 FK를 가지며 연관관계의 주인이 됨
}

class Team {
	private long id;
    private String name;
}
```
- @JoinColumn을 붙이지 않는다면 (필드명_PK이름)이 외래키의 이름이 된다.


- @MappedBy와 @JoinColumn?

JoinColumn은 DB 관점에서 본인이 외래키를 관리하며 상대 테이블의 PK를 명시할때 사용한다.
MappedBy는 특정 연관관계를 나타낼때 사용하는 것은 같고, 연관관계의 주인이 아닌 쪽의 Class 내에서 사용함(주로 양방향, "관련은 있는데 제 외래키는 쟤가 가졌어용")


- @JoinTable

JoinTable은 두 연관관계를 관리할 때 별도의 테이블을 생성하여 관리하는 경우에 사용한다. M:N일 경우
name : Join Table 명
joinColumns : 현재 Entity를 참조하는 FK
inverseColumns : 반대방향 Entity를 참조하는 FK


2️⃣ 연관관계의 주인: 양방향 매핑시 반대편 테이블의 외래키를 관리하는 객체

3️⃣ 다중성: 다대일, 일대다, 일대일, 다대다