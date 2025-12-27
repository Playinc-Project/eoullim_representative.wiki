# 어울림 (Eoullim) - Deploy 가이드

**최종 업데이트**: 2025-12-27  
**버전**: MVP v1.1 (배포 가이드)

---

## 🎯 배포 개요

- 목적: backend-nestjs 애플리케이션과 frontend 정적 빌드를 안전하고 반복 가능하게 운영 환경에 배포하는 절차와 권장 설정을 정리합니다.  
- 목표 플랫폼: AWS(권장: EC2 + RDS 또는 ECS + RDS). Docker 기반 컨테이너화와 GitHub Actions 연동을 전제로 합니다.

---

## 🏗️ 배포 아키텍처 (텍스트 다이어그램)

```
Internet (User)
  │
  ▼
Route53 → CloudFront (Static SPA) ── S3 (React build)
  │
  ▼
ALB / NGINX (TLS termination, WAF)
  │
  ├─ Backend (Docker containers on EC2 / ECS)
  │    └─ backend-nestjs (Node 18) : /api (port 8081)
  │
  └─ Sidecars: Metrics exporter / Log forwarder
  │
  ▼
AWS RDS MySQL (Primary, Multi-AZ)
  │
  ▼
ElastiCache Redis (optional: cache / session)
```

---

## ⚙️ 런타임 옵션 (본 프로젝트는 A 선택)

- Option A — EC2 + Docker Compose
  - 장점: 간단한 설정, SSH 기반 수동 배포에 친숙
  - 단점: 스케일링/Auto-healing 제한
- Option B — ECS (Fargate) 또는 EKS
  - 장점: 관리형, 자동 스케일링/서비스 배포(rolling) 지원
  - 단점: 구성 복잡도 증가
- 권장: 개발·소규모 운영은 EC2+Docker Compose, 프로덕션 안정성·확장성 필요시 ECS(Fargate)로 전환

---

## 🐳 Docker 이미지 빌드 및 실행 (예시)

- 로컬/CI에서 이미지 빌드:

```bash
# backend 디렉터리에서
docker build -t eoullim-backend:latest -f backend-nestjs/Dockerfile ./backend-nestjs
```

- 태그 후 레지스트리에 푸시 (ECR 예시):

```bash
aws ecr get-login-password --region ap-northeast-2 | docker login --username AWS --password-stdin 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com
docker tag eoullim-backend:latest 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/eoullim-backend:sha-$(git rev-parse --short HEAD)
docker push 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/eoullim-backend:sha-$(git rev-parse --short HEAD)
```

- `docker-compose` 예시 (EC2):

```bash
# 서버에서
docker-compose pull
docker-compose up -d --remove-orphans
```

- health-check 간단 확인:

```bash
curl -I https://api.eoullim.com/api/health
# 또는
curl -sS https://<EC2_HOST>:8081/api/health | jq
```

---

## 🔁 CI/CD (GitHub Actions) 요약 & 권장 개선

- 현재 워크플로: 백엔드 빌드·테스트 → 프론트엔드 빌드 → Docker 이미지 빌드 → 이미지 푸시 → (main에서) 배포 스크립트 실행
- 권장 개선:
  - 이미지 태깅 정책: `sha` 기반 immutable 태그 사용
  - 배포 단계: `canary` 또는 `blue-green` 전략 추가
  - 배포 전: 통합 테스트/스모크 테스트 실행
  - 시크릿: GitHub Secrets에 민감정보 저장 (또는 OIDC로 ECR 인증)
  - 예시 GitHub Actions 스텝 요약:
    - Build & test backend
    - Build & test frontend
    - Build docker image (tag=sha)
    - Push to registry
    - Trigger deploy job (SSH / ECS update)

---

## 🔐 시크릿 및 환경변수 관리

- 절대 금지: `.env.production` 같은 민감정보를 레포에 커밋하지 마세요. (현재 프로젝트에 민감정보 파일이 있는지 확인 후 제거 권장)
- 권장 수단:
  - AWS Secrets Manager 또는 SSM Parameter Store (암호화된 값)
  - ECS Task Definition / ECS Secrets 또는 EC2에서 IAM Role + SSM 가져오기
  - GitHub Actions에서는 Secrets 사용 및 가능하면 OIDC로 ECR 인증
- 기본 시크릿 목록:
  - `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`
  - `JWT_SECRET`, `JWT_REFRESH_SECRET`
  - OAuth credentials, third-party API keys

---

## 🛠️ DB 마이그레이션 & 백업

- production: `synchronize=false` (TypeORM) — 마이그레이션 기반으로 schema 변경 관리
- 권장 툴: TypeORM migrations (or Flyway / Liquibase)
- 마이그레이션 워크플로:
  - 개발 → migration 생성 → PR 리뷰 → CI에서 `migration:generate` 또는 `migration:run` 확인 → 프로덕션에서 마이그레이션 적용
- RDS 백업:
  - 자동 스냅샷(주기), 복원 테스트 주기 수행
  - 스키마 변경 전 백업 및 마이그레이션 롤백 계획 필요

---

## 🔄 롤백 전략 & 배포 안전장치

- 이미지 태그로 롤백: 이전 `sha` 태그를 재배포 (ECS / docker-compose)
- 배포 전 스냅샷: DB 스냅샷(마이그레이션 이전)
- 점진적 배포: Canary 배포로 트래픽 일부만 새 버전으로 전환
- 배포 실패 시 자동 롤백 스크립트(또는 수동 롤백 절차 문서화)

---

## 🔒 네트워크·보안 권장

- TLS: CloudFront/ALB에서 TLS 종료(ACM 권장)
- 보안그룹: DB는 private subnet, 애플리케이션만 ALB 통해 접근 허용
- WAF: OWASP 규칙 적용
- IAM: 최소 권한 원칙 (CI/CD용 IAM Role 제한)
- Rate limiting / DDoS 방어 고려

---

## ✅ 배포 체크리스트

- **환경**: `NODE_ENV=production` 설정 여부 확인  
- **시크릿**: 모든 민감정보가 Secrets Manager/SSM에 저장되어 있는가  
- **이미지 태깅**: immutable 태그(sha) 사용 여부  
- **헬스체크**: `/api/health` 및 ALB 헬스 설정 완료  
- **마이그레이션**: 마이그레이션 스크립트 생성 및 테스트 완료  
- **백업**: RDS 자동 스냅샷 설정 및 복원 테스트 수행  
- **모니터링**: 로그/메트릭 수집과 경보(Alarm) 설정  
- **롤백**: 롤백 절차 문서화 및 예행연습(롤백 테스트)  
- **보안**: TLS, CORS, 시크릿 노출 점검, WAF 설정

---

## 운영 명령(빠른 참조)

- 이미지 빌드:

```bash
docker build -t eoullim-backend:sha-$(git rev-parse --short HEAD) -f backend-nestjs/Dockerfile ./backend-nestjs
```

- 로컬 실행 (docker-compose):

```bash
docker-compose -f docker-compose.yml up -d --build
```

- ECS 서비스 강제 배포 (예시):

```bash
aws ecs update-service --cluster eoullim-cluster --service eoullim-backend-service --force-new-deployment --region ap-northeast-2
```

- 간단 헬스 체크:

```bash
curl -sS https://api.eoullim.com/api/health | jq
```

---