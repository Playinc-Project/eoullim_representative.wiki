# 어울림 (Eoullim) - Diagrams 가이드

**최종 업데이트**: 2025-12-27  
**버전**: MVP v1.1 (NestJS)

---

## 작업 단계

1. 시스템 아키텍처 다이어그램(텍스트) 및 간단 설명 작성  
2. 데이터 흐름 다이어그램: 게시글 Create/Read, 댓글 흐름 작성  
3. 사용자 플로우: 회원가입 → 로그인 → 게시글 작성  
4. ER 다이어그램(엔티티 관계 요약) 작성  
5. 배포 흐름도: CI → 이미지 → EC2 실행  
6. 다이어그램 기호 및 읽는 법 제공

---

## 🎯 다이어그램 개요

이 문서는 시스템 구조와 주요 흐름을 텍스트 다이어그램으로 제공하여 코드/운영팀이 빠르게 아키텍처를 이해하도록 돕습니다.

```
1. 시스템 아키텍처 다이어그램
2. 데이터 흐름 다이어그램 (Create/Read/Comment)
3. 사용자 플로우 (SignUp → Login → Create Post)
4. ER 다이어그램
5. 배포 흐름 (CI → Image → EC2)
6. 읽는 법 / 기호 설명
```

---

## 1️⃣ 시스템 아키텍처 다이어그램 (텍스트 + 설명)

### 전체 시스템 구조

```
┌──────────────────────────────────────────────────────────────┐
│                       사용자 (브라우저 / 모바일)             │
└──────────────────────────────┬───────────────────────────────┘
                               │
           ┌───────────────────┴───────────────────┐
           ▼                                       ▼
     ┌──────────────┐                       ┌───────────────┐
     │ Frontend     │                       │ CDN / DNS     │
     │ (React SPA)  │                       │ (CloudFront,   │
     │ static files │                       │  Route53)      │
     └──────────────┘                       └──────┬────────┘
               │                                     │
               │ HTTP(S)                              ▼
               │                             ┌────────────────┐
               ▼                             │ Edge Cache / S3 │
       ┌────────────────┐                    └────────────────┘
       │ Reverse Proxy   │
       │ (NGINX / ALB)   │
       └──────┬──────────┘
              │
   ┌──────────┼──────────┬──────────┐
   ▼          ▼          ▼          ▼
┌─────┐   ┌─────┐    ┌─────┐    ┌────────┐
│API  │   │API  │    │Worker│   │Metrics │
│(Nest│   │(Nest│    │/Jobs  │   │/Logging│
│  JS) │   │  JS)│    │(Bull) │   │Exporter│
└─────┘   └─────┘    └─────┘    └────────┘
   │           │           │
   └───────────┴───────────┘
              │
              ▼
       ┌────────────────┐
       │   AWS RDS MySQL │
       └────────────────┘
              │
              ▼
         (Optional) Redis (Cache / Session)
```

설명:
- Frontend는 CDN(S3+CloudFront)에서 제공되는 React SPA이며, 모든 API 요청은 `/api/*` (NestJS)로 향합니다.  
- Reverse proxy (NGINX 또는 ALB)는 TLS 종료, 정적 라우팅, 로드밸런싱을 담당합니다.  
- Backend는 Docker로 패키징되어 EC2/ECS에서 실행 가능. DB는 AWS RDS MySQL, 캐시는 Redis 권장.

---

## 2️⃣ 데이터 흐름 다이어그램

### 2-1. 게시글 생성(Create Post) 흐름

```
User (WritePage)
  │
  ▼
1) Frontend: postAPI.create({ userId, title, content })
  - Axios POST /api/posts  (Authorization: Bearer {token})
  │
  ▼
2) Reverse Proxy → NestJS `PostsController.createPost(@Body() PostRequestDTO)`
  │
  ▼
3) `PostsService.createPost(userId, dto)`
  - 사용자 존재 확인
  - DTO 검증 (ValidationPipe)
  - 트랜잭션 시작
  - postRepository.save(postEntity)
  │
  ▼ SQL INSERT
4) MySQL: INSERT INTO posts (...)
  │
  ▼
5) Response 201 { success, code:201, message, data: { id, ... } }
  │
  ▼
6) Frontend: UI 업데이트 / 목록 재요청
```

핵심 포인트:
- 인증: 요청은 토큰으로 보호; 서비스 레벨에서 작성자(userId) 일치 여부 확인 권장.
- 트랜잭션: post 생성 및 post 관련 메타 업데이트(댓글 카운트 등)가 있다면 트랜잭션 경계에서 처리.

### 2-2. 게시글 조회(Read) 흐름

```
User (Main Page)
  │
  ▼
1) Frontend: postAPI.getAll() → GET /api/posts?page=X&size=Y
  │
  ▼
2) NestJS `PostsController.getAllPosts()` → `PostsService.getAllPosts()`
  - 캐시 확인 (Redis)
  - 없으면 DB 조회 (pagination, indices)
  │
  ▼ SQL SELECT
3) MySQL: SELECT ... FROM posts ORDER BY createdAt DESC LIMIT, OFFSET
  │
  ▼
4) Response 200 { success, data: { items: [...], meta: { total, page } } }
  │
  ▼
5) Frontend: render list
```

최적화 포인트:
- 대량 데이터는 cursor-based pagination 고려, 캐싱 및 DTO 필드 축소로 네트워크 비용 절감.

### 2-3. 댓글 흐름 (Create Comment)

```
User (PostDetailPage)
  │
  ▼
1) Frontend: commentAPI.create(postId, userId, content) → POST /api/comments
  │
  ▼
2) NestJS `CommentsController.createComment({ postId, userId, content })`
  │
  ▼
3) `CommentsService.createComment(postId, userId, content)`
  - post 존재 확인
  - user 존재 확인
  - commentRepository.save(...)
  - (optional) postsRepository.increment comment count (transaction)
  │
  ▼ SQL INSERT
4) MySQL: INSERT INTO comments(...)
  │
  ▼
5) Response 201 -> Frontend updates comment list (or refetch)
```

주의:
- 프론트와 백엔드의 POST body/params 계약 일치 확인 필요 (현재 NestJS는 `POST /api/comments` body: {postId,userId,content} 지원).

---

## 3️⃣ 사용자 플로우 (회원가입 → 로그인 → 게시글 작성)

```
1) Signup (Frontend)
   - User fills email/password/username
   - POST /api/users/signup (UserRequestDTO)
   - Backend: UsersService.signup() -> hash password, save user
   - Response 201

2) Login
   - POST /api/users/login (LoginRequestDTO)
   - Backend: UsersService.login() -> verify pw, issue JWT (access [+ refresh])
   - Response 200 { token, user }

3) Create Post
   - Frontend stores token (localStorage or secure cookie)
   - POST /api/posts with Authorization header
   - Backend validates JWT (AuthGuard), then create post
   - Response 201 -> Frontend redirects to Main or PostDetail
```

보안 권장:
- Password hashing (bcrypt), refresh token은 HttpOnly cookie 권장, access token 짧은 수명.

---

## 4️⃣ ER 다이어그램 (엔티티 관계 요약)

```
┌─────────────┐
│   users     │
├─────────────┤
│ PK id       │
│ email (U)   │
│ password    │
│ username    │
│ profileImage│
│ bio         │
│ createdAt   │
│ updatedAt   │
└─────┬───────┘
      │ 1:N
      │
  ┌───┴───────────┬─────────────┐
  ▼               ▼             ▼
┌──────┐       ┌──────┐     ┌─────────┐
│ posts│       │comments│   │ messages│
├──────┤       ├───────┤    ├─────────┤
│ id   │       │ id    │    │ id      │
│ user_id FK ->│ post_id FK->│ sender_id FK
│ title│       │ user_id FK->│ recipient_id FK
│ content│     │ content│     │ content
│ view/like│   │ createdAt│   │ is_read
│ createdAt│   │ updatedAt│   │ createdAt
└────────┘    └────────┘    └─────────┘
```

관계:
- User 1:N Post  
- Post 1:N Comment  
- User 1:N Message (as sender), User 1:N Message (as recipient)

---

## 5️⃣ 배포 흐름도 (CI → 이미지 → EC2 실행)

### 배포(단계 요약)

```
1) 개발자가 `main` 브랜치에 Push
   └─ PR → Merge → GitHub Actions 트리거

2) GitHub Actions (.github/workflows/deploy.yml)
   - Checkout
   - Backend build (npm ci && npm run build)
   - Frontend build (npm ci && npm run build)
   - 테스트 & 보안 스캔
   - Docker image build (backend-nestjs)
   - docker push to registry (ECR / DockerHub)

3) 대상 서버(EC2)에서 배포 방식 (본 프로젝트는 A 활용)
   - Option A (pull + docker-compose):
     - SSH -> git pull or docker-compose pull
     - docker-compose up -d
   - Option B (ECS):
     - Update ECS task definition with new image tag
     - force-new-deployment

4) Health check & monitoring
   - ALB / NGINX health check endpoint `/api/health`
   - CloudWatch / Prometheus 알람
```

텍스트 다이어그램:

```
Git Push (main)
  │
  ▼
GitHub Actions (Build & Test)
  │
  ├─ Build Backend -> Docker Image
  ├─ Build Frontend -> Static bundle (S3/CloudFront)
  └─ Push Images -> Registry (ECR/DockerHub)
  │
  ▼
Deploy target (EC2 or ECS)
  ├─ EC2: `docker-compose pull && docker-compose up -d`
  └─ ECS: update service -> new task runs
  │
  ▼
Health Check -> OK -> Traffic routed
```

권장:
- CI에서 이미지에 immutable 태그(sha) 사용, 배포 시 태그로 롤백 가능하도록 구성.
- 배포 전 Canary 또는 Blue-Green 전략 고려.

---

## 6️⃣ 읽는 법 / 기호 설명

```
┌──────┐  = 시스템 컴포넌트 (서버, DB, 서비스)
  ↓ / →   = 데이터 흐름 / 요청
  1:N     = 일대다 관계
  FK      = Foreign Key (외래키)
  PK      = Primary Key (기본키)
[ ]      = 사용자 액션
( )      = 주석 / 상세설명
```

읽기 팁:
1. 상단 ↘ 하단 방향으로 흐름을 따라 읽으세요.  
2. 화살표는 실제 네트워크/데이터 흐름(요청 → 처리 → 응답)을 의미합니다.  
3. 병렬 블록은 동시 처리 가능한 컴포넌트를 나타냅니다.  
4. 배포 흐름은 코드 변경 → 이미지 생성 → 레지스트리 푸시 → 실행 순서로 읽습니다.

---

## 성능 & 운영 메트릭(요약 권장값)

- API 응답 목표: GET /posts < 200ms, POST /posts < 500ms  
- Health endpoint: `/api/health` (200 OK)  
- 모니터링: 요청률, 에러율, 응답시간, DB 커넥션 사용량, Redis 히트율

---