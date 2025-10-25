🔐 인증/인가 (Auth)

AuthController에서 로그인/회원가입 로직을 개선하며,
ApiResponse를 활용한 통합 응답 구조로 리팩토링했다.

JwtTokenProvider를 Duration 기반(Duration accessTokenValidity)으로 수정하여
application.yml에서 "30m", "1h"처럼 직관적으로 설정 가능하게 변경했다.

JWT 예외 처리 로직을 JwtAuthEntryPoint로 분리하고,
ObjectMapper를 직접 new로 생성하지 않고 Spring Bean 주입 방식으로 변경했다.

잘못된 토큰 처리 시 GeneralException을 발생시키고,
로그(Slf4j)를 활용해 명확히 원인을 남기도록 개선했다.

JwtAuthenticationFilter에서는 Empty String 케이스까지 고려하고,
Authorization 헤더 로그를 상세히 남기도록 수정했다.

🎬 영화 / 즐겨찾기(FavoriteMovie)

FavoriteMovieService에서 existsByUser_UserIdAndMovie_MovieId 체크 순서를 변경했다.
→ 유저/영화 존재 여부를 먼저 검증하고, 그다음 중복 여부를 확인하도록 수정함.
→ 잘못된 ID가 들어와도 조용히 성공하는 문제 해결.

중복 즐겨찾기 시 ALREADY_FAVORITED 예외(HttpStatus.CONFLICT)를 추가.

@Transactional(readOnly=true)를 클래스 단에 두는 대신,
메서드 단위로 읽기/쓰기 트랜잭션을 명확히 구분하는 방식이 더 낫다는 리뷰를 반영.

🧾 주문(Order) & 동시성 처리

재고 차감 로직(p.decreaseStock())에서 동시성 문제 가능성을 발견.
→ @Lock(LockModeType.PESSIMISTIC_WRITE)을 ProductRepository에 추가하여 DB 차원의 락을 적용.
→ 동시에 여러 스레드가 같은 상품 재고를 수정해도 안전하게 처리 가능.

OrderDetail 객체는 new 대신 @Builder를 사용하도록 리팩토링하였다.

🎸 이외에.. 
SecurityConfig에 CORS 설정을 추가 (CorsConfigurationSource).

@RequiredArgsConstructor를 통한 의존성 주입 리팩토링 → 불필요한 생성자 제거.

Controller 단 @RequestMapping 대신 전체 경로를 명시하는 구조의 장단점을 학습.
→ IDE 전역 검색 시 이점이 있다는 리뷰를 통해 설계적 관점을 배움.

Lombok 사용 시 @AllArgsConstructor + @Builder 중복 정의는 불필요함을 확인.

record DTO에 @NotBlank, @Schema 등 validation 및 문서화를 병행하여 안정성과 Swagger 문서 품질을 높임.

단순히 "동작하는 코드"를 넘어서, 동시성·보안·확장성을 고려한 설계가 중요하다는 걸 배웠다.
코드 리뷰를 통해 "왜 이렇게 해야 하는가?"를 명확히 이해하면서 팀 협업 시의 코드 품질 기준을 배울 수 있었다.
평소 지나쳤던 디테일을 실무적으로 익힌 미션이었다.
작은 리뷰 하나하나가 결국 더 읽기 쉽고 안전한 코드로 이어진다는 걸 체감했으니 더 꼼꼼하게 해야할텐데 .. ..(ㅜㅜ)