# 어울림 (Eoullim) - 프로젝트 위키

## 📖 1. Overview - 프로젝트 개요 및 시작하기

**최종 업데이트**: 2025-12-27  
**버전**: MVP v1.0  
**상태**: 배포 완료

---

## 🎯 프로젝트 개요

### 1-1. 어울림이란?
**어울림**은 한국 커뮤니티 플랫폼으로, 사용자들이 자유롭게 의견을 나누고 서로 도움을 주고받을 수 있는 공간입니다.  
프론트엔드는 기존 React 앱을 그대로 사용하고, 백엔드는 Spring → NestJS(TypeScript)로 리팩토링되어 운영되고 있습니다.

목표: 함께 나누어요 (함께 잘 어울려요)  
핵심: 사용자 친화적 커뮤니티 플랫폼  
기술: Full-Stack (React + NestJS(TypeScript) + MySQL)  
배포: EC2 (Docker) + RDS(MySQL), HTTP(포트 8081) 기반의 가벼운 운영

### 1-2. 주요 기능
```
✅ 사용자 인증 (회원가입/로그인)
✅ 게시글 관리 (CRUD)
✅ 댓글 시스템 (CRUD)
✅ 쪽지 기능 (1:1 메시징)
✅ 사용자 프로필
✅ 반응형 UI (모바일 최적화)
```

### 1-3. 프로젝트 상태
```
현재: MVP (최소 기능 제품) 완성 ✅

Frontend:
├─ React 18+ ✅
├─ UI/UX 개선 ✅
├─ CRUD 기능 완성 ✅
└─ 반응형 디자인 ✅

Backend:
├─ NestJS (TypeScript) ✅
├─ TypeORM (엔티티 매핑) ✅
├─ REST API (모듈별: Users, Posts, Comments, Messages) ✅
└─ 운영 연결: RDS(MySQL) ✅

Database:
├─ MySQL (RDS) 운영용 ✅
├─ SQLite (테스트/개발 선택) 지원 ✅
└─ 초기 데이터 로더 / 마이그레이션 고려 중

다음: 운영 모니터링·자동화 보강 (로그/알람 / CI→EC2 배포 자동화)
```

---

## 🚀 빠른 시작 가이드

### 2-1. 개발 환경 설정

필수 요구사항
```bash
# Node.js & npm
node --version  # v18.x 권장
npm --version   # v9.x 권장

# Docker (로컬 통합 권장)
docker --version
docker-compose --version

# Database (개발/운영 확인)
mysql --version  # 운영: MySQL 8.0 권장
```

설치 및 실행

1️⃣ 저장소 클론
```bash
git clone https://github.com/your-org/eoullim.git
cd eoullim
```

2️⃣ Backend (NestJS) 실행 — 개발
```bash
cd backend-nestjs
npm ci
# 개발 모드 (핫 리로드)
npm run start:dev
# 브라우저에서 확인: http://localhost:8081/api
```

2-1️⃣ Backend — 프로덕션 빌드/실행 (로컬 또는 EC2용)
```bash
cd backend-nestjs
npm ci
npm run build
# 환경변수 사용 (예: .env.production)
NODE_ENV=production PORT=8081 npm run start:prod
# 또는 Docker 사용 (권장)
docker build -t eoullim-backend:prod .
docker run -d --name eoullim-backend --env-file .env.production -p 8081:8081 eoullim-backend:prod
```

3️⃣ Frontend (개발)
```bash
cd frontend
npm ci
npm start
# 개발 서버: http://localhost:3001
```

4️⃣ 전체 통합 (Docker Compose - 레포 루트)
```bash
# 레포 루트의 docker-compose.yml을 사용(프론트/백/DB 통합)
docker-compose up --build
```

확인
```
Frontend: http://localhost:3001
Backend:  http://localhost:8081/api
Database: 로컬/컨테이너 MySQL 또는 RDS (설정에 따름)
```

---

## 2-2. 프로젝트 구조

```
eoullim/
├── frontend/                    # React 프론트엔드
│   ├── public/
│   ├── src/
│   │   ├── components/          # 재사용 가능한 컴포넌트
│   │   ├── pages/
│   │   └── services/            # API 클라이언트
│   │       └── api.js
│   ├── package.json
│   └── .env
│
├── backend-nestjs/              # NestJS 백엔드 (리팩토링된 핵심)
│   ├── src/
│   │   ├── app.module.ts
│   │   ├── main.ts              # 진입점 (global prefix: /api, CORS 설정)
│   │   ├── users/
│   │   ├── posts/
│   │   ├── comments/
│   │   └── messages/
│   ├── .env.production
│   ├── Dockerfile
│   └── package.json
│
├── docker-compose.yml           # 로컬 통합 서비스(옵션)
├── .github/workflows/           # CI/CD (검토 필요 — EC2 배포 자동화 권장)
└── README.md
```

---

## 📚 주요 문서 링크
```
📖 Architecture (시스템 아키텍처)
   → 시스템 전체 구조, 데이터 흐름, 디자인 패턴

📖 Modules (주요 모듈)
   → Frontend, Backend(NestJS), Database 각 모듈별 상세 설명

📖 API Reference (API 문서)
   → REST API 엔드포인트, 요청/응답 형식 (프론트와 일치하도록 구현)

📖 Deployment (배포)
   → EC2 + RDS(HTTP) 배포 가이드, Docker run / systemd 예시

📖 Contributing (기여 가이드)
   → Git 워크플로우, 코드 스타일, PR 프로세스
```

---

## 🔑 핵심 개념

### 3-1. 기술 스택

레이어 | 기술 | 비고
-- | -- | --
Frontend | React | 18+
 | React Router | 6+
 | Axios | 1.x
Backend | NestJS | 11.x (TypeScript)
 | TypeORM | 0.3.x
 | class-validator / class-transformer | DTO 검증
Database | MySQL (RDS) | 운영
 | SQLite | 테스트(선택)
Deployment | EC2 (Docker) | HTTP, 가벼운 운영
 | RDS (MySQL) | Managed DB
DevOps | GitHub Actions | CI/CD
 | Docker / Docker Compose | 로컬 통합

### 3-2. 주요 설계 원칙
```
1️⃣ RESTful API 설계
   - HTTP Method와 상태코드를 적절히 사용
   - 경로: /api/users, /api/posts 등

2️⃣ NestJS Best Practice
   - 모듈 단위 분리 (Users, Posts, Comments, Messages)
   - DTO + ValidationPipe 사용
   - 서비스 계층(비즈니스 로직) 분리

3️⃣ React Best Practice
   - 함수형 컴포넌트 + Hooks
   - API 호출은 `frontend/src/services/api.js` 중앙화
   - 최소 권한(토큰) 저장 방식 검토

4️⃣ DB 설계
   - 엔티티(Users, Posts, Comments, Messages) 매핑
   - 운영에서는 `synchronize=false`, 마이그레이션 사용 권장
```

---

## 🧪 테스트

### 4-1. Frontend 테스트
```bash
cd frontend
npm ci
npm start
# 주요 체크
# ✅ 로그인/회원가입
# ✅ 게시글 CRUD
# ✅ 댓글 CRUD
# ✅ 쪽지 송수신
# ✅ 반응형 레이아웃
```

### 4-2. Backend 테스트 (NestJS)
```bash
cd backend-nestjs
npm ci

# 유닛/통합 테스트 (jest)
npm test

# 개발 모드에서 수동 API 호출
npm run start:dev
# 또는 프로덕션 빌드
npm run build
NODE_ENV=production PORT=8081 npm run start:prod
```

브라우저 콘솔/Fetch 예시
```javascript
// 로그인 테스트
fetch('http://localhost:8081/api/users/login', {
  method: 'POST',
  headers: {'Content-Type': 'application/json'},
  body: JSON.stringify({email: 'user1@example.com', password: 'user123'})
}).then(r => r.json()).then(console.log).catch(console.error);

// 게시글 조회
fetch('http://localhost:8081/api/posts').then(r => r.json()).then(console.log);
```

---

## 🐛 자주 묻는 질문 (FAQ)

### Q1: 로컬에서 Backend가 시작되지 않아요
A:
```bash
# 1. Node / npm 설치 확인
node -v
npm -v

# 2. 의존성 설치
cd backend-nestjs
npm ci

# 3. .env 또는 .env.production 설정 확인
# DATABASE_HOST, DATABASE_USER, DATABASE_PASSWORD, DATABASE_NAME 확인

# 4. 개발 모드 실행
npm run start:dev
```

### Q2: Frontend에서 API 호출이 안 돼요
A:
```javascript
// frontend/src/services/api.js 확인
// API_BASE_URL이 올바른지 (.env 또는 process.env) 확인
// 로컬: http://localhost:8081/api
// 프로덕션: http://54.180.226.197/api (또는 EC2 퍼블릭IP:8081/api)
```

### Q3: 게시글 작성 후 목록에 안 보여요
A: 순서대로 점검
1. 백엔드 API 응답 성공 여부(Postman 또는 curl)
2. DB(MySQL/RDS)에 데이터가 생성되었는지 확인
3. 프론트 api.js의 엔드포인트 일치 확인
4. 브라우저 개발자도구 Network / Console에서 에러 확인

### Q4: CORS / 토큰 문제
A:
- CORS: main.ts의 `enableCors` origin 리스트에 프론트 도메인(API 호출 출처)을 추가하세요.  
- 인증: 현재 프론트는 `localStorage` 토큰 사용. 운영 환경에서는 HttpOnly cookie 또는 JWT+refresh 전략을 권장합니다.

---

## 📞 커뮤니케이션

### 문제 발생 시
```
1. GitHub Issues에 보고
   - 제목: [BUG] 또는 [FEATURE]
   - 상세: 재현 단계, 기대 동작, 실제 동작

2. 팀 채널
   - Slack / Discord #eoullim-dev, #eoullim-bugs

3. Pull Request
   - 변경사항은 PR로 제출, 리뷰 후 병합
```

### 역할 분담(권장)
```
Frontend Developer:
- React 컴포넌트, API 연동, UI/UX 개선

Backend Developer:
- NestJS 서비스/모듈 개발, DB 마이그레이션, 예외처리

DevOps:
- EC2 + Docker 배포, RDS 구성, CI/CD 자동화
```

---

## 📅 프로젝트 일정 (요약)
```
Week 1-2: Backend 리팩토링 → NestJS 전환 ✅
Week 3: Frontend 연동 및 통합 테스트 ✅
Week 4: EC2 + RDS 배포 (HTTP) ✅ (가동 중)
다음: 모니터링/자동화 및 마이그레이션 안정화
```

---

## 📝 체크리스트 (MVP 검증)
```
[ ] Frontend
  [ ] 모든 페이지 API 연동 확인
  [ ] 반응형 UI 검사
[ ] Backend
  [ ] 모든 엔드포인트 동작 (Users/Posts/Comments/Messages)
  [ ] 테스트 통과 (unit/e2e)
  [ ] DB 마이그레이션 전략 확보
[ ] Database
  [ ] RDS 접속 및 백업 설정
[ ] 배포
  [ ] Docker 이미지/EC2 실행 확인
  [ ] CI 자동화(배포 스크립트) 점검
```

---

## 🎓 학습 자료
```
React: https://react.dev/learn
NestJS: https://docs.nestjs.com/
TypeORM: https://typeorm.io/
MySQL: https://dev.mysql.com/doc/
AWS EC2/RDS: https://aws.amazon.com/getting-started/
```

---

## 📞 지원
질문이나 문제가 있으면:
1. 프로젝트 문서(Architecture / Modules / API) 먼저 확인  
2. GitHub Issues에 상세 재현 정보 등록  
3. 팀 채널에서 빠른 문의 또는 PR로 변경 제출

---