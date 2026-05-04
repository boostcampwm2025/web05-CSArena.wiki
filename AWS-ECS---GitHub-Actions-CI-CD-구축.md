## 배경

CSArena(실시간 코딩 배틀 플랫폼)를 NCP(Naver Cloud Platform) 기반에서 AWS로 전환하면서
ECR + ECS Fargate + ALB + CloudFront 조합의 배포 파이프라인을 GitHub Actions로 처음부터 구축했다.

기존에는 GitHub Actions로 EC2 또는 Elastic Beanstalk에 rolling 배포를 자동화한 경험이 있었으나,
컨테이너 오케스트레이션과 이미지 레지스트리를 본격적으로 다루는 것은 이번이 처음이었다.

---

## 기존 EC2/EB 배포와 ECS 배포의 차이

| 항목 | EC2 / Elastic Beanstalk | ECS Fargate |
|------|------------------------|-------------|
| 인프라 관리 | OS 패치, 인스턴스 타입 직접 관리 | 컨테이너 단위 추상화, 서버리스 |
| 배포 단위 | AMI 또는 ZIP 아카이브 | Docker 이미지 + Task Definition |
| 롤링 배포 구현 | EB가 내부적으로 처리하거나 CodeDeploy 연동 | Task Definition revision 단위 rolling |
| 환경변수 관리 | `.env` 파일 업로드 또는 Parameter Store | Task Definition에 직접 선언 |
| 이미지 저장소 | DockerHub 또는 EC2에서 직접 빌드 | ECR(Elastic Container Registry) |
| 롤백 | 이전 버전 재배포 | 이전 Task Definition revision으로 자동 롤백(Circuit Breaker) |

---

## 아키텍처 개요

```
GitHub push → develop
      │
      ▼
  GitHub Actions
      │
  [ci] lint · test · build
      │
  ┌───┴───┐
  ▼       ▼
[deploy-backend]        [deploy-frontend]
Docker build             pnpm build
→ ECR push (sha 태그)    → S3 sync (--delete)
→ Task Definition 신규   → CloudFront invalidation
  revision 등록
→ ECS service rolling
  deploy
→ services-stable 대기
```

**인프라 구성**
- **ECS Fargate**: 서버리스 컨테이너 실행 환경. EC2 인스턴스 없이 컨테이너만 관리
- **ECR**: Docker 이미지 레지스트리. `github.sha` 태그로 커밋별 이미지 관리
- **ALB**: `/api/*`, `/ws*` → ECS 태스크로 라우팅. WebSocket Upgrade 헤더 처리
- **CloudFront**: `/*` → S3(React 정적 파일), `/api/*` · `/ws*` → ALB로 behavior 분기
- **S3**: React 빌드 결과물(SPA) 호스팅

---

## 핵심 구현 내용

### 1. Task Definition 프로그래매틱 업데이트

ECS Task Definition은 **불변(immutable) revision** 구조다. 새 이미지를 배포하려면 기존 정의를 복사하고
이미지 URL만 교체해서 새 revision으로 등록해야 한다. AWS CLI만으로는 불필요한 필드가 포함되어
그대로 재등록하면 오류가 발생하기 때문에, Python으로 필드를 정리하는 스크립트를 작성했다.

```python
# CI/CD 워크플로우 내 Python 인라인 스크립트
with open('/tmp/td-current.json') as f:
    td = json.load(f)

# ECS가 읽기전용으로 관리하는 필드 제거
for key in ['taskDefinitionArn', 'revision', 'status', 'requiresAttributes',
            'compatibilities', 'registeredAt', 'registeredBy', 'enableFaultInjection']:
    td.pop(key, None)

# 컨테이너 이름으로 정확히 식별 후 이미지 교체
for cd in td['containerDefinitions']:
    if cd.get('name') == 'csarena-backend':
        cd['image'] = new_image
        cd['environmentFiles'] = []  # S3 env 파일 참조 제거
```

**시행착오**: 처음에는 이미지 URL 문자열로 컨테이너를 식별(`'csarena-backend' in cd['image']`)했는데,
이미지가 교체된 후에는 매칭이 깨진다. **컨테이너 이름**(`cd.get('name')`)으로 식별하도록 수정했다.
또한 `cd['environmentFiles'] = []`를 if 블록 밖에 뒀더니 모든 컨테이너에 적용되는 버그가 있었다.

### 2. ECR 이미지 태그 전략

ECR 리포지토리가 `imageTagMutability: IMMUTABLE`로 설정되어 있었다.
처음에는 `:latest` + `:sha` 두 태그를 함께 push했는데, 이미 존재하는 `:latest`를 덮어쓸 수 없어 실패했다.

```yaml
# 실패 (IMMUTABLE 리포지토리에서 기존 latest 태그 덮어쓰기 불가)
tags: |
  ${{ env.ECR_REGISTRY }}/${{ env.ECR_REPOSITORY }}:${{ github.sha }}
  ${{ env.ECR_REGISTRY }}/${{ env.ECR_REPOSITORY }}:latest

# 수정: sha 태그만 사용
tags: |
  ${{ env.ECR_REGISTRY }}/${{ env.ECR_REPOSITORY }}:${{ github.sha }}
```

`github.sha`만으로 태그를 관리하면 어떤 이미지가 현재 운영 중인지 Task Definition revision과
커밋 SHA로 정확히 추적할 수 있어서 오히려 더 명확했다.

### 3. ECS Rolling 배포 메커니즘

ECS의 rolling 배포는 `deploymentConfiguration`으로 동작을 제어한다.

```json
"deploymentConfiguration": {
  "minimumHealthyPercent": 100,
  "maximumPercent": 200,
  "deploymentCircuitBreaker": {
    "enable": true,
    "rollback": true
  }
}
```

- **minimumHealthyPercent: 100**: 기존 태스크를 종료하기 전에 새 태스크가 반드시 healthy 상태여야 함 → 다운타임 0
- **maximumPercent: 200**: desired count 1 기준으로 최대 2개 태스크까지 동시 실행 허용
- **Circuit Breaker + Rollback**: 새 태스크가 헬스체크를 통과하지 못하면 자동으로 이전 revision으로 롤백

EC2/EB와 달리 ECS는 **ALB target group에서의 헬스체크**가 롤링 배포의 기준이 된다.
새 컨테이너가 ALB 헬스체크를 통과한 후에야 구 컨테이너가 draining 상태로 전환된다.

### 4. WebSocket + ALB 연동

Socket.IO 기반 실시간 게임 서버를 ALB 뒤에서 운영할 때 두 가지를 확인해야 했다.

**ALB idle timeout**: 기본값 60초. Socket.IO의 기본 ping interval(25초)이 이보다 짧으므로
연결이 유지된다. 단, idle timeout보다 긴 무응답 구간이 생기면 ALB가 연결을 강제 종료한다.

**WebSocket 전용 transport**: Socket.IO는 기본적으로 long-polling → WebSocket 업그레이드 순서로
연결을 시도한다. ALB에서 long-polling을 사용하면 sticky session이 필요하다.
이 프로젝트는 WebSocket만 사용하도록 클라이언트를 설정해 문제를 회피했다.

```typescript
socket = io('/ws', {
  transports: ['websocket'],  // long-polling 시도 자체를 건너뜀
  autoConnect: false,
  reconnection: false,
});
```

### 5. 배포 동시성 제어

연속으로 push가 발생하면 두 GitHub Actions 워크플로우가 동시에 `update-service`를 호출하는 상황이 생겼다.
ECS 서비스에 active deployment가 3개(`:12`, `:13`, `:14`)가 동시에 존재하면서
`aws ecs wait services-stable`이 10분 제한을 초과해 실패했다.

```yaml
# 동일 브랜치 배포는 순차 실행
concurrency:
  group: deploy-${{ github.ref }}
  cancel-in-progress: false  # 진행 중인 배포를 취소하지 않고 대기
```

`cancel-in-progress: true`로 설정하면 진행 중인 배포가 중단되어 ECS 서비스가 불완전한 상태로 남을 수 있다.
배포는 완주시키고 다음 배포를 큐에 대기시키는 것이 안전하다.

또한 `aws ecs wait services-stable`의 기본 재시도 횟수(40회 × 15초 = 10분)가 부족할 수 있어
`AWS_MAX_ATTEMPTS=80`으로 최대 대기 시간을 20분으로 늘렸다.

---

## 트러블슈팅 경험

### ALB 가용 영역 미등록 문제

배포 초기에 태스크가 헬스체크를 반복 실패하는 이벤트가 다수 발생했다.

```
(task ...) is unhealthy in target-group due to
(reason Target is in an Availability Zone that is not enabled for the load balancer)
```

ECS 서비스의 subnet과 ALB에 등록된 가용 영역이 일치하지 않아서였다.
ECS 태스크가 ALB가 인식하지 못하는 AZ의 subnet에 배치되면 헬스체크 자체가 불가능하다.
ALB에 해당 AZ를 추가하거나 ECS 서비스의 subnet을 ALB 등록 AZ로 맞춰 해결한다.

### 환경변수 주입 방식 변경 (SOPS → Task Definition)

NCP 환경에서는 SOPS(age 암호화)로 `prod.env`를 암호화 보관하고 CI/CD에서 복호화해 docker-compose에 주입했다.
ECS로 전환하면서 환경변수를 Task Definition에 직접 선언하는 방식으로 변경했다.

- **장점**: 별도 암호화 도구 없이 IAM 권한으로 접근을 제어할 수 있음
- **주의**: Task Definition에 평문으로 저장되므로 민감한 값은 SSM Parameter Store나 Secrets Manager를 참조하는 방식이 권장됨

실제로 운영 중 `GRADING_MODE` 환경변수 누락을 원인으로 게임 세션이 실패하는 문제가 있었다.
로컬은 `.env`에 설정했지만 Task Definition에 반영하지 않아 발생했다.
AWS Console에서 직접 Task Definition을 수정해 즉시 대응했다.

또 다른 사례: Prometheus가 `/api/metrics`를 스크래핑하도록 설정했는데 403이 계속 발생했다.
`PROMETHEUS_ALLOWED_CIDRS=172.0.0.0/8`으로 설정했으나, ALB가 internet-facing이라 EC2 → ALB 요청이 EC2 **퍼블릭 IP**로 나간다는 사실을 몰랐다. VPC private IP 대역만 허용했으니 당연히 차단됐다. ALB 리스너 규칙, 미들웨어 경로 매칭 등 여러 방향을 확인한 끝에 `curl https://checkip.amazonaws.com`으로 실제 outbound IP를 확인해 원인을 파악했다. `PROMETHEUS_ALLOWED_CIDRS`에 EC2 퍼블릭 IP를 추가하는 것으로 해결했고, AWS CLI로 태스크 정의를 직접 수정했다. CI/CD 파이프라인이 describe-then-update 방식이라 다음 배포 때도 이 값이 유지된다.

**교훈**: 코드에 없는 환경변수를 추가하거나 변경할 때는 Task Definition에 반영했는지 반드시 체크리스트로 확인해야 한다. 또 VPC 내부 통신이라도 internet-facing ALB를 경유하면 퍼블릭 IP로 나가므로, IP 기반 접근 제어를 설계할 때 이 점을 고려해야 한다.

---

## 결과 및 배운 점

**정량적 성과**
- develop 브랜치 push → 서버 반영까지 약 12분(CI 빌드 + ECR 푸시 + ECS rolling)
- 프론트엔드는 CI와 병렬 실행으로 총 파이프라인 시간 단축
- `deploymentCircuitBreaker` 덕분에 배포 실패 시 수동 개입 없이 자동 롤백

**핵심 인사이트**
- ECS Task Definition은 불변 revision이기 때문에 배포 이력이 자동으로 남고, `github.sha` 태그와 조합하면 어떤 커밋이 운영 중인지 ECR-ECS-GitHub를 통해 추적할 수 있다
- Fargate는 인프라 관리 부담이 없는 대신 cold start가 있고, 태스크 메모리/CPU 상한이 명확해 리소스 계획이 중요하다
- ALB + ECS 조합에서 WebSocket을 운영할 때는 idle timeout과 transport 설정이 맞물려야 하며, long-polling을 제거하면 sticky session 의존성도 함께 제거된다
- GitHub Actions `concurrency`는 배포 파이프라인처럼 순서가 중요한 작업에서 필수다. `cancel-in-progress` 방향에 따라 "덮어쓰기" vs "대기" 전략이 갈린다
