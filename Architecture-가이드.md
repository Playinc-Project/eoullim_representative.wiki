# 어울림 (Eoullim) - Architecture 가이드

**최종 업데이트**: 2025-12-27  
**버전**: MVP v1.1 (NestJS)

---

## 🎯 아키텍처 개요

### 전체 시스템 구조 (텍스트 다이어그램)

```
┌─────────────────────────────────────────────────────────────┐
│                         사용자 (브라우저 / 모바일)           │
└────────────────────────┬────────────────────────────────────┘
                         │
        ┌────────────────┴────────────────┐
        ▼                                  ▼
   ┌─────────────┐                   ┌──────────────┐
   │  Frontend   │                   │  CDN / DNS   │
   │  (React)    │                   │  (CloudFront,│
   │  Static SPA  │                   │   Route53)   │
   └─────────────┘                   └──────┬───────┘
        │                                    │
        │  HTTP(S) (API calls / Static files) │
        ▼                                    ▼
   ┌─────────────────────────────────────────────────────┐
   │                 Edge / Load Balancer                │
   │           (NGINX / ALB / Reverse Proxy)             │
   └───────────────┬─────────────────┬───────────────────┘
                   │                 │
                   ▼                 ▼
         ┌────────────────┐    ┌──────────────────┐
         │  Backend API   │    │  Admin / Jobs    │
         │  (NestJS App)  │    │  (worker, cron)  │
         │  Docker on EC2 │    │  Docker on EC2   │
         └────────┬───────┘    └────────┬─────────┘
                  │                    │
                  ▼                    ▼
            ┌────────────────────────────────┐
            │           데이터베이스          │
            │           (AWS RDS MySQL)      │
            └────────────────────────────────┘
                  │
                  ▼
            ┌────────────────┐
            │   옵션: Redis  │
            │   (캐시/세션)   │
            └────────────────┘
```

---

## 🧱 계층별 설명

### Frontend
- 기술: React (SPA), api.js (Axios 중심 API 클라이언트)
- 책임:
  - UI 렌더링, 라우팅, 입력 검증(프론트 레벨)
  - 인증 토큰 보관(로컬스토리지) 및 Authorization 헤더 추가
  - API 호출: `/api/*` 경로에 요청

### API (Gateway / Reverse Proxy)
- 역할:
  - TLS 종료(종단 TLS 권장), 정적 파일 제공, 로드밸런싱, 요청 라우팅
  - 압축, 정적 캐시 정책, 기본 보안 헤더 적용(예: `Strict-Transport-Security`, CSP)
- 구성 예: NGINX 또는 AWS ALB 앞단에 둠

### Controller (NestJS)
- 기술: NestJS Controllers (`@Controller`) — 글로벌 prefix `/api` 적용 (`main.ts`)
- 책임:
  - HTTP 라우팅, 요청 DTO 바인딩, 간단한 검증/응답 포맷 통일
  - 응답 형식: `{ success, code, message, data }` 표준을 사용
- 특징:
  - `ValidationPipe`로 DTO 검증, 예외 필터로 표준화된 오류 응답

### Service (비즈니스 로직)
- 책임:
  - 트랜잭션 경계, 도메인 로직, 외부 API 호출, 큐/비동기 작업 위임
- 권장:
  - 서비스는 가볍고 테스트 가능하게 유지, 가능한 한 순수 함수 중심

### Repository (TypeORM)
- 기술: TypeORM (엔티티, Repository)
- 책임:
  - DB CRUD, 쿼리 최적화(QueryBuilder), 페이징/정렬, 인덱스 사용
- 주의:
  - production: `synchronize=false` (마이그레이션 도구 사용 권장)

### DB (MySQL / RDS)
- 구성:
  - AWS RDS MySQL 권장(백업/복제/모니터링 확장성)
  - 연결 풀 설정, 모니터링, 적절한 인덱스 설계

---

## 🔁 데이터 흐름 (주요 시퀀스)

### 게시글 생성 (Create Post)

```
사용자 (브라우저)
  │
  ▼ (1) POST /api/posts { title, content, userId, token }
  frontend `api.js` → Axios (Authorization: Bearer {token})
  │
  ▼ (2) NGINX / ALB → Backend (NestJS Controller)
  │    - `PostsController.create(@Body() createDto, @Req() req)`
  │
  ▼ (3) PostsService
  │    - 유효성/권한 검증
  │    - 트랜잭션 시작
  │    - postRepository.save(entity)
  │
  ▼ (4) TypeORM → MySQL (INSERT)
  │
  ▼ (5) 응답: 201 Created
    { success: true, code: 201, message: "...", data: { id, title, ... } }
  │
  ▼ (6) Frontend: 상태 갱신 / 목록 재요청
```

### 게시글 조회 (Read Post / List)

```
사용자
  │
  ▼ (1) GET /api/posts?page=1&size=20
  │
  ▼ (2) Backend Controller -> PostsService.findAll(paging)
  │    - 캐시(hit) 검토 → 없으면 DB 쿼리
  │    - DTO 매핑 (Entity → Response DTO)
  │
  ▼ (3) TypeORM → MySQL (SELECT ... LIMIT/OFFSET)
  │
  ▼ (4) 응답: 200 OK
    { success: true, code: 200, message: "..", data: { items: [...], meta: { total, page }}}
  │
  ▼ (5) Frontend: 렌더링
```

---

## 🔐 보안 설계

### 인증·권한
- 권장 방식: JWT (access token + optional refresh token)
  - Access token: 짧은 수명(예: 15m), Refresh token: 안전한 저장소(HTTP-only cookie 또는 서버 세션)
  - 모든 보호된 엔드포인트에서 `Authorization: Bearer {token}` 검증
- 인증 흐름:
  - 로그인 → `AuthController` 발급 → 클라이언트는 토큰 저장/전송
  - `AuthGuard` / 역할 기반 권한(예: `@Roles()`)

### CORS
- 제한적 허용: production 도메인만 허용 (예: `https://your-domain.com`)
- NestJS: `app.enableCors({ origin: ['https://...'], credentials: true })`
- 개발: `http://localhost:3000` 허용하되 production 설정과 분리

### TLS
- TLS(HTTPS) 의무화: 모든 외부 트래픽 TLS 적용
- 정적 자산 및 API 엔드포인트 모두 HTTPS
- 추천: CloudFront + ACM 또는 NGINX에서 Let’s Encrypt/ACM 사용

### 시크릿 관리
- 절대 `.env.production`과 같은 민감정보를 Git에 커밋 금지
- 권장: AWS Secrets Manager / SSM Parameter Store 또는 Vault
- Docker: 시크릿 볼트 또는 ECS/EKS Secret 통합 사용

### 추가 보안 권고
- 입력 검증: `class-validator` + DTO로 모든 입력 검증
- 보안 헤더: `helmet()` 적용
- Rate limiting: `express-rate-limit` 또는 NestJS rate-limit 미들웨어
- CSRF: SPA에서 JWT 사용 시 CSRF 리스크 최소화(Refresh token 쿠키 사용 시 주의)
- 로깅/모니터링: 실패 로그인, 이상 트래픽 알림

---

## ⚡ 성능 최적화 포인트

### Frontend
- 코드 분할(React.lazy), 이미지 최적화(WebP), PWA 캐싱 전략
- API 호출 최소화: 배치/지연 로딩, 클라이언트 캐시(in-memory/localStorage)
- CDN으로 정적 자원 제공, Brotli/Gzip 압축

### Backend
- DB
  - 인덱스 설계: 조회·조인 조건에 인덱스 추가
  - 페이징: Cursor 기반 페이징 고려 (대량 데이터)
  - N+1 문제: `leftJoinAndSelect` 적절 사용, `relations` 제어
- 캐싱
  - Redis를 활용한 응답/쿼리 캐시 (빈번 조회되는 리소스)
  - HTTP 캐시 헤더 적용 (ETag, Cache-Control)
- 연결/자원
  - DB 커넥션 풀 적절한 사이즈
  - Node.js 프로세스 모니터링(메모리, event loop)
- 코드
  - DTO로 불필요한 필드 제거 → 전송 오버헤드 감소
  - 비동기 작업은 큐(예: Bull)로 오프로드
- 응답 포맷
  - 필요한 필드만 직렬화 (serialization options)

---

## 🚢 배포 아키텍처 개요 (EC2 + RDS, Docker)

### 권장 구성 (간단 요약)
- EC2 인스턴스(또는 Auto Scaling Group)에서 Docker 컨테이너 실행 (또는 ECS)
  - 컨테이너: backend-nestjs (Node 18), 빌드된 `dist/main.js`
  - 앞단: NGINX reverse proxy (TLS 종료, 정적 제공, HTTP → HTTPS 리다이렉션)
- DB: AWS RDS MySQL (다중 AZ 권장)
- 캐시: Redis (ElastiCache)
- 로깅/모니터링: CloudWatch / Prometheus + Grafana
- 시크릿: AWS Secrets Manager / SSM

### 배포 예시 다이어그램

```
Internet
  │
  ▼
Route 53 → ACM (TLS)
  │
  ▼
ALB / NGINX (TLS Termination, WAF)
  │
  ├── Frontend (S3 + CloudFront) (정적)
  │
  └── Backend (EC2 Auto Scaling / ECS)
        ├─ Container: backend-nestjs (Docker)
        └─ Sidecar: nginx / metrics exporter
  │
  ▼
AWS RDS MySQL  (Multi-AZ)
  │
  ▼
ElastiCache Redis (optional)
```

### Docker / Run
- Dockerfile: Dockerfile — TypeScript 빌드 → `node dist/main`
- 런타임 설정:
  - `NODE_ENV=production`
  - 환경변수는 Secrets Manager 또는 ECS Task Definition / Systemd unit 파일에서 주입
- Health check: `/api/health` 엔드포인트 구현 (Liveness / Readiness)

---

## ✅ 검토 체크리스트

```
[ ] 아키텍처 전반
  [ ] Frontend와 Backend의 API 계약(요청/응답) 일치
  [ ] 글로벌 prefix `/api`와 프록시 경로 일치
  [ ] 환경별(DEV/PROD) 설정 분리

[ ] 코드 품질
  [ ] DTO + ValidationPipe 적용 여부
  [ ] 서비스/리포지토리 계층 분리
  [ ] 비즈니스 로직이 컨트롤러에 과도하게 있지 않은가

[ ] 데이터베이스
  [ ] 마이그레이션 도구 사용 (synchronize=false)
  [ ] 인덱스/외래키 검토
  [ ] 커넥션 풀 설정 확인

[ ] 보안
  [ ] TLS가 전 구간 적용되어 있는가
  [ ] CORS origin이 제한되어 있는가
  [ ] 시크릿이 저장소(Secrets Manager)에 있는가
  [ ] 토큰 만료/리프레시 전략이 설계되어 있는가
  [ ] Helmet, RateLimit 적용 여부

[ ] 성능·운영
  [ ] 캐싱 전략(Redis) 정의 여부
  [ ] 로그 및 지표 수집(로그 레벨, 트레이스) 설정
  [ ] Health check 및 자동 복구 설정
  [ ] 배치/큐(비동기) 작업 분리

[ ] CI/CD & 배포
  [ ] Docker 이미지 빌드/스캔 자동화
  [ ] 비밀값은 CI에 노출되지 않는가
  [ ] 배포 전용 스테이지(스테이징) 존재
  [ ] 롤백/DB 마이그레이션 전략 수립

[ ] 운영 보완
  [ ] 백업(자동 스냅샷) 설정 (RDS)
  [ ] 비용 모니터링 및 알람(예: CPU, RDS IOPS)
```

---

## 부록 — 운영상 권장 체크 (간단 힌트)
- Production: `DATABASE_SYNCHRONIZE=false` 반드시 설정, 마이그레이션 사용.  
- 절대: 민감정보(`.env.production`)를 레포에 커밋하지 마세요.  
- 로그: request id(Trace ID) 주입 → 분산 트레이싱(Zipkin, X-Ray) 고려.  
- 보안 업데이트: Node, 라이브러리 정기적 업데이트(Dependabot 권장).

---