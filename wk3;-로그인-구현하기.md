액세스 토큰만 구현했습니다.. ^^ 구현 코드를 간단하게 설명해보겠습니다.
로그인 이외에도 예약 관련해서 설명해두긴 했는데요, 예약은 되어있는데 그 전에 상영 정보 등록 상영관 등록 이런건 아직 안해뒀습니다 ㅠㅠ..

# 인증/인가 흐름 요약 (Salt + Hash + JWT)

## 0) 주요 구성요소 (어디에 무엇이 있는가)

- **비밀번호 해시/검증**
  - `PasswordSaltService` : 솔트 생성/해시/검증 유틸
  - `UserService.register(...)` : 회원가입 시 솔트 생성 + 해시 저장
  - `SaltAuthenticationProvider` : 로그인 시 DB 사용자 조회 → `saltService.matches(...)`로 검증 → `CustomUserPrincipal` 발급

- **JWT 발급/검증**
  - `JwtTokenProvider`
    - `issueToken(Authentication)` : Access Token 발급
    - `validate(String)` : 토큰 유효성 검사
    - `getAuthentication(String)` : 토큰 → `Authentication` (principal 재구성)

- **필터/예외처리/보안설정**
  - `JwtAuthenticationFilter` : 매 요청마다 헤더에서 토큰 꺼내 검증, `SecurityContext`에 인증 저장
  - `JwtAuthEntryPoint` : 인증 실패 시 통일된 `ApiResponse`로 401 응답
  - `SecurityConfig` : 보안 체인, 공개/보호 URL, 필터/EntryPoint 등록

- **컨트롤러 (토큰 필요)**
  - `@AuthenticationPrincipal CustomUserPrincipal me` 로 로그인 사용자 바로 주입
  - 예: `OrderController.purchase(...)`, `FavoriteMovieController`, `FavoriteTheaterController`, `ReservationController`

---

## 1) 회원가입 (솔트 + 해시 저장)

### 흐름
`POST /auth/register`  
→ `AuthController.register(...)`  
→ `UserService.register(username, rawPwd, name, email)`  
→ `PasswordSaltService.generateSaltBase64()` (솔트 생성)  
→ `PasswordSaltService.hashBase64(rawPwd, salt)` (해시)  
→ `User` 엔티티에 `salt`, `passwordHash` 저장 → `UserRepository.save(...)`

### 역할 요약
- **`UserService.register`**
  - 중복 사용자 검증(아이디/이메일)
  - 솔트 생성, 해시 계산
  - 사용자 저장
- **`PasswordSaltService`**
  - `generateSaltBase64()`: 랜덤 솔트 생성
  - `hashBase64(rawPassword, salt)`: `salt + password`로 해시

---

## 2) 로그인 (솔트+해시 검증 → Authentication 발급 → JWT 발급)

### 흐름
`POST /auth/login`  
→ `AuthController.login(req)`  
→ `AuthenticationManager.authenticate(...)`  
→ **`SaltAuthenticationProvider.authenticate(...)`**

1. `UserRepository.findByUsername(...)` (사용자 조회)  
2. `saltService.matches(rawPwd, user.salt, user.passwordHash)` (검증)  
3. 성공 시 `CustomUserPrincipal` 작성 (권한 포함) → `UsernamePasswordAuthenticationToken` 반환  
   → 컨트롤러로 `Authentication` 돌아옴  
   → **`JwtTokenProvider.issueToken(authentication)`** : Access Token 생성  
   → **응답**: `{ "accessToken": "...", "tokenType": "Bearer" }`

### 역할 요약
- **`SaltAuthenticationProvider`**
  - 스프링 시큐리티의 실제 “로그인 검증” 담당
  - 실패 시 `AuthFailureException`(→ 401 JSON) 던짐
- **`JwtTokenProvider.issueToken`**
  - `sub`(username), `auth`(권한), `iat/exp` 포함해 서명된 JWT 생성

---

## 3) 인증이 필요한 API 호출 (JWT → SecurityContext)

### 흐름
`Authorization: Bearer <access_token>` 헤더로 보호 API 호출  
예: `POST /store/purchase`, `POST /movies/{id}/favorite`, `POST /reservations`

→ **`JwtAuthenticationFilter.doFilterInternal(...)`** (요청마다 실행)

1. 헤더에서 `Bearer ...` 토큰 추출  
2. `JwtTokenProvider.validate(token)`로 유효성 확인  
3. `JwtTokenProvider.getAuthentication(token)` 호출
   - 토큰의 `sub`(username) 기반으로 사용자 재구성 (DB 조회 or 토큰 클레임만 사용)
   - `CustomUserPrincipal` 포함 `UsernamePasswordAuthenticationToken` 생성  
4. `SecurityContextHolder.getContext().setAuthentication(authentication)`  
5. 컨트롤러 진입 시 `@AuthenticationPrincipal CustomUserPrincipal me` 바인딩됨  

→ 컨트롤러 예:
- **주문**: `OrderController.purchase(..., @AuthenticationPrincipal me)` → `orderService.purchase(me.getUserId(), req)`
- **영화 찜**: `FavoriteMovieController.add(..., me)` → `service.add(me.getUserId(), movieId)`
- **영화관 찜**: `FavoriteTheaterController.add(..., me)` → `service.add(me.getUserId(), theaterId)`
- **예매**: `ReservationController.createReservation(..., me)` → `reservationService.createReservation(me, req)`

### 역할 요약
- **`JwtAuthenticationFilter`**
  - 토큰 파싱/검증, 인증 객체 생성, 시큐리티 컨텍스트 채우기
- **각 Controller**
  - `@AuthenticationPrincipal`로 로그인 사용자 주입 받아 서비스에 전달

---

## 4) 인증 실패/미포함 시 응답 (401 JSON 통일)

### 흐름
- 토큰 없음/유효하지 않음 → **`JwtAuthEntryPoint`** 발동  
- `ApiResponse.onFailure(ErrorStatus._UNAUTHORIZED)`로 JSON 응답

### 예시 응답
```json
{
  "isSuccess": false,
  "code": "COMMON401",
  "message": "인증이 필요합니다."
}
```

### 역할 요약

- JwtAuthEntryPoint
  - 스프링 디폴트 메시지 대신, 401 반환

---

## 5) SecurityConfig (보안 체인)

```java
http
  .csrf(csrf -> csrf.disable())
  .sessionManagement(sm -> sm.sessionCreationPolicy(STATELESS))
  .authorizeHttpRequests(auth -> auth
      .requestMatchers("/auth/**", "/swagger-ui.html", "/v3/api-docs/**", "/swagger-ui/**").permitAll()
      .anyRequest().authenticated()
  )
  .exceptionHandling(ex -> ex.authenticationEntryPoint(jwtAuthEntryPoint))
  .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class);
```

- 공개 엔드포인트: /auth/**, /swagger-ui**, /v3/api-docs/**
- 나머지: 인증 필요

--

## 6) 예매/주문/찜 — 핵심 흐름

### 6-1) 매점 구매 (환불 X)

`POST /store/purchase` (토큰 필요)

1. `OrderController.purchase(req, me)`
2. `OrderService.purchase(me.getUserId(), req)`

   * 상품 재고/가용성 검증 → `Product.decreaseStock(...)`
   * `UserOrder`(주문) 생성, `OrderDetail` 저장
   * `Payment` 생성(`PENDING/RESERVED/SUCCESS` 중 정책에 맞춰)
   * 주문 상태 업데이트
3. 응답: `PurchaseResponseDto`

### 6-2) 영화 찜

`POST /movies/{movieId}/favorite` (토큰 필요)

1. `FavoriteMovieController.add(movieId, me)`
2. `FavoriteMovieService.add(me.getUserId(), movieId)`

   * 중복 찜 방지 → 존재하지 않으면 저장

### 6-3) 영화관 찜

`POST /theaters/{theaterId}/favorite` (토큰 필요)

1. `FavoriteTheaterController.add(theaterId, me)`
2. `FavoriteTheaterService.add(me.getUserId(), theaterId)`

### 6-4) 예매 생성/조회/취소

* 생성 `POST /reservations` (토큰 필요)

  * `ReservationService.createReservation(me, req)`
  * 좌석 중복/상영회차 일치 검증, 예약좌석 저장, 총액 계산
* 조회 `GET /reservations/{id}` (토큰 필요)

  * 소유자 검증(내 것만 조회)
* 취소 `DELETE /reservations/{id}` (토큰 필요)

  * 소유자 검증 후
  * **`ReservationSeat` 삭제로 좌석 점유 해제(재판매 가능)**
  * `reservation.cancel()`로 상태 전이

---

## 7) 에러/응답 규격 (ApiResponse)

* **성공**

  * `ApiResponse.onSuccess(SuccessStatus._OK, result)`
* **실패**

  * `ApiResponse.onFailure(ErrorStatus.XYZ, "커스텀 메시지")`
* **GlobalExceptionHandler**

  * Validation, 변환 에러, NotFound 등 공통 처리
* **AuthFailureException → JwtAuthEntryPoint → 401 응답** 경로로 통일

---

## 8) 사용 예시 (curl)

### 로그인 → 토큰 발급

```bash
curl -X POST http://localhost:8080/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"yoonji","password":"***"}'
# {"accessToken":"...","tokenType":"Bearer"}
```

### 토큰으로 예매 생성

```bash
curl -X POST http://localhost:8080/reservations \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
        "screeningId": 123,
        "screeningSeatIds": [1,2]
      }'
```

---

## 기타 트러블슈팅

* **EntryPoint 미등록** → 인증 실패 메시지가 스프링 기본 문구로 나옴
  → `exceptionHandling().authenticationEntryPoint(jwtAuthEntryPoint)` 등록
* **`@AuthenticationPrincipal`이 null**
  → `JwtTokenProvider.getAuthentication()`에서 principal을 **`CustomUserPrincipal`** 로 구성하도록 수정
* **ENUM/컬럼 타입 불일치로 인한 1265 에러**
  → `@Enumerated(EnumType.STRING)` + DB `VARCHAR(20)` 권장
  → 주문 상태(`OrderStatus`)와 결제 상태(`PaymentStatus`) 분리
* **취소 후 좌석 재판매**
  → `ReservationSeat` 삭제로 점유 해제 (`isCancelled` 플래그 도입 검토했으나 굳이 취소된 좌석을 조회할 것 같진 않더라고요..)


