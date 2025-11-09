Welcome to the spring-cgv-22nd wiki!

### 서비스 아키텍쳐
<img width="1126" height="672" alt="Frame 3" src="https://github.com/user-attachments/assets/c585599a-a0fc-406d-ad91-c0b4c506345c" />

### k6로 병목 분석하기
<img width="897" height="334" alt="image" src="https://github.com/user-attachments/assets/b25d9817-a2b4-4d5f-9e96-c8856a755b07" />

- 토큰 만료로 인증 실패때문에 후반부에 오류율이 높아졌는데 이걸 무시하고 .. 본다면
- p95가 60초에 도달하면서 실패율이 높아진걸 봐서, waiting이 높을 가능성이 크다. 
- 실패 대부분이 클라이언트 타임 아웃이라, 서버가 처리 슬롯을 못내주고 대기하다가 타임아웃 시켰을 가능성이 높다고 봤다.

1. 애플리케이션 스레드 풀(Tomcat) 포화 → 큐에 쌓였다가 타임아웃
2. DB 커넥션 풀(Hikari) 포화 → 커넥션 대기 → 타임아웃
3. DB 자체 슬로우/락 → 앱에서 TTFB↑ → 타임아웃
* 사용자가 웹 페이지를 요청한 시점부터 서버로부터 첫 번째 바이트의 데이터를 받기까지 걸리는 시간을 측정하는 웹 성능 지표
(프록시/소켓 문제가 주원인이면 5xx/502/504/499가 더 도드라지거나 connecting/tls 지연이 커져야 할거라고 생각했다)

<img width="883" height="329" alt="image" src="https://github.com/user-attachments/assets/408a661d-cb7c-4ef4-9fca-26cd1ecab56b" />
혹시 몰라서 한번 더돌려봣다.. ㅎㅎ 스레드/DB 커넥션 문제인 것 같다~!

