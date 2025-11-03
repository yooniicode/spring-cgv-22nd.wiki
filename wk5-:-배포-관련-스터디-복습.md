# Docker
- 애플리케이션, 라이브러리, 설정을 하나의 컨테이너로 묶어 실행 환경을 통일시켜주는 기술
- 컨테이너: 가볍고 독립적인 실행 환경으로 외부 환경에 영향을 받지 않음

### 가상 머신과의 차이점
- 가상 머신은 운영 체제 위의 하이퍼바이저, 그리고 다른 OS로 동작함 (완전한 OS 단위 격리)
  - 단, 부팅 속도가 느리고 여러 운영체제를 돌릴 수 있다.
- Docker는 OS 위에서 커널을 공유하여 프로세스 단위의 격리를 도와줌
  - 단, 가볍고 즉시 실행이 가능하다. 

### 이식성
- 운영 체제에 구애받지 않고 동일한 환경에서 실행된다는 장점이 있음

### Daemon
- 도커의 엔진, 서버 프로그램을 말함
- 컨테이너 생성, 실행, 중지, 이미지 관리등의 일을 담당한다
- 백그라운드에서 대기한다

### 컨테이너
- 격리된 공간에서 프로세스가 동작하는 기술이며 VM(가상 머신)의 성능 문제로 프로세스를 격리하는 방식을 채택함
- CPU나 메모리는 프로세스가 필요한 만큼만 사용하며, 성능적 손실이 없다는 점이 특징이다.

### 이미지
- 컨테이너 실행에 필요한 파일, 설정값을 포함하며 상태값을 가지지 않고 변하지 않는다.
- 이미지를 실행한 상태 = 컨테이너
- 같은 이미지로 여러 컨테이너를 생성할 수 있고, 컨테이너의 상태가 변하여도 이미지는 그대로

### Dockerfile
- 이미지를 만들기 위해 DSL 언어를 이용해 이미지 생성 과정을 적은 것

``` Dockerfile
FROM openjdk:17-jdk-slim # 이미지 지정
WORKDIR /app # 작업 디렉토리 설정
COPY build/libs/*.jar app.jar # 로컬의 jar 파일을 복사
ENTRYPOINT ["java", "-jar", "app.jar"] # 자동으로 실행할 명령을 지정
```

## 도커의 장점
1. 애플리케이션 배포를 간단하게
2. 테스트 및 개발을 일관된 환경에서
3. 마이크로서비스 아키텍처
   - 여러개의 독립된 서비스들이 협력해 동작하는 아키텍처에서 컨테이너 단위로 분리하여 관리 가능
4. 클라우드 환경
   - 클라우드 서비스에서 컨테이너 오케스트레이션을 활용할때 도움을 준다
5. 애플리케이션과 의존성 관리

# AWS로 배포하기
- 프리티어 정책이 바뀌면서 새로 가입한 계정에서 냅다 돈을 내야하게 생겼다!1! ㅜㅜ

### VPC
- 가상 네트워크, 아파트 단지(..)에 해당함
### 서브넷
- VPC 안의 네트워크 구역, 아파트 층에 해당함
- public, private 등으로 분리할 수 있다.
### EC2
### 보안 그룹
- 어떤 포트를 허용할지 정하는 방화벽
- 최소 구성이 안전함(22, 80, 443, 3306 - EC2 보안그룹이나 IP를 허용)

### RDS
- AWS에서 제공하는 관리형 DB 서비스
1. 단일 AZ DB 인스턴스 배포
  - 저렴하고 빠르지만, 장애 발생시 DB 다운
2. 다중 AZ DB 인스턴스 배포
  - DB 2개의 가용영역에 존재함(하나는 기본, 하나는 대기)
  - 기본 인스턴스 장애시 다른 인스턴스가 fallover로 전환
  - 서비스 중단이 치명적인 환경에서 사용
3. 다중 AZ DB 클러스터 배포
  - 비용이 제일 비쌈, 3개의 인스턴스(1개 쓰기, 2개 읽기)
  - 장애 조치에 유용하고 읽기 부하를 분산 가
 
### Route53
- aws에서 제공하는 DNS
- DNS: 사람이 읽을 수 있는 주소를 IP로 변환하는 시스템
- 도메인 등록, 호스팅, 부하 분산 등의 트래픽 라우팅 처리 가능
- 호스팅 영역: 레코드의 컨테이너, 레코드에는 특정 도메인과 하위 도메인의 트래픽을 라우팅하는 방식에 대한 레코드들의 정보를 모아놓은 것(A/AAAA, CNAME, TXT, MX, CAA 등)

- 퍼블릭 호스팅
- 프라이빗 호스팅(VPC 내부)
- Split-Horizon DNS
  - 내/외부 네트워크에 따라 동일 도메인을 다른 DNS로 분리하는 방식이며 특정 도메인 단위로도 분리가 가능함

### ALB(application load balancer)
- 개방형 시스템간 상호 연결(OSI) 모델의 일곱번째 계층 == 애플리케이션 계층에서 작동함
- 우선순위에 따라 리스너 규칙을 평가해 적용할 규칙을 결정한 다음 규칙 작업의 대상 그룹에서 대상을 택한다
1. 요청을 보내면 DNS 주소를 응답
2. 들어온 요청을 Target Group 단위로 나누어 보냄 (Blue, Green)
  - 누가 살아있는지 Health Check 후 정상 인스턴스로 트래픽을 보냄
3. Availability zone 1, 2 각 가용영역의 인스턴스를 인식해 부하를 분산
  - 한 리전에 장애가 발생해도 다른 존으로 트래픽을 자동 전환함
4. ALB가 타겟 그룹안의 인스턴스에 대해서도 Health Check

---

## 수동 배포

```yml
spring:
  datasource:
    url: ${DB_URL}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
```

- env, yml, dockerfile 적어준다.
```Dockerfile
FROM openjdk:17
ARG JAR_FILE=/build/libs/*.jar
COPY ${JAR_FILE} app.jar
ENTRYPOINT ["java","-jar", "/app.jar"]
```

- 여러개의 컨테이너를 띄울때 docker compose를 쓰게 된다.
- 레디스, mysql, 그라파나 등등 필요할때 ... ^^

### 로컬에서 빌드 후 배포
```Shell
./gradlew bootJar // jar로 패키징, 앞에 clean 붙이면 클린빌드
```
```bash
docker build -t [본인도커아이디]/[리포지토리명] .
docker images // 도커 이미지가 잘 생성 되었는지 확인 가능합니다.
docker push [본인도커아이디]/[리포지토리명]
```

- 이후 ec2 접근하여
```bash
sudo apt update
```

- 스왑메모리? ram이 모자라기 때문에 디스크 공간을 이용하여 부족한 메모리를 대체하는 것

```bash
# swapfile 메모리를 할당
sudo dd if=/dev/zero of=/swapfile bs=128M count=16

# swapfile 권한 세팅 (READ, WRITE)
sudo chmod 600 /swapfile

# swap 공간 생성 (Make swap)
sudo mkswap /swapfile

# swap 공간에 swapfile 추가하여 즉시 사용할 수 있도록
sudo swapon /swapfile

# /etc/fstab vi 에디터 열기
sudo vi /etc/fstab

# 파일의 맨 끝 다음줄에 아래 명령어 작성
/swapfile swap swap defaults 0 0
```

- 이후 free 명령어로 할당 확인 가능

### 도커 설치 및 pull 후 실행

sudo docker pull [본인도커아이디]/[리포지토리명]
sudo docker run -d --name test -p 80:8080 [본인도커아이디]/[리포지토리명]

- ec2의 80번 포트를 8080으로 연결하는 것 !!

### Docker compose 기반 배포
```yml
services:
  app:
    image: [본인도커ID]/[리포지토리명]:latest
    container_name: test
    ports:
      - "80:8080"
    env_file: .env
    restart: unless-stopped
```
이렇게 하면 실행방법이 변경된다.. 
```bash
docker compose up -d // docker-compose.yml 파일에 적힌 컨테이너들을 실행
docker compose ps // compose로 올라간 컨테이너 상태를 볼 수 있습니다.(여러개)
docker compose logs -f //실시간 로그를 확인
```
---
# CI/CD 구현
- 수동 배포의 비효율때문에 도입, 개발한 코드를 빌드-테스트-배포까지 하는 파이프라인

### Pipeline
- all-in-one ; 빌드~배포를 하나로 처리
- split pipeline ; 안정적이고 재사용 가능하나 설정 복잡
- environment 기반 배포 ; 환경별로 dev, staging, prod 등과 같이 분리

### 빌드 캐시 최적화
- 클린빌드는 비효율적이므로 gradle cache, docker layer의 caching을 활용할 수 있다.
```
- name: Cache Gradle
  uses: actions/cache@v4
  with:
    path: ~/.gradle/caches
    key: ${{ runner.os }}-gradle-${{ hashFiles('**/*.gradle*') }}
```

### 헬스체크 및 알림 연동
(8398a7/action-slack, rtCamp/action-slack-notify) 등으로 가능하다.

# github Actions
## event 기반 트리거
- push(코드 푸시)
- pull request(생성, 업데이트)
- schedule(cron형식)
- workflow dispatch(수동 실행)
- release(릴리스 실행)
- workflow_call(타 workflow 호출)
- repository_dispatch(외부 시스템 트리거와 연동시 사용(terraform, jenkins))

## runner
- 가상 환경인 runner에서 작동하는데
1. 호스팅 runner(깃헙 제공 가상머신, ubuntu-latest/windows-latest)
2. 셀프 호스팅 runner(사용자의 서버에서 실행)

ubuntu-latest에서 build → self-hosted runner (EC2)에서 deploy 하는 경우도 많다고 한다

- 멀티 환경 빌드
java 버전 모두에서 빌드되는지 확인하려면 matrix strategy를 쓰면 된다고 한다
```
jobs:
  build:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        java: [17, 21]
        os: [ubuntu-latest, windows-latest]
    name: Build with Java ${{ matrix.java }} on ${{ matrix.os }}
```

---
# 무중단 배포
## In-place 배포
- 중지한 후 새 버전으로 교체하는 것
- 중단 시간(다운타임)이 발생함, 버전 롤백시에도 다운타임 발생.

## 롤링 배포
- 인프라를 완전히 교체하여 이전버전을 새 버전으로 천천히 교체하는 배포 전략
- 여러 개의 서버 인스턴스가 있을 때 사용할 수 있는 방식
- 다운타임 최소화

- 무중단 배포가 가능하며, 문제 발생시 해당 서버만 롤백 가능하다
- 블루/그린 배포환경보다 빠름
- 새버전과 구버전의 호환성 문제가 발생할 수 있음
- 이전 버전과 새버전의 격리가 없어 롤백시 복잡함

## 블루/그린 배포
- 다른 버전을 실행하는 환경 간에 트래픽을 이동하여 릴리스하는 방식
- 블루(현재), 그린(새 버전) 이라고 할때 그린에서 테스트를 한 후 트래픽을 블루 > 그린으로 전환한다
- 블루, 그린 중에 하나만 프로덕션 되는 것(롤링과 차이)

- 하나만 서비스되어 버전관리 문제를 방지할 수 있음
- 운영 환경에 영향 없이 실제 서비스 환경으로 새 버전 테스트 가능, 롤백 빠름

## 카나리 배포
- 이전과 신규를 모두 배포하고 트래픽을 비율로 서서히 조정하는 방법
- AB 테스트에 활용

## Shadow 배포
- 오류가 치명적인 경우에 쓸 수 있는 배포 방식
- 기존, 새로운 버전에 2번 트래픽을 보냄
- 새 버전은 DB나 유저에게 영향을 주지 않으며, 결과만 로그에 남기는 등의 기록을 함
- 기존 버전과 로그를 비교하여 나중에 새 버전으로 옮기는 방

