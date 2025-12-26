# 어울림 (Eoullim) 코드 위키

**프로젝트 상태**: MVP v1.0  
**배포(운영)**: EC2 (Docker) + RDS(MySQL), HTTP(포트 8081)

## 🚀 레포 네비게이션 (무엇을 먼저 볼지)
1. 이 페이지 (지금) — 협업의 진입점  
2. Overview — 빠른 시작, 주요 경로, API 요약  
3. Architecture — 전체 아키텍처, 데이터 흐름  
4. Modules — 모듈별 상세 (Users / Posts / Comments / Messages)  
5. Deploy(EC2 + RDS HTTP) — 운영 배포 절차

## 🧭 역할별 추천 읽기 순서
- Frontend 개발자: Overview → Modules(Frontend) → Architecture  
- Backend 개발자: Modules(Backend) → Architecture → Deploy  
- DevOps: Deploy → Architecture → Modules(Backend)  
- QA: Overview → Modules → Architecture

## 간단 체크리스트
- 레포 주요 폴더: backend-nestjs, frontend  
- 운영 엔드포인트(예시): http://54.180.226.197/api  
- 먼저 볼 문서: Overview → Modules → Deploy → Architecture

--------------------------------------------------------------------
WIKI: 2. Overview
--------------------------------------------------------------------
# Overview — 프로젝트 개요 및 시작하기

**최종 업데이트**: 2025-12-27  
**버전**: MVP v1.0  
**상태**: 배포 완료 (NestJS 기반)

## 요약
- 목적: React 프론트는 그대로, 백엔드를 Spring → NestJS(TypeScript)로 전환한 커뮤니티 플랫폼.  
- 핵심 기능: 회원가입/로그인, 게시글 CRUD, 댓글 CRUD, 1:1 쪽지, 프로필, 모바일 최적화.  
- 스택: React (Frontend), NestJS + TypeORM + TypeScript (Backend), MySQL(RDS) 운영, Docker, GitHub Actions.

## 빠른 시작 (최소 단계)
1) 레포 클론
```bash
git clone https://github.com/<org>/<repo>.git
cd <repo>
```
2) 전체 통합(권장: Docker Compose)
```bash
docker-compose up --build
```
3) Backend(개발)
```bash
cd backend-nestjs
npm ci
npm run start:dev        # 개발 (hot reload)
# 또는 프로덕션 빌드/실행
npm run build
NODE_ENV=production PORT=8081 npm run start:prod
```
4) Frontend(개발)
```bash
cd frontend
npm ci
npm start                # http://localhost:3001
```

## 주요 파일/경로
- main.ts (진입점: `/api` prefix, CORS)  
- app.module.ts (모듈 등록)  
- `backend-nestjs/src/users/*`, `posts/*`, `comments/*`, `messages/*`  
- .env.production (운영 DB 연결 정보)  
- api.js (프론트 API 클라이언트)  
- Dockerfile, docker-compose.yml (레포 루트)

## API 베이스
- 로컬: `http://localhost:8081/api`  
- 프로덕션(예시): `http://54.180.226.197/api`

## curl 예시
- 회원가입
```bash
curl -X POST http://localhost:8081/api/users/signup \
  -H "Content-Type: application/json" \
  -d '{"email":"user1@example.com","password":"pw123","username":"user1"}'
```
- 게시글 생성
```bash
curl -X POST http://localhost:8081/api/posts \
  -H "Content-Type: application/json" \
  -d '{"userId":1,"title":"제목","content":"내용"}'
```
- 댓글 생성(둘 중 하나)
```bash
curl -X POST http://localhost:8081/api/comments \
  -H "Content-Type: application/json" \
  -d '{"postId":1,"userId":1,"content":"댓글"}'

curl -X POST http://localhost:8081/api/posts/1/comments \
  -H "Content-Type: application/json" \
  -d '{"userId":1,"content":"댓글"}'
```

## FAQ (핵심)
- DB 접속 실패 → .env.production 내용과 RDS 보안그룹 확인  
- CORS 에러 → main.ts의 `enableCors` origin 리스트 확인  
- 포트 문제 → `PORT` 환경변수와 Docker 포트 매핑 일치시키기

## 체크리스트 / 다음 단계
- [ ] `docker-compose up`로 통합 동작 확인  
- [ ] RDS 마이그레이션(또는 TypeORM migration) 전략 수립  
- [ ] CI → EC2 자동 배포 파이프라인 테스트

--------------------------------------------------------------------
WIKI: 3. Architecture
--------------------------------------------------------------------
# Architecture — 시스템 아키텍처 (NestJS 중심)

## 개요 (한 문장)
사용자 (React) → HTTP → NestJS (EC2, Docker) → MySQL (RDS). API는 `/api` global prefix를 사용.

## 구성 요소 (텍스트 다이어그램)
```
User (Browser)
  └─ React Frontend (http://...:3001)
       └─ Axios → http://<EC2>:8081/api
            └─ NestJS (EC2 Docker container)
                 ├─ UsersModule
                 ├─ PostsModule
                 ├─ CommentsModule
                 └─ MessagesModule
                      └─ TypeORM → MySQL (RDS)
```

## 레이어별 설명
- Presentation: React (컴포넌트, Routes, api.js 중앙 클라이언트)  
- API Layer: Axios (인터셉터로 토큰 자동부착)  
- Backend: NestJS 모듈(Controller → Service → Repository/Entity)  
- Persistence: TypeORM → MySQL (운영), SQLite 테스트 지원

## 데이터 흐름 (예: 게시글 생성)
1. 사용자 → WritePage → postAPI.create()  
2. POST /api/posts → `PostsController.createPost()`  
3. `PostsService.createPost()` (검증 → repository.save())  
4. TypeORM INSERT → MySQL  
5. 응답 `{ success: true, data: post }` → 프론트 렌더

## 인증 / 보안
- 현재: 프론트가 `localStorage`에 토큰 저장 후 Authorization 헤더로 전송.  
- 권장: 운영에서는 HttpOnly cookie 또는 JWT + refresh 토큰 도입.  
- TLS: 현재 HTTP 운영 요구(비용 절감) — 내부망/보안그룹으로 접근 제한 권장.

## 환경 변수 핵심
- `DATABASE_HOST`, `DATABASE_PORT`, `DATABASE_USER`, `DATABASE_PASSWORD`, `DATABASE_NAME`  
- `PORT` (8081), `NODE_ENV`, `DATABASE_SYNCHRONIZE=false`(운영)

## 성능/운영 팁
- 반복 쿼리/조회 많은 컬럼 인덱스 추가  
- N+1 문제: TypeORM 쿼리 최적화, `relations` 사용 주의  
- 캐시: `@nestjs/cache-manager` 사용(이미 등록됨)  
- 모니터링: docker logs → CloudWatch 연동 권장

--------------------------------------------------------------------
WIKI: 4. Modules (Backend = backend-nestjs, Frontend = frontend)
--------------------------------------------------------------------
# Modules — 모듈별 상세 (NestJS 기준)

## 공통
- 진입점: main.ts (global prefix `/api`, ValidationPipe, CORS)  
- 모듈 등록: app.module.ts

---

## Users Module
- 파일:
  - users.controller.ts  
  - users.service.ts  
  - `backend-nestjs/src/users/dto/*.ts`  
  - `backend-nestjs/src/users/entities/*.entity.ts`
- 핵심 엔드포인트:
  - `POST /api/users/signup`
  - `POST /api/users/login`
  - `GET /api/users/:id`
  - `PUT /api/users/:id`
  - `DELETE /api/users/:id`
- 유의: 비밀번호는 해시 저장(서비스 레이어에서 처리), 이메일 유니크 검사

---

## Posts Module
- 파일:
  - posts.controller.ts  
  - posts.service.ts  
- 엔드포인트:
  - `GET /api/posts`
  - `GET /api/posts/:id`
  - `POST /api/posts`
  - `PUT /api/posts/:id`
  - `DELETE /api/posts/:id`
  - `PUT /api/posts/:id/like` (좋아요 토글)
  - `GET /api/posts/:postId/comments` (하위 댓글 조회)
  - `POST /api/posts/:postId/comments` (댓글 작성)
- 데이터: PostDTO, pagination 지원(`page`, `size` 쿼리)

---

## Comments Module
- 파일:
  - comments.controller.ts  
  - comments.service.ts
- 엔드포인트:
  - `POST /api/comments` (body `{postId,userId,content}`)  
  - `GET /api/comments/post/:postId`  
  - `PUT /api/comments/:id?userId=X`  
  - `DELETE /api/comments/:id?userId=X`

---

## Messages Module
- 파일:
  - messages.controller.ts  
  - messages.service.ts
- 엔드포인트:
  - `POST /api/messages?senderId=&recipientId=` (body `{content}`)  
  - `GET /api/messages/received/:userId`  
  - `GET /api/messages/sent/:userId`  
  - `DELETE /api/messages/:id?userId=`

---

## Frontend (참고)
- api.js — 모든 API 호출을 중앙화. production일 때 `http://54.180.226.197/api` 분기 확인.
- 주요 페이지: Board, PostDetail, WritePage, Profile, Messages

---

## Database(요약)
- 운영: MySQL (RDS) — 엔티티: `User`, `Post`, `Comment`, `Message`  
- 운영에서는 `synchronize=false`; 마이그레이션(권장) 사용 (TypeORM migration 또는 수동 SQL)

---

## DevOps Module
- Dockerfile — 컨테이너화  
- docker-compose.yml — 로컬 통합 (프론트/백/DB)  
- `.github/workflows/*` — CI 빌드 테스트 파이프라인 (검토 필요: EC2 배포 자동화 반영)

--------------------------------------------------------------------
WIKI: 5. Deploy — EC2 + RDS (HTTP, 가벼운 운영)
--------------------------------------------------------------------
# Deploy (EC2 + RDS) — HTTP 가벼운 배포 가이드

> 목표: 비용·운영 단순화를 위해 HTTP(비-SSL), EC2에서 Docker로 NestJS 실행, 데이터는 RDS(MySQL).

## 준비
- EC2 인스턴스(예: t3.micro) 생성, SSH 키 확보  
- RDS(MySQL) 인스턴스 생성: 엔드포인트, 사용자, DB 생성  
- 보안그룹: EC2 → RDS(3306) 허용, 외부에서 EC2(8081) 접속 허용(필요 범위만)

## 1단계 — EC2에 코드 배포
```bash
# EC2 (예: ubuntu 사용자)에서
ssh -i path/to/key.pem ubuntu@<EC2_IP>

# 예: 홈 디렉토리로 레포 복제
git clone https://github.com/<org>/<repo>.git /home/ubuntu/eoullim
cd /home/ubuntu/eoullim/backend-nestjs
```

## 2단계 — 환경파일 준비
- EC2에 .env.production 업로드(또는 SSM/Secrets Manager 사용 권장)
필수 항목:
```
DATABASE_HOST=<RDS_HOST>
DATABASE_PORT=3306
DATABASE_USER=<USER>
DATABASE_PASSWORD=<PASSWORD>
DATABASE_NAME=<DB>
PORT=8081
NODE_ENV=production
DATABASE_SYNCHRONIZE=false
```

## 3단계 — Docker 빌드 및 실행
```bash
# 빌드
docker build -t eoullim-backend:prod .

# 실행 (환경 파일 사용)
docker run -d --name eoullim-backend \
  --env-file .env.production \
  -p 8081:8081 \
  --restart unless-stopped \
  eoullim-backend:prod

# 로그 확인
docker logs -f eoullim-backend
```

## 4단계 — systemd 서비스로 자동화 (권장)
파일: `/etc/systemd/system/eoullim-backend.service`
```
[Unit]
Description=Eoullim Backend (Docker)
After=docker.service
Requires=docker.service

[Service]
Restart=always
ExecStart=/usr/bin/docker run --rm --name eoullim-backend --env-file /home/ubuntu/eoullim/backend-nestjs/.env.production -p 8081:8081 eoullim-backend:prod
ExecStop=/usr/bin/docker stop eoullim-backend

[Install]
WantedBy=multi-user.target
```
명령:
```bash
sudo systemctl daemon-reload
sudo systemctl enable eoullim-backend
sudo systemctl start eoullim-backend
sudo journalctl -u eoullim-backend -f
```

## 5단계 — 헬스 체크 및 공개 접근
- 로컬 EC2에서:
```bash
curl http://localhost:8081/api/posts
```
- 외부에서:
```bash
curl http://<EC2_PUBLIC_IP>:8081/api/posts
```

## 운영 권장사항 (간단)
- RDS 비밀번호: EC2에 평문 저장 금지 → AWS Secrets Manager 또는 SSM Parameter Store 사용  
- 보안그룹: 8081 포트는 꼭 필요한 IP 범위만 허용  
- 로그: `docker logs` + CloudWatch Agent 연동 권장  
- 롤백: 이미지 태그(versioned) 사용 → 이전 태그로 재배포

## 마이그레이션
- 운영에서는 `DATABASE_SYNCHRONIZE=false`. TypeORM migration 또는 SQL 스크립트로 스키마 관리.

--------------------------------------------------------------------