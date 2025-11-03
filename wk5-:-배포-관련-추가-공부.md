# bastion host
- 프라이빗 서브넷의 서버들에 직접 접속이 불가능할때 사용하는 보안용 점프 서버
- 운영 서버는 접근 불가능해야하지만, 관리자는 접속해야 하기 때문에... 

- public subnet에 배치하는 것이 일반적임
- 22번 포트를 특정 ip에 허용하고, root 로그인 제한, MFA나 인증 등을 넣어야 작동하도록 잠금 수준 높음
- private subnet의 인스턴스에는 외부 공개 ip가 없기 때문에, bastion host에서만 ssh를 허용하도록 security group을 짠다.

- 나중에 규모 커지면 bastion host 없이 SSM Session Manager로만 접속하는 경우도 있다고 한

# subnet
- VPC IP 대역을 쪼개서 나누는 것
10.0.1.0/24 → 웹서버들
10.0.2.0/24 → DB서버들
이런느김.. ㅎ

## private subnet vs public subnet
- 그 서브넷의 라우팅 테이블이 인터넷 게이트웨이(IGW)로 나갈 수 있으면 Public Subnet
- DB 서버, 내부 API 서버, 캐시 서버, 내부 백엔드, 내부 메시지 큐 등은 private subnet을 주로 이용하는데, 인바운드는 차단하고 아웃바운드로는 내보낼 수 있다. 
- NAT Gateway, NAT Instance로 우회 가능 : 이 인스턴스들이 밖으로 나가야 할 때(예: apt update, 외부 API 호출, S3 업로드 등)는 NAT를 통 허용

## NAT
###  NAT Gateway
: AWS가 제공하는 매니지드 서비스.
: 고가용성/확장성 자동이며 운영관리가 편하다(대신 돈낸다)
- NAT Gateway는 Public Subnet에 배치하고, Private Subnet의 Route Table에 0.0.0.0/0 -> NAT Gateway로 걸면 외부로 나갈때 NAT GW를 통해 나가게 된다.

### NAT Instance
- 직접 EC2 한 대를 세워서 NAT 역할을 하게 만드는 방식 (옛날 방식)
- 장점: 저렴하다, 트래픽 컨트롤 다양하게 가능.
- 단점: 직접 관리해야 함. 인스턴스가 죽으면 NAT도 같이 죽음. 스케일링/이중화 직접 구현해야 함.
- 근데 요즘은 운영 부담 때문에 NAT Gateway를 더 많이 쓴다

## subnet CIDR(Classless Inter-Domain Routing)
- IP 주소 / 마스크 길이 ; 10.0.1.0/24
- 네트워크 시작 주소가 10.0.1.0이고 앞 24비트가 네트워크 부분임을 말함
- 남은 8비트는 호스트 부분, 2^8 = 256개의 주소 범위. (실제로 몇개는 예약이라 대략 250개)

10.0.0.0/16 은 10.0.0.0 ~ 10.0.255.255
10.0.1.0/24 은 10.0.1.0 ~ 10.0.1.255

### VPC와 서브넷 관계
- 먼저 VPC 대역을 잡는다. 예: 10.0.0.0/16
- 그 안에서 서브넷 대역을 잘라 쓴다.
10.0.1.0/24 → Public Subnet A (AZ1)
10.0.2.0/24 → Private Subnet A (AZ1)
10.0.11.0/24 → Public Subnet B (AZ2)
10.0.12.0/24 → Private Subnet B (AZ2)

- 서브넷끼리 CIDR이 겹치면 안 된다.
- 10.0.1.0/24랑 10.0.1.0/25 이런 식이면 안됨 !! 
- 한 서브넷은 반드시 한 AZ(예: ap-northeast-2a) 안에만 존재한다.
- Subnet은 리전 전체가 아니라 "리전의 특정 가용영역"에 바인딩된다.
- 그래서 고가용성을 위해 같은 종류의 subnet을 AZ마다 하나씩 만든다. (public-a / public-b / private-a / private-b 이런 식)

- 왜 맨날 /24만 쓸까?
AZ마다 public/private로 한 세트씩 나눠도 충분히 넉넉한 경우가 많으며
VPC를 /16 같은 넉넉한 범위로 잡아두면 /24짜리 subnet을 계속 추가 가능하니까 쓴다한다.

---
<img width="550" height="406" alt="image" src="https://github.com/user-attachments/assets/d4a25609-a991-40a1-9599-8c7b09a10385" />
# 으악!!! ㅠㅠ

## 고민해볼것

### 빌드, 테스트, 배포 프로세스 간의 단위 구분
- 실습에선 다 합쳐놓긴 했는데 너무 길다 !!
- Build/Test와 Deploy는 분리해두는 것이 좋을 것 같다.
  - 빌드에서는 이미지/아티팩트까지, 배포 단계에서는 환경별 전략(blue-green/canary/승인) + 시크릿/권한?
  - 그러면 같은 이미지로 환경별로 배포가 가능할거고 장애가 발생했을때 이미지만 바꿔끼면 되는거 아닌가

- .github/workflows/build.yml — 이미지 빌드/푸시만
- .github/workflows/deploy.yml — 특정 태그 배포만? (빌드 성공시 자동 트리거 하도록)
- 재사용하는 워크플로우도 있으면 좋을 것 같음: .github/workflows/reuse-deploy.yml (workflow_call)

## 장애시 롤백 전략
- 최근 릴리스 보관해두는게 나으려나 .. 
배포 기준은 repo@sha256:<digest>(불변) 해두고
GitHub Release(또는 artifacts)에 image_digest와 메타 저장

- 롤백용 워크플로우도 작성해야 한다 (헬스체크 후 롤백)

- 쿠버네티스는 자가치유 기능이 있다고 한다. & 점진적 롤아웃, 자동 롤백 등

## Workflow 간 의존성 (workflow_call로 재사용)
여러 레포/서비스가 같은 배포 절차를 공유할 때
환경별로 같은 템플릿을 쓰되 입력값만 바꿀 때

- digest가 멀까
  - 같은 이미지에 여러 태그를 붙일 수 있는데, 그중 하나로 달 수 있는 digest(@sha256:…)는 내용이 고정된 불변 식별자라 롤백/재현에 최적이다!

```yml
      type=raw,value=latest
      type=date,format=YYYYMMDD-HHmm
      type=sha,format=short
      # Git 태그(v1.2.3)로 빌드할 때만 아래가 생성됨
      type=semver,pattern={{version}},prefix=v
```

- 다시 재사용으로 넘어와서 .. 
```yml
# .github/workflows/reuse-deploy.yml
name: reuse-deploy
on:
  workflow_call:
    inputs:
      environment:
        required: true
        type: string
      image_ref:
        required: true
        type: string
    secrets:
      SSH_HOST:
        required: true
      SSH_USER:
        required: true
      SSH_KEY:
        required: true
      IMAGE_NAME:
        required: true
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment }}
    steps:
      - uses: actions/checkout@v4
      - name: Deploy
        uses: appleboy/ssh-action@v1.2.0
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USER }}
          key: ${{ secrets.SSH_KEY }}
          script: |
            set -euo pipefail
            cd /home/${{ secrets.SSH_USER }}/cgvclone
            # image_ref는 :tag 또는 @digest
            sed -i "s#^\(APP_IMAGE=\).*#\1${{ secrets.IMAGE_NAME }}${{ inputs.image_ref }}#g" .env || true
            docker compose pull
            docker compose up -d
```

- 이걸 호출할때
```yml
# .github/workflows/deploy-prod.yml
name: deploy-prod
on:
  workflow_dispatch:
    inputs:
      image_ref:
        description: ":tag or @sha256:digest"
        required: true
jobs:
  call-reuse:
    uses: ./.github/workflows/reuse-deploy.yml
    with:
      environment: production
      image_ref: ${{ github.event.inputs.image_ref }}
    secrets:
      SSH_HOST: ${{ secrets.SSH_HOST }}
      SSH_USER: ${{ secrets.SSH_USER }}
      SSH_KEY:  ${{ secrets.SSH_KEY }}
      IMAGE_NAME: ${{ secrets.IMAGE_NAME }}
```