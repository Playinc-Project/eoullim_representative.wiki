# 어울림 (Eoullim) - Modules 가이드

**최종 업데이트**: 2025-12-27  
**버전**: MVP v1.1 (NestJS)

---

## 🎯 모듈 개요

- **목적**: 프론트엔드(React)와 백엔드(NestJS) 사이의 모듈별 계약과 구현 위치를 명확히 하고, DB/배포 관련 핵심 정보를 제공한다.
- **주요 모듈**: Frontend, Backend (NestJS: Users, Posts, Comments, Messages), Database, DevOps

---

## 📱 1. Frontend Module (React)

- **구조(요약)**:
  - Frontend 소스: src
  - 핵심 폴더: `components`, `pages`, `services`(API 클라이언트), `App.js`, `index.js`
- **핵심 파일**:
  - API 클라이언트: api.js
- **주요 역할**:
  - UI 렌더링, 라우팅, 사용자 입력, 토큰 보관(localStorage), Authorization 헤더 자동 추가
  - API 호출 계약: `/api/*` 엔드포인트 호출 (응답은 `{ success, code, message, data }` 형태가 일반적)
- **핵심 포인트**:
  - 토큰 만료 처리: 응답 401 시 재로그인 로직 구현됨(인터셉터)
  - production base URL: `http://54.180.226.197/api` 또는 `REACT_APP_API_URL`을 이용

---

## 🖥️ 2. Backend (NestJS) Module 상세

공통: NestJS 앱은 글로벌 prefix `/api`가 적용됨 (`src/main.ts`) 및 DTO/ValidationPipe 사용.

### Users 모듈

- **파일 목록**
  - users.controller.ts  
  - users.service.ts  
  - user.dto.ts  
  - user.entity.ts  
  - users.module.ts
- **핵심 엔드포인트**
  - POST /api/users/signup — 회원가입 (`signup`)
  - POST /api/users/login — 로그인 (`login`)
  - GET /api/users — 전체 사용자 조회
  - GET /api/users/:id — 사용자 조회
  - GET /api/users/email/:email — 이메일 존재 확인
  - PUT /api/users/:id — 사용자 수정
  - DELETE /api/users/:id — 사용자 삭제
- **DTO / Entity 요약**
  - `UserRequestDTO` / `CreateUserDTO` / `LoginRequestDTO` — `class-validator`로 이메일/비밀번호/username 검증  
    (파일: user.dto.ts)
  - `User` 엔티티: id, email(uni), password, username, profileImage, bio, createdAt, updatedAt, relations(posts/comments/messages)  
    (파일: user.entity.ts)
- **주의사항**
  - 현재 `password`는 엔티티에 평문 필드로 정의돼 있으므로 저장 전 해싱이 서비스 레이어에서 반드시 수행되어야 함.

### Posts 모듈

- **파일 목록**
  - posts.controller.ts  
  - posts.service.ts  
  - post.dto.ts  
  - post.entity.ts  
  - posts.module.ts
- **핵심 엔드포인트**
  - POST /api/posts — 게시글 생성
  - GET /api/posts — 모든 게시글 조회
  - GET /api/posts/pagination?page=&size= — 페이징 조회
  - GET /api/posts/:id — 게시글 상세 조회
  - GET /api/posts/user/:userId — 사용자별 게시글
  - PUT /api/posts/:id — 게시글 수정
  - DELETE /api/posts/:id?userId=X — 게시글 삭제
  - POST /api/posts/:postId/comments — 게시글 하위 댓글 생성 (posts controller에서 연결)
  - PUT /api/posts/:id/like?userId=X — 좋아요 토글
- **DTO / Entity 요약**
  - `PostRequestDTO`: `userId`, `title`, `content` 검증 (파일: post.dto.ts)
  - `Post` 엔티티: id, userId, title, content, viewCount, likeCount, createdAt, updatedAt, comments relation  
    (파일: post.entity.ts)
- **성능 권장**:
  - 리스트 조회는 pagination(또는 cursor) 사용, 제목 검색용 인덱스 존재함 (엔티티에 @Index 적음)

### Comments 모듈

- **파일 목록**
  - comments.controller.ts  
  - comments.service.ts  
  - comment.dto.ts  
  - comment.entity.ts  
  - comments.module.ts
- **핵심 엔드포인트**
  - POST /api/comments — 댓글 생성 (body: { postId, userId, content })
  - GET /api/comments/post/:postId — 게시글의 댓글 조회
  - PUT /api/comments/:id?userId=X — 댓글 수정
  - DELETE /api/comments/:id?userId=X — 댓글 삭제
- **DTO / Entity 요약**
  - `CommentDTO`: id, postId, userId, content, createdAt, updatedAt (파일: comment.dto.ts)
  - `Comment` 엔티티: postId, userId 외래키, content, timestamps (파일: comment.entity.ts)
- **호환성**:
  - 프론트엔드에서는 `/comments` POST와 `/posts/:id/comments` 두 스타일을 모두 호출하는 케이스가 있으므로 둘 다 지원됨.

### Messages 모듈

- **파일 목록**
  - messages.controller.ts  
  - messages.service.ts  
  - message.dto.ts  
  - message.entity.ts  
  - messages.module.ts
- **핵심 엔드포인트**
  - POST /api/messages?senderId=X&recipientId=Y — 메시지 전송 (body.content)
  - GET /api/messages/received/:userId — 받은 쪽지 조회
  - GET /api/messages/sent/:userId — 보낸 쪽지 조회
  - DELETE /api/messages/:id?userId=X — 메시지 삭제
- **DTO / Entity 요약**
  - `MessageDTO`: id, senderId, senderName, recipientId, recipientName, content, createdAt (파일: message.dto.ts)
  - `Message` 엔티티: sender_id, recipient_id, content, timestamps (파일: message.entity.ts)

---

## 💾 Database: 엔티티 / 스키마 요약 & 마이그레이션 권장

- **엔티티 요약(핵심 컬럼)**:
  - `users`: id(PK), email(UNIQUE), password, username, profileImage, bio, createdAt, updatedAt  
    (엔티티: user.entity.ts)
  - `posts`: id(PK), user_id(FK), title, content, view_count, like_count, createdAt, updatedAt  
    (엔티티: post.entity.ts)
  - `comments`: id(PK), post_id(FK), user_id(FK), content, createdAt, updatedAt  
    (엔티티: comment.entity.ts)
  - `messages`: id(PK), sender_id(FK), recipient_id(FK), content, is_read, createdAt, updatedAt  
    (엔티티: message.entity.ts)
- **스키마 예시**: (MySQL 기준 — 필요한 인덱스는 엔티티에 선언되어 있음)
  - 외래키: posts.user_id → users.id, comments.post_id → posts.id, comments.user_id → users.id, messages.sender_id/recipient_id → users.id
  - 인덱스: 조회·검색·정렬 컬럼(작성시간, 유저ID, 제목 등)에 인덱스 권장
- **마이그레이션 권장**
  - production에서는 `synchronize=false` 설정 권장 (현재 `.env.production`에 설정됨)
  - 권장 도구: TypeORM CLI 마이그레이션 또는 `typeorm`/`db-migrate` 사용
  - 워크플로: schema 변경 → 마이그레이션 생성 → CI에서 마이그레이션 적용(롤백 전략 포함)
- **데이터 보안**
  - 민감 데이터(비밀번호)는 해시(Bcrypt 등) → 절대 평문 저장 금지
  - 백업: RDS 스냅샷 주기적 설정 권장

---

## 🐳 DevOps: Dockerfile / CI-CD 요약

- **Dockerfile (Backend)**:
  - 파일: Dockerfile  
  - 주요 흐름: Node 18-alpine 기반 → 의존성 설치(`npm ci --only=production`) → 소스 복사 → `npm run build` → `node dist/main` 실행 → 포트 8081 노출
- **CI/CD (GitHub Actions)**
  - 파일: deploy.yml
  - 요약:
    - 브랜치: main/develop 푸시/PR 트리거
    - 스텝: 체크아웃 → 백엔드(빌드/테스트) → 프론트엔드(설치/테스트/빌드) → 보안 스캔 → Docker 이미지 빌드 → 이미지 푸시 → (main) 배포 스크립트(예: SSH로 EC2에서 docker-compose 갱신) → 알림
  - 주의사항:
    - 시크릿: DockerHub/EC2/도메인/DB 크리덴셜은 GitHub Secrets로 관리
    - RDS/Secrets: CI에 민감정보 하드코딩 금지
- **권장 배포 패턴**
  - 빌드 이미지를 레지스트리(ECR/DockerHub)에 푸시 → 대상 서버(EC2/ECS)에서 Pull & 재시작 또는 ECS 서비스 업데이트
  - Health check, Rolling update 또는 Blue-Green 배포 고려

---

## 🔍 모듈별 코드 리뷰 체크리스트

- **Users**
  - - **DTO 검증**: `class-validator`가 모든 입력에 적용되어 있는가
  - - **비밀번호**: 저장 전 해싱(Bcrypt) 적용 여부
  - - **예외 처리**: 중복 이메일/권한 오류 명확하게 처리되는가
  - - **테스트**: 가입/로그인/프로필 수정 테스트 커버리지

- **Posts**
  - - **입력 검증**: `PostRequestDTO`로 userId/title/content 검증
  - - **권한 검사**: 수정/삭제 시 작성자 확인 로직 존재
  - - **페이징/인덱스**: 대량 조회 대비 pagination 구현 및 인덱스 확인
  - - **N+1 문제**: Post 조회 시 relations 로딩 방식 검토

- **Comments**
  - - **계약 일관성**: 프론트에서 보내는 POST body/params 형식과 컨트롤러 수신 방식 일치
  - - **권한 검사**: 수정/삭제 시 userId 검증
  - - **성능**: 특정 포스트의 댓글 조회 성능(인덱스 확인)

- **Messages**
  - - **입력 검증**: content 비어있음 방지
  - - **권한/보안**: 수신자/발신자 확인 로직, 삭제 권한 확인
  - - **비동기 처리**: 대량 발송 또는 알림 연동 시 큐 도입 고려

- **공통(Backend 전체)**
  - - **환경 변수 관리**: `NODE_ENV`, DB 접속정보, JWT 시크릿이 시크릿 매니저에 저장되는가
  - - **에러/로깅**: 일관된 에러 반환 형식 및 request-id 로깅
  - - **보안 미들웨어**: Helmet, CORS(허용 도메인만), Rate-limit 적용 여부
  - - **마이그레이션**: `synchronize=false`, 마이그레이션 기반 schema 관리
  - - **테스트**: 단위/통합 테스트 존재 및 CI에서 실행

---

## ✅ 빠른 권고 리스트 (우선 적용 항목)

- 1) 비밀번호 해시 적용(UsersService) — 긴급  
- 2) `.env.production` 같은 민감정보 Git에서 제거 → AWS Secrets Manager로 이전  
- 3) CI: 배포 스크립트에 롤백/health-check 단계 추가  
- 4) DB: 마이그레이션 스크립트 채택(TypeORM migration)  
- 5) CORS: production 도메인만 허용

---
