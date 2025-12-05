# 어울림 (Eoullim) - Architecture 가이드

## 🏗️ 2. Architecture - 시스템 아키텍처 설명

**최종 업데이트**: 2025-12-04  
**버전**: MVP v1.0

---

## 🎯 아키텍처 개요

### 1-1. 전체 시스템 구조

```
┌─────────────────────────────────────────────────────────────┐
│                        사용자 (클라이언트)                    │
└────────────────────────┬─────────────────────────────────────┘
                         │
        ┌────────────────┴────────────────┐
        ▼                                  ▼
   ┌─────────────┐              ┌─────────────────┐
   │  Frontend   │              │   AWS Route 53   │
   │  (React)    │              │  (DNS)           │
   │  localhost  │              │                  │
   │  :3000      │              └──────┬──────────┘
   └─────────────┘                     │
        │                              ▼
        │              ┌───────────────────────────┐
        │              │   AWS CloudFront          │
        │              │   (CDN)                   │
        │              └────────┬──────────────────┘
        │                       │
        │              ┌────────┴──────────┐
        │              ▼                   ▼
        │          ┌──────────┐       ┌──────────┐
        │          │ S3       │       │ API GW   │
        │          │ (Static) │       │          │
        │          └──────────┘       └────┬─────┘
        │                                  │
        ▼                                  ▼
   ┌──────────────────┐          ┌─────────────────┐
   │  AWS ALB         │          │  AWS ALB        │
   │  (로드 밸런서)    │          │  (로드 밸런서)   │
   └────────┬─────────┘          └────────┬────────┘
            │                             │
            ▼                             ▼
   ┌──────────────────────────────────────────┐
   │  AWS ECS Fargate (Container Orchestration)│
   │  ┌─────────────────────────────────────┐ │
   │  │ Task 1: Spring Boot (Port 8080)    │ │
   │  │ Task 2: Spring Boot (Port 8080)    │ │
   │  │ Task 3: Spring Boot (Port 8080)    │ │
   │  └─────────────────────────────────────┘ │
   └──────────┬───────────────────────────────┘
              │
              ▼
        ┌─────────────────┐
        │  AWS RDS MySQL  │
        │  (데이터베이스) │
        │  Port 3306      │
        └─────────────────┘
```

### 1-2. 계층 구조 (Layered Architecture)

```
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│  Frontend Layer (React)                                     │
│  ├─ UI 컴포넌트                                             │
│  ├─ 라우팅 (React Router)                                   │
│  └─ 상태 관리 (localStorage, Context)                       │
│                                                              │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  API Layer (REST)                                          │
│  ├─ HTTP 통신 (Axios)                                      │
│  ├─ 요청/응답 처리                                         │
│  └─ 에러 처리                                              │
│                                                              │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  Controller Layer (Spring Boot)                            │
│  ├─ @RestController                                        │
│  ├─ 요청 매핑                                              │
│  └─ 응답 직렬화                                            │
│                                                              │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  Service Layer (비즈니스 로직)                              │
│  ├─ @Service                                               │
│  ├─ 비즈니스 로직                                          │
│  └─ 트랜잭션 관리 (@Transactional)                         │
│                                                              │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  Repository Layer (데이터 접근)                            │
│  ├─ @Repository                                            │
│  ├─ JpaRepository 상속                                     │
│  └─ CRUD 쿼리 자동 생성                                    │
│                                                              │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  Domain Layer (엔티티)                                     │
│  ├─ @Entity                                                │
│  ├─ User, Post, Comment, Message                           │
│  └─ 데이터베이스 매핑                                      │
│                                                              │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  Database Layer (MySQL)                                    │
│  ├─ users 테이블                                           │
│  ├─ posts 테이블                                           │
│  ├─ comments 테이블                                        │
│  └─ messages 테이블                                        │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## 📊 데이터 흐름 (Data Flow)

### 2-1. 게시글 생성 흐름 (Create)

```
사용자 입력
│
▼
┌────────────────────────────────────┐
│ WritePage (React Component)         │
│ - 제목 입력                        │
│ - 내용 입력                        │
│ - "게시" 버튼 클릭                 │
└────────┬───────────────────────────┘
         │
         ▼
┌────────────────────────────────────┐
│ api.js (Axios)                     │
│ - postAPI.create() 호출            │
│ - POST /api/posts                  │
│ - { title, content, userId }       │
└────────┬───────────────────────────┘
         │
         ▼ HTTP POST
┌────────────────────────────────────┐
│ PostController (Spring Boot)       │
│ - @PostMapping("/posts")           │
│ - @RequestBody CreatePostRequest   │
└────────┬───────────────────────────┘
         │
         ▼
┌────────────────────────────────────┐
│ PostService                        │
│ - @Transactional                   │
│ - 비즈니스 로직 검증               │
│ - postRepository.save(post)        │
└────────┬───────────────────────────┘
         │
         ▼
┌────────────────────────────────────┐
│ PostRepository (JPA)               │
│ - extends JpaRepository            │
│ - save() 자동 생성                 │
└────────┬───────────────────────────┘
         │
         ▼ SQL INSERT
┌────────────────────────────────────┐
│ MySQL Database                     │
│ INSERT INTO posts (                │
│   title, content, user_id, ...     │
│ ) VALUES (...)                     │
└────────┬───────────────────────────┘
         │
         ▼ 201 Created
┌────────────────────────────────────┐
│ PostController (응답)               │
│ - ResponseEntity<PostResponse>     │
│ - HTTP 201 Created                 │
│ - { id, title, content, ... }      │
└────────┬───────────────────────────┘
         │
         ▼ JSON 응답
┌────────────────────────────────────┐
│ Frontend (React)                   │
│ - 응답 받음                        │
│ - 메인 페이지로 이동               │
│ - 게시글 목록 새로고침             │
│ - 새로 생성된 게시글 표시          │
└────────────────────────────────────┘
```

### 2-2. 게시글 조회 흐름 (Read)

```
사용자 액션 (메인 페이지 로드)
│
▼
┌────────────────────────────────────┐
│ Main Page (React Component)        │
│ - useEffect(() => loadPosts, [])   │
└────────┬───────────────────────────┘
         │
         ▼
┌────────────────────────────────────┐
│ api.js (Axios)                     │
│ - postAPI.getAll() 호출            │
│ - GET /api/posts                   │
└────────┬───────────────────────────┘
         │
         ▼ HTTP GET
┌────────────────────────────────────┐
│ PostController                     │
│ - @GetMapping("/posts")            │
└────────┬───────────────────────────┘
         │
         ▼
┌────────────────────────────────────┐
│ PostService                        │
│ - findAll()                        │
│ - 모든 게시글 조회                 │
└────────┬───────────────────────────┘
         │
         ▼
┌────────────────────────────────────┐
│ PostRepository (JPA)               │
│ - findAll() 자동 생성              │
└────────┬───────────────────────────┘
         │
         ▼ SQL SELECT
┌────────────────────────────────────┐
│ MySQL Database                     │
│ SELECT * FROM posts                │
│ ORDER BY created_at DESC           │
└────────┬───────────────────────────┘
         │
         ▼ 게시글 목록
┌────────────────────────────────────┐
│ PostController (응답)               │
│ - List<PostResponse>               │
│ - HTTP 200 OK                      │
│ - [ { id, title, content, ... } ]  │
└────────┬───────────────────────────┘
         │
         ▼ JSON 배열
┌────────────────────────────────────┐
│ Frontend (React)                   │
│ - 응답 받음                        │
│ - setState(posts)                  │
│ - .map()으로 게시글 렌더링         │
└────────────────────────────────────┘
```

---

## 🔌 모듈별 아키텍처

### 3-1. Frontend 아키텍처

```
React Application (localhost:3000)

┌──────────────────────────────────────┐
│         App.js (Root)                │
│    ├─ Router (React Router v6)       │
│    ├─ Routes                         │
│    └─ Protected Routes               │
└─────────────┬──────────────────────┘
              │
    ┌─────────┴──────────┬──────────────┐
    ▼                    ▼              ▼
┌─────────────┐  ┌─────────────┐  ┌──────────────┐
│Components   │  │Pages        │  │Services      │
│(재사용)     │  │(Route Page) │  │(API Call)    │
├─────────────┤  ├─────────────┤  ├──────────────┤
│Auth/        │  │Splash      │  │api.js        │
│Signup       │  │Login       │  │ ├ authAPI    │
│             │  │Main        │  │ ├ postAPI    │
│Common/      │  │Board       │  │ ├ commentAPI │
│Header       │  │WritePage   │  │ ├ messageAPI │
│Navigation   │  │PostDetail  │  │ └ ...        │
│             │  │Profile     │  │              │
│             │  │Messages    │  │              │
│             │  │Withdraw    │  │              │
└─────────────┘  └─────────────┘  └──────────────┘
```

**주요 폴더**:

```
src/
├── components/
│   ├── Auth/
│   │   ├── Login.jsx
│   │   ├── Signup.jsx
│   │   └── Auth.css
│   ├── Common/
│   │   ├── Header.jsx
│   │   └── ...
│   └── ...
├── pages/
│   ├── Splash/
│   ├── Main/
│   ├── Board/
│   ├── Post/
│   ├── Message/
│   └── Profile/
├── services/
│   └── api.js (★ 핵심)
├── App.js
├── App.css
└── index.js
```

### 3-2. Backend 아키텍처

```
Spring Boot Application (localhost:8080)

┌───────────────────────────────────────┐
│      EoullimApplication.java          │
│      @SpringBootApplication           │
└─────────────┬───────────────────────┘
              │
    ┌─────────┴──────────┬──────────────┐
    ▼                    ▼              ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│Controllers   │  │Services      │  │Repositories  │
│(@RestCtrlr)  │  │(@Service)    │  │(JpaRepository)
│              │  │              │  │              │
│ PostCtrlr    │  │ PostService  │  │PostRepository│
│ UserCtrlr    │  │ UserService  │  │UserRepository│
│ CommentCtrlr │  │ CommentSvc   │  │CommentRepo   │
│ MessageCtrlr │  │ MessageSvc   │  │MessageRepo   │
└──────┬───────┘  └──────┬───────┘  └──────┬───────┘
       │                 │                 │
       └─────────────────┴─────────────────┘
                    │
                    ▼
            ┌──────────────────┐
            │  Domain Entities │
            │  (@Entity)       │
            │                  │
            │ User             │
            │ Post             │
            │ Comment          │
            │ Message          │
            └──────┬───────────┘
                   │
                   ▼
            ┌──────────────────┐
            │   MySQL Database │
            │                  │
            │ users table      │
            │ posts table      │
            │ comments table   │
            │ messages table   │
            └──────────────────┘
```

**주요 파일 구조**:

```
backend/src/main/java/com/eoullim/

├── controller/
│   ├── UserController.java
│   ├── PostController.java
│   ├── CommentController.java
│   └── MessageController.java
│
├── service/
│   ├── UserService.java
│   ├── PostService.java
│   ├── CommentService.java
│   └── MessageService.java
│
├── repository/
│   ├── UserRepository.java
│   ├── PostRepository.java
│   ├── CommentRepository.java
│   └── MessageRepository.java
│
├── domain/
│   ├── User.java
│   ├── Post.java
│   ├── Comment.java
│   └── Message.java
│
├── config/
│   └── CorsConfig.java
│
├── exception/
│   └── GlobalExceptionHandler.java
│
└── EoullimApplication.java
```

### 3-3. Database 아키텍처

```
MySQL Database (localhost:3306 또는 AWS RDS)

┌─────────────────────────────────────────┐
│         Database: eoullim               │
├─────────────────────────────────────────┤
│                                         │
│  users 테이블                          │
│  ├─ id (PK)                            │
│  ├─ email (UNIQUE)                     │
│  ├─ password (hashed)                  │
│  ├─ username                           │
│  ├─ created_at                         │
│  └─ updated_at                         │
│                      │                 │
│  posts 테이블        │ (FK)            │
│  ├─ id (PK)          │                 │
│  ├─ user_id ────────┘                 │
│  ├─ title                              │
│  ├─ content                            │
│  ├─ view_count                         │
│  ├─ like_count                         │
│  ├─ created_at                         │
│  └─ updated_at                         │
│          │                             │
│          │ (FK)                        │
│  comments 테이블    │                  │
│  ├─ id (PK)         │                  │
│  ├─ post_id ────────┘                 │
│  ├─ user_id ────────┐                 │
│  ├─ content         │                 │
│  ├─ created_at      │ (FK)            │
│  └─ updated_at      │                 │
│                     │                 │
│  messages 테이블    │                 │
│  ├─ id (PK)         │                 │
│  ├─ sender_id ──────┘                 │
│  ├─ recipient_id ────────────────────┘
│  ├─ content                            │
│  ├─ is_read                            │
│  ├─ created_at                         │
│  └─ deleted_at                         │
│                                         │
└─────────────────────────────────────────┘
```

---

## 🔄 Request/Response 사이클

### 4-1. 표준 API 응답 형식

```javascript
// 성공 응답 (HTTP 200)
{
  "success": true,
  "code": 200,
  "message": "요청이 성공했습니다",
  "data": {
    "id": 1,
    "title": "게시글 제목",
    "content": "게시글 내용",
    "createdAt": "2025-12-04T10:30:00Z"
  }
}

// 생성 응답 (HTTP 201)
{
  "success": true,
  "code": 201,
  "message": "리소스가 생성되었습니다",
  "data": {
    "id": 1,
    "title": "게시글 제목",
    ...
  }
}

// 에러 응답 (HTTP 400/404/500)
{
  "success": false,
  "code": 404,
  "message": "게시글을 찾을 수 없습니다",
  "data": null
}
```

### 4-2. 주요 API 엔드포인트

```
User API:
POST   /api/users/signup          # 회원가입
POST   /api/users/login           # 로그인
GET    /api/users/:id             # 사용자 조회
PUT    /api/users/:id             # 사용자 수정
DELETE /api/users/:id             # 사용자 삭제

Post API:
GET    /api/posts                 # 모든 게시글 조회
POST   /api/posts                 # 게시글 생성
GET    /api/posts/:id             # 게시글 상세 조회
PUT    /api/posts/:id             # 게시글 수정
DELETE /api/posts/:id             # 게시글 삭제

Comment API:
POST   /api/comments              # 댓글 생성
GET    /api/comments/post/:postId # 게시글의 댓글 조회
PUT    /api/comments/:id          # 댓글 수정
DELETE /api/comments/:id          # 댓글 삭제

Message API:
POST   /api/messages              # 쪽지 발송
GET    /api/messages/received/:id # 받은 쪽지 조회
GET    /api/messages/sent/:id     # 보낸 쪽지 조회
DELETE /api/messages/:id          # 쪽지 삭제
```

---

## 🔐 보안 설계

### 5-1. 인증 및 권한

```
┌─────────────────────────────────┐
│  Frontend (localStorage)         │
│  ├─ token (JWT 또는 session)    │
│  └─ currentUser { id, email }   │
└────────────┬────────────────────┘
             │
             ▼ Authorization Header
        ┌────────────────────┐
        │ Backend            │
        │ - 토큰 검증       │
        │ - 권한 확인       │
        └────────┬───────────┘
                 │
             ▼ @Transactional
        ┌────────────────────┐
        │ Service Layer      │
        │ - 소유자 확인      │
        │ - CRUD 권한 체크   │
        └────────┬───────────┘
                 │
             ▼ JPA Query
        ┌────────────────────┐
        │ Database           │
        │ - 데이터 조회      │
        └────────────────────┘
```

### 5-2. 데이터 보호

```
① 비밀번호 저장
   사용자 입력 → 해싱 → 저장
   (평문 저장 금지!)

② API 호출 인증
   모든 API 요청에 Authorization 헤더 포함
   Header: Authorization: Bearer {token}

③ HTTPS/TLS 암호화
   - 배포 시: CloudFront (HTTPS 강제)
   - 로컬: HTTP (개발용)

④ CORS 설정
   - 허용된 origin만 요청 가능
   - credentials 포함 설정
```

---

## 📈 성능 최적화

### 6-1. Frontend 최적화

```
1️⃣ 번들 크기 최소화
   - Code Splitting (React.lazy)
   - Tree Shaking (미사용 코드 제거)
   - Production Build (npm run build)

2️⃣ 렌더링 최적화
   - useCallback, useMemo 사용
   - 불필요한 리렌더링 방지
   - 가상 스크롤링 (장 목록)

3️⃣ 네트워크 최적화
   - 이미지 최적화 (WebP)
   - 캐싱 (localStorage)
   - API 요청 최소화
```

### 6-2. Backend 최적화

```
1️⃣ 데이터베이스 최적화
   - 인덱싱 (@Index)
   - 지연 로딩 (@LazyCollection)
   - N+1 쿼리 문제 해결

2️⃣ 응답 최적화
   - DTO 사용 (Entity 직접 반환 금지)
   - Pagination (한 번에 모든 데이터 금지)
   - 캐싱 (자주 사용하는 데이터)

3️⃣ 처리 최적화
   - 비동기 처리 (@Async)
   - 배치 처리 (대량 데이터)
   - 트랜잭션 최적화 (범위 축소)
```

---

## 🚀 배포 아키텍처 (STEP 16-20)

### 7-1. AWS 서버리스 구조

```
┌────────────────────────────────────┐
│         사용자 (인터넷)             │
└─────────────┬──────────────────────┘
              │
              ▼
        ┌─────────────────────────────┐
        │   Route 53 (DNS)            │
        │   eoullim.com → CloudFront  │
        └──────────┬──────────────────┘
                   │
        ┌──────────┴──────────┐
        ▼                     ▼
    ┌─────────┐          ┌──────────────┐
    │ S3      │          │ API Gateway  │
    │(정적)   │          │              │
    └─────────┘          └────┬─────────┘
                               │
                               ▼
                        ┌──────────────┐
                        │ ALB 로드분산 │
                        └────┬─────────┘
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
        ┌──────────┐  ┌──────────┐  ┌──────────┐
        │ ECS Task │  │ ECS Task │  │ ECS Task │
        │ (Spring) │  │ (Spring) │  │ (Spring) │
        └─────┬────┘  └─────┬────┘  └─────┬────┘
              └──────────┬──────────────┘
                         │
                         ▼
                  ┌──────────────┐
                  │ RDS MySQL    │
                  │ (Managed DB) │
                  └──────────────┘
```

### 7-2. CI/CD 파이프라인

```
Git Push
   │
   ▼
GitHub Actions
   │
   ├─ Build Frontend
   │  └─ npm run build
   │
   ├─ Build Backend
   │  └─ mvn clean install
   │
   ├─ Docker 이미지 생성
   │  └─ docker build
   │
   ├─ AWS ECR에 push
   │  └─ docker push
   │
   ├─ ECS 업데이트
   │  └─ force-new-deployment
   │
   └─ 배포 완료!
```

---

## 📝 설계 패턴

### 8-1. 사용된 패턴

```
1️⃣ MVC (Model-View-Controller)
   - Model: Entity
   - View: React Component
   - Controller: Spring @RestController

2️⃣ Repository Pattern
   - Data Access 추상화
   - JpaRepository 상속

3️⃣ Service Pattern
   - 비즈니스 로직 분리
   - 트랜잭션 관리

4️⃣ DTO Pattern
   - 계층 간 데이터 전달
   - Entity ≠ API Response

5️⃣ Singleton Pattern
   - Spring Bean (자동)
   - @Component, @Service, @Repository

6️⃣ Factory Pattern
   - Spring DI Container
   - @Autowired (자동 주입)
```

---

## 🔗 컴포넌트 간 통신

### 9-1. Frontend ↔ Backend 통신

```
┌─ Frontend (React) ─────────────────────────────┐
│                                                 │
│  const [posts, setPosts] = useState([]);       │
│                                                 │
│  useEffect(() => {                             │
│    postAPI.getAll()                            │
│      .then(res => setPosts(res.data))          │
│      .catch(err => console.error(err));        │
│  }, []);                                       │
│                                                 │
└──────────────────┬──────────────────────────────┘
                   │ Axios (HTTP)
                   ▼
┌─ Backend (Spring Boot) ────────────────────────┐
│                                                 │
│  @RestController                               │
│  public class PostController {                 │
│    @GetMapping("/posts")                       │
│    public ResponseEntity<?> getAllPosts() {    │
│      List<Post> posts = postService.getAll(); │
│      return ResponseEntity.ok(posts);          │
│    }                                           │
│  }                                             │
│                                                 │
└──────────────────┬──────────────────────────────┘
                   │ JSON Response
                   ▼
┌─ Database (MySQL) ─────────────────────────────┐
│  SELECT * FROM posts;                          │
└────────────────────────────────────────────────┘
```

---

## ✅ 체크리스트

### 아키텍처 검토 항목

```
[ ] 계층 구조
  [ ] Controller, Service, Repository 분리
  [ ] 각 계층의 책임 명확
  [ ] 의존성 방향 일방향 (위 → 아래)

[ ] 데이터 흐름
  [ ] 모든 API 엔드포인트 명확
  [ ] Request/Response 형식 통일
  [ ] 에러 처리 일관성

[ ] 데이터베이스
  [ ] 테이블 설계 정규화
  [ ] 외래키 관계 올바름
  [ ] 인덱싱 최적화

[ ] 보안
  [ ] 인증 메커니즘 구현
  [ ] 권한 확인 로직
  [ ] 민감 정보 보호

[ ] 성능
  [ ] N+1 쿼리 해결
  [ ] 캐싱 전략
  [ ] 응답 시간 모니터링
```

---

**다음 문서**: [[Modules - 주요 모듈별 상세 문서](https://claude.ai/chat/modules.md)](./modules.md)