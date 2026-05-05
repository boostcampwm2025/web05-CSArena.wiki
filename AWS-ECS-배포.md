> CSArena를 AWS ECS Fargate + S3/CloudFront + EC2 아키텍처로 배포하는 방법과, 실제 진행하면서 마주친 문제·해결 과정을 기록한 문서다.

---

## 아키텍처 개요

```
                       ┌──────────────────────────────────────────────────────┐
                       │                     AWS VPC                          │
                       │                                                      │
Internet               │    ┌───────────────────────────────────────────┐     │
   │                   │    │         ECS Cluster (Fargate)             │     │
   ├──► CloudFront ──► S3   │                                           │     │
   │    (frontend)     │    │  ┌─────────────┐   ┌─────────────┐        │     │
   │                   │    │  │ Backend #1  │   │ Backend #2  │  ...   │     │
   └──► ALB ───────────►    │  │  :4000      │   │  :4000      │        │     │
         (HTTP/WS)     │    │  └──────┬──────┘   └──────┬──────┘        │     │
                       │    └─────────┼─────────────────┼───────────────┘     │
                       │              │                 │                     │
                       │    ┌─────────▼─────────────────▼───────────────┐     │
                       │    │          EC2 t3.small                     │     │
                       │    │                                           │     │
                       │    │  ┌──────────┐  ┌────────────┐             │     │
                       │    │  │  Redis   │  │ PostgreSQL │             │     │
                       │    │  │  :6379   │  │  :5432     │             │     │
                       │    │  └──────────┘  └────────────┘             │     │
                       │    │                                           │     │
                       │    │  ┌────────────┐  ┌──────────┐             │     │
                       │    │  │ Prometheus │  │ Grafana  │             │     │
                       │    │  │  :9090     │  │  :3001   │             │     │
                       │    │  └────────────┘  └──────────┘             │     │
                       │    │  ┌──────────────────┐                     │     │
                       │    │  │ postgres-exporter│                     │     │
                       │    │  │  :9187           │                     │     │
                       │    │  └──────────────────┘                     │     │
                       │    └───────────────────────────────────────────┘     │
                       └──────────────────────────────────────────────────────┘
```

| 컴포넌트 | 위치 | 이유 |
|----------|------|------|
| Backend | ECS Fargate | stateless → scale-out 대상 |
| Frontend | S3 + CloudFront | 정적 파일, 글로벌 CDN 캐싱 |
| Redis | EC2 (docker-compose) | Pub/Sub 공유 상태, ECS에 올리면 EFS 복잡성만 증가 |
| PostgreSQL | EC2 (docker-compose) | 동일 이유, 기존 compose 설정 재사용 |
| Prometheus | EC2 (docker-compose) | postgres-exporter scrape |
| Grafana | EC2 (docker-compose) | Prometheus 옆에서 실행 |
| ALB | AWS | 여러 backend task 트래픽 분산 |

**비용 추정**: EC2 t3.small ~$15 + ECS Fargate (0.5vCPU/1GB, 1 task) ~$14 + ALB ~$17 + CloudFront/S3 소량 ≈ **월 $50 내외** (task 추가 시 ~$14/task)

---

## 1단계: AWS IAM 설정

1. AWS 콘솔 → IAM → 사용자 생성 (루트 계정 사용 금지)
2. 권한: `AmazonECS_FullAccess`, `AmazonEC2ContainerRegistryFullAccess`, `AmazonS3FullAccess`, `CloudFrontFullAccess`, `ElasticLoadBalancingFullAccess`
3. 액세스 키 발급 후 로컬에 설정:

```bash
aws configure
# AWS Access Key ID: ...
# AWS Secret Access Key: ...
# Default region name: ap-northeast-2
# Default output format: json
```

---

## 2단계: EC2 — Redis / Postgres / Prometheus / Grafana

### EC2 인스턴스 생성

- AMI: Ubuntu 22.04 LTS
- 타입: t3.small 이상
- 보안그룹: `ec2-sg` (아래 참조)
- 탄력적 IP 연결 권장 (재시작해도 IP 유지)

### 보안그룹 구성

| 이름 | 인바운드 규칙 |
|------|--------------|
| `alb-sg` | 80·443 → 0.0.0.0/0 |
| `ecs-backend-sg` | 4000 → alb-sg (소스: SG) |
| `ec2-sg` | 22 → 관리자 IP<br>5432·6379 → ecs-backend-sg (소스: SG)<br>3001 → 0.0.0.0/0 (Grafana)<br>9090 → 127.0.0.1 (Prometheus, 외부 비노출) |

> Redis·Postgres는 `ecs-backend-sg`만 인바운드 허용 → ECS 태스크 외 접근 불가.  
> Prometheus는 인증 없이 메트릭을 노출하므로 외부에 열지 않는다. 접근이 필요하면 SSH 터널 사용:
> ```bash
> ssh -L 9090:localhost:9090 ubuntu@<EC2_IP>
> ```

### EC2 인프라 구동

```bash
sudo apt update && sudo apt install -y docker.io docker-compose-plugin git
sudo usermod -aG docker ubuntu && newgrp docker

git clone https://github.com/boostcampwm2025/web05-CSArena.git
cd web05-CSArena
git checkout <BRANCH>

cp .env.ec2.example .env.ec2
# .env.ec2 편집: EC2_PRIVATE_IP, DB_PASSWORD, REDIS_PASSWORD, GRAFANA_PASSWORD 필수 설정

docker compose -f docker-compose-ec2.yml --env-file .env.ec2 up -d
docker compose -f docker-compose-ec2.yml --env-file .env.ec2 ps  # 5개 컨테이너 healthy 확인
```

`.env.ec2` 필수 항목:

| 변수 | 설명 |
|------|------|
| `EC2_PRIVATE_IP` | EC2 private IP (예: `172.31.44.173`). 미설정 시 compose 실행 실패 |
| `DB_USERNAME` | Postgres 사용자명 |
| `DB_PASSWORD` | Postgres 비밀번호 |
| `DB_DATABASE` | DB 이름 |
| `REDIS_PASSWORD` | Redis 인증 비밀번호 |
| `GRAFANA_USER` | Grafana 관리자 계정 (기본: admin) |
| `GRAFANA_PASSWORD` | Grafana 비밀번호 |

Grafana는 `http://<EC2_PUBLIC_IP>:3001` 으로 브라우저에서 바로 접속 가능.

---

## 3단계: ECR 리포지토리 생성 및 이미지 빌드·푸시

```bash
# ECR 리포지토리 생성 (IMMUTABLE 필수)
aws ecr create-repository \
  --repository-name csarena-backend \
  --region ap-northeast-2 \
  --image-tag-mutability IMMUTABLE

# ECR 로그인
aws ecr get-login-password --region ap-northeast-2 \
  | docker login --username AWS --password-stdin \
    <ACCOUNT_ID>.dkr.ecr.ap-northeast-2.amazonaws.com

# 이미지 빌드 & push (버전 태그 사용)
ECR="<ACCOUNT_ID>.dkr.ecr.ap-northeast-2.amazonaws.com/csarena-backend"
docker build -f packages/backend/Dockerfile -t "$ECR:v1" .
docker push "$ECR:v1"
```

> **버전 태그 + ECR IMMUTABLE을 사용하는 이유**
>
> ECS는 **versionConsistency** 기능으로 이미지 태그를 최초 pull 시점의 digest(`sha256:...`)로
> 고정한다. `:latest` 같은 고정 태그를 쓰면서 ECR에 새 이미지를 올리고 Force New Deployment를
> 해도, ECS는 캐싱된 digest를 그대로 사용해 구 이미지를 계속 실행한다.
>
> 버전 태그(`:v1`, `:v2`)를 쓰면 태스크 정의 자체가 달라지므로 ECS가 반드시 새 digest를
> resolve한다. ECR IMMUTABLE은 동일 태그 덮어쓰기 실수를 방지하는 추가 안전장치다.
>
> 참고: [AWS Blog - Software Version Consistency for ECS Services](https://aws.amazon.com/blogs/containers/announcing-software-version-consistency-for-amazon-ecs-services/)

---

## 4단계: S3 + CloudFront (프론트엔드)

```bash
# S3 버킷 생성
aws s3 mb s3://csarena-frontend-prod --region ap-northeast-2

# 프론트엔드 빌드 및 업로드
pnpm --filter @web05-boostcamp/frontend build
aws s3 sync packages/frontend/dist/ s3://csarena-frontend-prod --delete
```

CloudFront 배포 생성 후 동작(Behaviors) 설정:

| 경로 패턴 | 원본 | 캐시 정책 |
|-----------|------|----------|
| `/api/*` | ALB | CachingDisabled |
| `/socket.io/*` | ALB | CachingDisabled |
| `/ws*` | ALB | CachingDisabled |
| `/*` (기본) | S3 | CachingOptimized |

ALB origin: 프로토콜 HTTP, 포트 80. WebSocket 지원을 위해 ALB idle timeout을 3600초로 설정.

---

## 5단계: ALB 생성

```bash
# 대상 그룹 생성
aws elbv2 create-target-group \
  --name csarena-backend-tg \
  --protocol HTTP --port 4000 \
  --vpc-id <DEFAULT_VPC_ID> \
  --target-type ip \
  --health-check-path /api/health

# ALB 생성 (ALB 서브넷과 ECS 서비스 서브넷을 일치시킬 것)
aws elbv2 create-load-balancer \
  --name csarena-alb \
  --subnets <PUBLIC_SUBNET_1> <PUBLIC_SUBNET_2> \
  --security-groups <ALB_SG_ID>

# 리스너 생성
aws elbv2 create-listener \
  --load-balancer-arn <ALB_ARN> \
  --protocol HTTP --port 80 \
  --default-actions Type=forward,TargetGroupArn=<TG_ARN>

# WebSocket을 위해 idle timeout 설정
aws elbv2 modify-load-balancer-attributes \
  --load-balancer-arn <ALB_ARN> \
  --attributes Key=idle_timeout.timeout_seconds,Value=3600
```

> **ECS 서비스 서브넷 주의**: ECS 태스크가 ALB에 등록될 때, 태스크가 배치된 AZ가 ALB에
> 활성화된 AZ 목록에 없으면 "Target is in an Availability Zone that is not enabled for the
> load balancer" 오류로 헬스체크가 실패한다. ECS 서비스의 서브넷 목록을 ALB가 사용하는
> 서브넷과 동일하게 맞춰야 한다.

---

## 6단계: ECS 클러스터 + 서비스 생성

```bash
# ECS 서비스 연결 역할 확인
aws iam create-service-linked-role --aws-service-name ecs.amazonaws.com 2>/dev/null || true

# 클러스터 생성
aws ecs create-cluster --cluster-name csarena-cluster --capacity-providers FARGATE

# CloudWatch 로그 그룹 생성
aws logs create-log-group --log-group-name /ecs/csarena-backend
```

### 태스크 정의 핵심 환경변수

| 변수 | 값 |
|------|----|
| `NODE_ENV` | `production` |
| `REDIS_HOST` | EC2 **private IP** (예: `172.31.44.173`) |
| `REDIS_PORT` | `6379` |
| `REDIS_PASSWORD` | `.env.ec2`와 동일한 값 |
| `DB_HOST` | EC2 **private IP** |
| `DB_PORT` | `5432` |
| `DB_USERNAME` | `csarena` |
| `DB_PASSWORD` | 설정한 비밀번호 |
| `DB_DATABASE` | `csarena` |
| `JWT_SECRET` | 32자 이상 랜덤 문자열 |
| `JWT_REFRESH_SECRET` | 32자 이상 랜덤 문자열 |
| `GITHUB_CLIENT_ID` | GitHub OAuth App ID |
| `GITHUB_CLIENT_SECRET` | GitHub OAuth App Secret |
| `GITHUB_CALLBACK_URL` | `https://<CF_DOMAIN>/api/auth/github/callback` |
| `FRONTEND_URL` | `https://<CF_DOMAIN>` |
| `CORS_ORIGIN` | `https://<CF_DOMAIN>` |

> **REDIS_HOST / DB_HOST는 반드시 EC2 private IP**  
> public IP로 연결 시 VPC 내부 트래픽임에도 보안그룹의 SG 소스 규칙과 매칭되지 않아
> ETIMEDOUT이 발생한다. private IP를 사용해야 SG 규칙이 정상 적용된다.

**리소스**: CPU 512 (.5 vCPU), 메모리 1024 (1 GB) / **네트워크**: awsvpc / **실행 역할**: ecsTaskExecutionRole

### 초기 배포 — DB 테이블 생성

TypeORM은 `NODE_ENV=production`에서 `synchronize: false`로 동작해 테이블을 자동 생성하지 않는다.

1. 태스크 정의 환경변수에 `DB_SYNCHRONIZE=true` 추가
2. ECS 서비스 배포
3. CloudWatch 로그에서 확인:
   ```
   [TierService] ✅ Tier seeding completed
   [NestApplication] Nest application successfully started
   ```
4. `DB_SYNCHRONIZE` 제거 후 새 리비전으로 재배포

### ECS 서비스 생성

```bash
aws ecs create-service \
  --cluster csarena-cluster \
  --service-name csarena-backend \
  --task-definition csarena-backend:<REVISION> \
  --desired-count 1 \
  --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={
    subnets=[<ALB_SUBNET_1>,<ALB_SUBNET_2>],
    securityGroups=[<ECS_BACKEND_SG_ID>],
    assignPublicIp=ENABLED
  }" \
  --load-balancers "targetGroupArn=<TG_ARN>,containerName=backend,containerPort=4000" \
  --deployment-configuration \
    "deploymentCircuitBreaker={enable=true,rollback=true},maximumPercent=200,minimumHealthyPercent=100" \
  --health-check-grace-period-seconds 120
```

> `--health-check-grace-period-seconds 120`: NestJS 앱 기동(~30초)보다 ALB 헬스체크가 먼저
> 실행되면 2회 연속 실패로 태스크가 종료된다. 120초 유예 기간을 주면 안전하다.

---

## 7단계: 배포 검증

```bash
# ALB 직접
curl http://<ALB_DNS>/api/health
# → {"status":"ok","timestamp":"..."}

# CloudFront 경유 (실제 사용자 경로)
curl https://<CF_DOMAIN>/api/health
# → {"status":"ok","timestamp":"..."}

# 프론트엔드
curl -o /dev/null -w "%{http_code}" https://<CF_DOMAIN>/
# → 200
```

---

## 이후 배포 (코드 변경 시)

```bash
# 1. 이미지 빌드 & push (버전 태그 증가)
ECR="<ACCOUNT_ID>.dkr.ecr.ap-northeast-2.amazonaws.com/csarena-backend"
docker build -f packages/backend/Dockerfile -t "$ECR:v2" .
docker push "$ECR:v2"

# 2. 현재 태스크 정의 기반으로 새 리비전 등록 (이미지 태그만 교체)
aws ecs describe-task-definition --task-definition csarena-backend \
  --query 'taskDefinition' --output json | python3 -c "
import json, sys
td = json.load(sys.stdin)
for f in ['taskDefinitionArn','revision','status','requiresAttributes',
          'compatibilities','registeredAt','registeredBy','enableFaultInjection']:
    td.pop(f, None)
for cd in td['containerDefinitions']:
    if 'csarena-backend' in cd.get('image', ''):
        cd['image'] = '<ECR_URI>:v2'
    cd['environmentFiles'] = []
print(json.dumps(td))
" > /tmp/td-new.json

aws ecs register-task-definition --cli-input-json file:///tmp/td-new.json

# 3. 서비스 업데이트 (rolling deploy)
aws ecs update-service \
  --cluster csarena-cluster \
  --service csarena-backend \
  --task-definition csarena-backend:<NEW_REVISION> \
  --force-new-deployment

# 4. 완료 대기
aws ecs wait services-stable \
  --cluster csarena-cluster --services csarena-backend

# 5. 프론트엔드 변경 시
pnpm --filter @web05-boostcamp/frontend build
aws s3 sync packages/frontend/dist/ s3://csarena-frontend-prod --delete
aws cloudfront create-invalidation \
  --distribution-id <DIST_ID> --paths "/*"
```

Rolling update 동작: `minimumHealthyPercent: 100`, `maximumPercent: 200` 설정으로
다운타임 없이 새 task가 올라온 뒤 구 task가 내려간다.
단, 진행 중인 WebSocket 게임 세션은 구 task 종료 시 끊기므로 ALB Target Group의
`deregistration_delay.timeout_seconds`를 **300초**로 설정해 게임 최대 소요 시간 이상의
드레이닝 타임아웃을 보장한다 (Auto-Scaling-구성 wiki와 동일 값).

### EC2 인프라 업데이트 시

```bash
# EC2에서
cd /home/ubuntu/web05-CSArena
git pull
docker compose -f docker-compose-ec2.yml --env-file .env.ec2 up -d
# 변경된 컨테이너만 자동 재생성됨
```

---

## Scale-out

```bash
# 수동 스케일
aws ecs update-service \
  --cluster csarena-cluster \
  --service csarena-backend \
  --desired-count 4

# Auto Scaling 정책 (CPU 60% 임계값)
aws application-autoscaling put-scaling-policy \
  --service-namespace ecs \
  --resource-id service/csarena-cluster/csarena-backend \
  --scalable-dimension ecs:service:DesiredCount \
  --policy-name cpu-tracking \
  --policy-type TargetTrackingScaling \
  --target-tracking-scaling-policy-configuration '{
    "TargetValue": 60.0,
    "PredefinedMetricSpecification": {
      "PredefinedMetricType": "ECSServiceAverageCPUUtilization"
    },
    "ScaleInCooldown": 60,
    "ScaleOutCooldown": 30
  }'
```

Scale-out 후 확인 포인트:
- **Socket.IO**: 새 태스크에 붙은 클라이언트도 Redis Adapter로 브로드캐스트 수신하는지
- **GameCommandBus**: 인스턴스 간 명령 라우팅이 정상 동작하는지
- **Grafana**: 새 태스크의 메트릭이 잡히는지

---

## 환경 대응표

| 환경 | Redis | PostgreSQL | Backend | Frontend |
|------|-------|------------|---------|----------|
| 로컬 dev | `docker-compose.yml` | `docker-compose.yml` | `pnpm dev` | `pnpm dev` |
| 멀티 인스턴스 테스트 | `docker-compose-multi.yml` | `docker-compose-multi.yml` | backend-1/2 컨테이너 | Nginx 컨테이너 |
| AWS ECS | EC2 `docker-compose-ec2.yml` | EC2 `docker-compose-ec2.yml` | ECS Fargate | S3 + CloudFront |

---

## 트러블슈팅

### EACCES: permission denied, mkdir 'logs/'

**증상**: ECS 태스크가 exit code 1로 계속 실패. 로그에 `EACCES: permission denied, mkdir 'logs/'`.

**원인 1**: `nestjs` 비루트 유저가 `/app/logs/` 디렉토리를 생성할 수 없었다.  
**원인 2**: ECS **versionConsistency**가 `:latest` digest를 캐싱해, Fix된 이미지를 push하고 Force New Deployment를 해도 구 digest가 그대로 사용됐다.

**해결**:
- `winston.config.ts`에서 `NODE_ENV === 'production'`이면 `DailyRotateFile` 트랜스포트 미등록
- Dockerfile에서 `RUN mkdir -p /app/logs && chown nestjs:nodejs /app/logs` 추가
- 새 버전 태그(`:v3`)로 push 후 태스크 정의를 새 리비전으로 교체

---

### connect ETIMEDOUT (Redis·Postgres)

**증상**: 앱은 기동되지만 Redis 연결에서 `connect ETIMEDOUT`.

**원인**: 태스크 정의의 `REDIS_HOST`, `DB_HOST`가 EC2 **public IP**로 설정돼 있었다. VPC 내부에서 public IP로 연결 시 보안그룹의 SG 소스 기반 규칙과 매칭되지 않아 차단됐다.

**해결**: `REDIS_HOST`, `DB_HOST`를 EC2 **private IP**로 변경.

---

### relation "tiers" does not exist

**증상**: Redis 연결 해결 후 PostgreSQL 에러 `relation "tiers" does not exist`.

**원인**: `NODE_ENV=production`에서 TypeORM `synchronize: false` → 빈 DB에서 쿼리 실패.

**해결**: `DB_SYNCHRONIZE=true` 환경변수로 초기 배포 1회 실행 후 제거. (6단계 초기 배포 절차 참조)

---

### Target is in an Availability Zone that is not enabled for the load balancer

**증상**: 태스크 컨테이너는 healthy인데 ELB 헬스체크 실패로 태스크가 종료됨.

**원인**: ECS가 ALB에 등록되지 않은 AZ의 서브넷에 태스크를 배치했다. ALB는 특정 AZ(서브넷)에만 활성화되는데, ECS 서비스 서브넷 목록에 ALB 비활성 AZ가 포함돼 있었다.

**해결**: ECS 서비스의 서브넷 목록을 ALB가 사용하는 서브넷과 동일하게 맞춤.

```bash
aws ecs update-service \
  --cluster csarena-cluster \
  --service csarena-backend \
  --network-configuration "awsvpcConfiguration={
    subnets=[<ALB_SUBNET_1>,<ALB_SUBNET_2>],
    securityGroups=[<ECS_BACKEND_SG_ID>],
    assignPublicIp=ENABLED
  }"
```

---

### ELB 헬스체크 실패 (앱 기동 전)

**증상**: 앱이 정상 시작됐는데도 ELB 헬스체크 2회 연속 실패로 태스크 종료.

**원인**: `healthCheckGracePeriodSeconds: 0` (기본값) — NestJS 앱이 기동되는 ~30초 동안 ALB가 이미 헬스체크를 시작해 실패 판정.

**해결**: ECS 서비스에 `--health-check-grace-period-seconds 120` 설정.
