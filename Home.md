<html>
<body>
<!--StartFragment--><html><head></head><body><h1>어울림 (Eoullim) - 프로젝트 위키</h1>
<h2>📖 1. Overview - 프로젝트 개요 및 시작하기</h2>
<p><strong>최종 업데이트</strong>: 2025-12-04<br>
<strong>버전</strong>: MVP v1.0<br>
<strong>상태</strong>: 배포 전 (STEP 16-20 준비 중)</p>
<hr>
<h2>🎯 프로젝트 개요</h2>
<h3>1-1. 어울림이란?</h3>
<p><strong>어울림</strong>은 한국 커뮤니티 플랫폼으로, 사용자들이 자유롭게 의견을 나누고 서로 도움을 주고받을 수 있는 공간입니다.</p>
<pre><code>목표: 함께 나누어요 (함께 잘 어울려요)
핵심: 사용자 친화적 커뮤니티 플랫폼
기술: Full-Stack (React + Spring Boot + MySQL)
배포: AWS 서버리스 아키텍처
</code></pre>
<h3>1-2. 주요 기능</h3>
<pre><code>✅ 사용자 인증 (회원가입/로그인)
✅ 게시글 관리 (CRUD)
✅ 댓글 시스템 (CRUD)
✅ 쪽지 기능 (1:1 메시징)
✅ 사용자 프로필
✅ 반응형 UI (모바일 최적화)
</code></pre>
<h3>1-3. 프로젝트 상태</h3>
<pre><code>현재: MVP (최소 기능 제품) 완성 ✅

Frontend:
├─ React 18+ ✅
├─ UI/UX 개선 ✅
├─ CRUD 기능 완성 ✅
└─ 반응형 디자인 ✅

Backend:
├─ Spring Boot 3.5.6 ✅
├─ JPA/MySQL ✅
├─ REST API ✅
└─ 트랜잭션 관리 ✅

Database:
├─ MySQL 8.0 ✅
├─ 테이블 설계 ✅
└─ 초기 데이터 ✅

다음: AWS 서버리스 배포 (STEP 16-20)
</code></pre>
<hr>
<h2>🚀 빠른 시작 가이드</h2>
<h3>2-1. 개발 환경 설정</h3>
<h4>필수 요구사항</h4>
<pre><code class="language-bash"># Node.js &amp; npm
node --version  # v18.0.0 이상
npm --version   # v9.0.0 이상

# Java &amp; Maven
java -version   # Java 17 이상
mvn --version   # Maven 3.8.0 이상

# Database
mysql --version # MySQL 8.0 이상
</code></pre>
<h4>설치 및 실행</h4>
<p><strong>1️⃣ 저장소 클론</strong></p>
<pre><code class="language-bash">git clone https://github.com/your-org/eoullim.git
cd eoullim
</code></pre>
<p><strong>2️⃣ Backend 실행</strong></p>
<pre><code class="language-bash">cd backend

# 1. 데이터베이스 설정
# application.properties 수정:
spring.datasource.url=jdbc:mysql://localhost:3306/eoullim
spring.datasource.username=root
spring.datasource.password=your_password

# 2. Maven 빌드
mvn clean install

# 3. Spring Boot 실행
mvn spring-boot:run
# 또는
java -jar target/eoullim-backend-0.0.1-SNAPSHOT.jar

# 결과: http://localhost:8081 에서 실행됨
</code></pre>
<p><strong>3️⃣ Frontend 실행</strong></p>
<pre><code class="language-bash">cd frontend

# 1. 의존성 설치
npm install

# 2. 개발 서버 실행
npm start

# 결과: http://localhost:3001 에서 실행됨
</code></pre>
<p><strong>4️⃣ 확인</strong></p>
<pre><code>Frontend: http://localhost:3001
Backend:  http://localhost:8081/api
Database: localhost:3306 (MySQL)

✅ 모두 정상이면 로컬 개발 준비 완료!
</code></pre>
<h3>2-2. 프로젝트 구조</h3>
<pre><code>eoullim/
├── frontend/                    # React 프론트엔드
│   ├── public/
│   ├── src/
│   │   ├── components/          # 재사용 가능한 컴포넌트
│   │   │   ├── Auth/           # 인증 관련
│   │   │   └── Common/         # 공통 컴포넌트
│   │   ├── pages/              # 페이지 컴포넌트
│   │   │   ├── Main/           # 메인/공지사항
│   │   │   ├── Board/          # 게시판
│   │   │   ├── Post/           # 게시글 상세
│   │   │   ├── Message/        # 쪽지
│   │   │   └── Profile/        # 프로필
│   │   ├── services/           # API 서비스
│   │   │   └── api.js          # REST API 호출
│   │   ├── App.js              # 라우팅 설정
│   │   └── App.css             # 전역 스타일
│   ├── package.json
│   └── .env                    # 환경 변수
│
├── backend/                     # Spring Boot 백엔드
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/eoullim/
│   │   │   │   ├── domain/     # Entity 클래스
│   │   │   │   ├── repository/ # JPA Repository
│   │   │   │   ├── service/    # 비즈니스 로직
│   │   │   │   ├── controller/ # REST Controller
│   │   │   │   └── EoullimApplication.java
│   │   │   └── resources/
│   │   │       ├── application.properties
│   │   │       └── data.sql    # 초기 데이터
│   │   └── test/              # 테스트
│   ├── pom.xml                # Maven 설정
│   └── target/                # 빌드 결과
│
├── docs/                        # 문서
│   ├── architecture.md         # 아키텍처
│   ├── api.md                  # API 명세
│   ├── deployment.md           # 배포 가이드
│   └── troubleshooting.md      # 문제 해결
│
└── README.md                   # 프로젝트 소개
</code></pre>
<hr>
<h2>📚 주요 문서 링크</h2>
<pre><code>📖 Architecture (시스템 아키텍처)
   → 시스템 전체 구조, 데이터 흐름, 디자인 패턴

📖 Modules (주요 모듈)
   → Frontend, Backend, Database 각 모듈별 상세 설명

📖 API Reference (API 문서)
   → REST API 엔드포인트, 요청/응답 형식

📖 Database (데이터베이스)
   → MySQL 스키마, 테이블 설계, 관계도

📖 Deployment (배포)
   → AWS 서버리스 배포 가이드 (STEP 16-20)

📖 Contributing (기여 가이드)
   → Git 워크플로우, 코드 스타일, PR 프로세스
</code></pre>
<hr>
<h2>🔑 핵심 개념</h2>
<h3>3-1. 기술 스택</h3>

레이어 | 기술 | 버전
-- | -- | --
Frontend | React | 18.0+
  | React Router | 6.0+
  | Axios | 1.0+
Backend | Spring Boot | 3.5.6
  | Spring Data JPA | -
  | Maven | 3.8.0+
Database | MySQL | 8.0
Deployment | AWS (Serverless) | -
  | CloudFront | CDN
  | ECS Fargate | Container
  | RDS | Managed DB
DevOps | GitHub Actions | CI/CD
  | Docker | Container


<h3>3-2. 주요 설계 원칙</h3>
<pre><code>1️⃣ RESTful API 설계
   ✅ HTTP Method 올바른 사용 (GET, POST, PUT, DELETE)
   ✅ 상태 코드 정확한 반환 (200, 201, 400, 404, 500)
   ✅ URI 설계 (명사 기반, /api/users, /api/posts 등)

2️⃣ Spring Boot Best Practice
   ✅ Dependency Injection (DI)
   ✅ 계층 구조 (Controller → Service → Repository)
   ✅ 트랜잭션 관리 (@Transactional)
   ✅ 글로벌 예외 처리 (@RestControllerAdvice)

3️⃣ React Best Practice
   ✅ 함수형 컴포넌트 (클래스 컴포넌트 제외)
   ✅ Hooks 활용 (useState, useEffect, useContext)
   ✅ 컴포넌트 재사용성
   ✅ 상태 관리 (localStorage, Context API)

4️⃣ 데이터베이스 설계
   ✅ JPA Entity 매핑
   ✅ 외래키 관계 설정
   ✅ 인덱싱 최적화
   ✅ 트랜잭션 일관성 (ACID)
</code></pre>
<hr>
<h2>🧪 테스트</h2>
<h3>4-1. Frontend 테스트</h3>
<pre><code class="language-bash">cd frontend

# 로컬 개발 서버에서 수동 테스트
npm start

# 주요 테스트 항목:
✅ 로그인/회원가입 기능
✅ 게시글 CRUD 동작
✅ 댓글 CRUD 동작
✅ 쪽지 기능
✅ 반응형 디자인 (모바일 375px, 태블릿 768px, 데스크톱)
✅ 새로고침 후 데이터 유지
</code></pre>
<h3>4-2. Backend 테스트</h3>
<pre><code class="language-bash">cd backend

# Postman 또는 curl로 API 테스트
# 예시: 모든 게시글 조회
curl http://localhost:8081/api/posts

# 또는 Spring Boot 내장 테스트 실행
mvn test
</code></pre>
<h3>4-3. Postman Collection</h3>
<pre><code>저장 위치: docs/postman-collection.json

포함 내용:
- User API (로그인, 회원가입, 프로필)
- Post API (CRUD)
- Comment API (CRUD)
- Message API (CRUD)

사용법:
1. Postman 열기
2. Import → 파일 선택
3. 각 요청 실행해서 API 테스트
</code></pre>
<hr>
<h2>🐛 자주 묻는 질문 (FAQ)</h2>
<h3>Q1: 로컬에서 Backend 시작이 안 돼요</h3>
<p><strong>A:</strong></p>
<pre><code class="language-bash"># 1. MySQL이 실행 중인지 확인
mysql -u root -p
# 또는 MySQL Workbench에서 확인

# 2. 데이터베이스 생성 확인
SHOW DATABASES;
# eoullim 데이터베이스가 있는지 확인

# 3. application.properties 설정 확인
spring.datasource.url=jdbc:mysql://localhost:3306/eoullim
spring.datasource.username=root
spring.datasource.password=your_password

# 4. Maven 재빌드
mvn clean install

# 5. 포트 충돌 확인
# 8081 포트가 이미 사용 중이면 변경:
server.port=8081  # application.properties에 추가
</code></pre>
<h3>Q2: Frontend에서 Backend API 호출이 안 돼요</h3>
<p><strong>A:</strong></p>
<pre><code class="language-javascript">// frontend/src/services/api.js 확인
const API_BASE_URL = process.env.REACT_APP_API_URL || 'http://localhost:8081/api';

// .env 파일 설정
REACT_APP_API_URL=http://localhost:8081/api

// CORS 설정 (Backend - application.properties)
server.servlet.context-path=/api
</code></pre>
<h3>Q3: 게시글 작성 후 목록에 안 보여요</h3>
<p><strong>A:</strong></p>
<pre><code>1. Backend API가 정상 작동하는지 Postman으로 테스트
2. MySQL에 데이터가 실제로 저장되는지 확인
3. Frontend의 api.js에서 엔드포인트 URL 정확한지 확인
4. 브라우저 개발자 도구 (F12) → Network에서 API 요청 확인
5. Console 탭에서 에러 메시지 확인
</code></pre>
<h3>Q4: 반응형 디자인이 안 맞아요</h3>
<p><strong>A:</strong></p>
<pre><code class="language-bash"># 모바일 시뮬레이션
1. 브라우저 개발자 도구 (F12) 열기
2. Ctrl+Shift+M (또는 Cmd+Shift+M) → 반응형 뷰
3. 375px (모바일), 768px (태블릿), 1024px (데스크톱) 테스트

# CSS 미디어 쿼리 확인
@media (max-width: 430px) { ... }
@media (min-width: 768px) { ... }
</code></pre>
<hr>
<h2>📞 커뮤니케이션</h2>
<h3>5-1. 문제 발생 시</h3>
<pre><code>1. GitHub Issues에 보고
   - 제목: [BUG] 또는 [FEATURE] 접두사 사용
   - 상세: 재현 단계, 예상 동작, 실제 동작

2. Slack/Discord에서 실시간 논의
   - #eoullim-dev: 개발 관련 논의
   - #eoullim-bugs: 버그 보고

3. Pull Request 리뷰
   - 코드 변경 제출 시 PR 생성
   - 협업자 리뷰 후 병합
</code></pre>
<h3>5-2. 역할 분담</h3>
<pre><code>Frontend Developer:
- React 컴포넌트 개발
- UI/UX 개선
- 반응형 디자인

Backend Developer:
- Spring Boot API 개발
- 데이터베이스 설계
- 트랜잭션 관리

DevOps Engineer:
- AWS 배포 (STEP 16-20)
- CI/CD 파이프라인
- 모니터링 및 로깅
</code></pre>
<hr>
<h2>📅 프로젝트 일정</h2>
<pre><code>Week 1-2: Backend 개발 (STEP 1-12) ✅ 완료
Week 3: Frontend 연결 + 통합 (STEP 13-15) ✅ 완료
Week 4: AWS 배포 (STEP 16-20) 🔄 진행 중

다음: MSA 리팩토링 (3-4주)
</code></pre>
<hr>
<h2>📝 체크리스트</h2>
<h3>MVP 완성 확인</h3>
<pre><code>[ ] Frontend
  [ ] 모든 페이지 UI/UX 개선
  [ ] 모든 CRUD 기능 동작
  [ ] 반응형 디자인 확인
  [ ] 새로고침 후 데이터 유지

[ ] Backend
  [ ] 모든 API 엔드포인트 구현
  [ ] Postman에서 모든 API 테스트
  [ ] 에러 처리 및 예외 관리
  [ ] 데이터 검증

[ ] Database
  [ ] MySQL 테이블 생성
  [ ] 초기 데이터 로드
  [ ] 인덱싱 최적화
  [ ] 백업 설정

[ ] 배포 준비
  [ ] Docker 이미지 생성
  [ ] GitHub Actions CI/CD 설정
  [ ] AWS 계정 생성
  [ ] 배포 전 최종 테스트
</code></pre>
<hr>
<h2>🎓 학습 자료</h2>
<h3>주요 기술 문서</h3>
<pre><code>React:
https://react.dev/learn

Spring Boot:
https://spring.io/guides/gs/building-web/

MySQL:
https://dev.mysql.com/doc/

AWS:
https://aws.amazon.com/ko/getting-started/
</code></pre>
<hr>
<h2>📞 지원</h2>
<pre><code>질문이나 문제가 있으면:

1. 이 위키의 다른 문서 확인
2. GitHub Issues에서 기존 이슈 검색
3. 팀 Slack 채널에서 질문
4. 코드 리뷰 요청 (PR)
</code></pre>
<hr>
<p><strong>다음 문서</strong>: <a href="https://claude.ai/chat/architecture.md">Architecture - 시스템 아키텍처 설명</a></p></body></html><!--EndFragment-->
</body>
</html># 어울림 (Eoullim) - 프로젝트 위키

## 📖 1. Overview - 프로젝트 개요 및 시작하기

**최종 업데이트**: 2025-12-04  
**버전**: MVP v1.0  
**상태**: 배포 전 (STEP 16-20 준비 중)

---

## 🎯 프로젝트 개요

### 1-1. 어울림이란?

**어울림**은 한국 커뮤니티 플랫폼으로, 사용자들이 자유롭게 의견을 나누고 서로 도움을 주고받을 수 있는 공간입니다.

```
목표: 함께 나누어요 (함께 잘 어울려요)
핵심: 사용자 친화적 커뮤니티 플랫폼
기술: Full-Stack (React + Spring Boot + MySQL)
배포: AWS 서버리스 아키텍처
```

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
├─ Spring Boot 3.5.6 ✅
├─ JPA/MySQL ✅
├─ REST API ✅
└─ 트랜잭션 관리 ✅

Database:
├─ MySQL 8.0 ✅
├─ 테이블 설계 ✅
└─ 초기 데이터 ✅

다음: AWS 서버리스 배포 (STEP 16-20)
```

---

## 🚀 빠른 시작 가이드

### 2-1. 개발 환경 설정

#### 필수 요구사항

```bash
# Node.js & npm
node --version  # v18.0.0 이상
npm --version   # v9.0.0 이상

# Java & Maven
java -version   # Java 17 이상
mvn --version   # Maven 3.8.0 이상

# Database
mysql --version # MySQL 8.0 이상
```

#### 설치 및 실행

**1️⃣ 저장소 클론**

```bash
git clone https://github.com/your-org/eoullim.git
cd eoullim
```

**2️⃣ Backend 실행**

```bash
cd backend

# 1. 데이터베이스 설정
# application.properties 수정:
spring.datasource.url=jdbc:mysql://localhost:3306/eoullim
spring.datasource.username=root
spring.datasource.password=your_password

# 2. Maven 빌드
mvn clean install

# 3. Spring Boot 실행
mvn spring-boot:run
# 또는
java -jar target/eoullim-backend-0.0.1-SNAPSHOT.jar

# 결과: http://localhost:8081 에서 실행됨
```

**3️⃣ Frontend 실행**

```bash
cd frontend

# 1. 의존성 설치
npm install

# 2. 개발 서버 실행
npm start

# 결과: http://localhost:3001 에서 실행됨
```

**4️⃣ 확인**

```
Frontend: http://localhost:3001
Backend:  http://localhost:8081/api
Database: localhost:3306 (MySQL)

✅ 모두 정상이면 로컬 개발 준비 완료!
```

### 2-2. 프로젝트 구조

```
eoullim/
├── frontend/                    # React 프론트엔드
│   ├── public/
│   ├── src/
│   │   ├── components/          # 재사용 가능한 컴포넌트
│   │   │   ├── Auth/           # 인증 관련
│   │   │   └── Common/         # 공통 컴포넌트
│   │   ├── pages/              # 페이지 컴포넌트
│   │   │   ├── Main/           # 메인/공지사항
│   │   │   ├── Board/          # 게시판
│   │   │   ├── Post/           # 게시글 상세
│   │   │   ├── Message/        # 쪽지
│   │   │   └── Profile/        # 프로필
│   │   ├── services/           # API 서비스
│   │   │   └── api.js          # REST API 호출
│   │   ├── App.js              # 라우팅 설정
│   │   └── App.css             # 전역 스타일
│   ├── package.json
│   └── .env                    # 환경 변수
│
├── backend/                     # Spring Boot 백엔드
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/eoullim/
│   │   │   │   ├── domain/     # Entity 클래스
│   │   │   │   ├── repository/ # JPA Repository
│   │   │   │   ├── service/    # 비즈니스 로직
│   │   │   │   ├── controller/ # REST Controller
│   │   │   │   └── EoullimApplication.java
│   │   │   └── resources/
│   │   │       ├── application.properties
│   │   │       └── data.sql    # 초기 데이터
│   │   └── test/              # 테스트
│   ├── pom.xml                # Maven 설정
│   └── target/                # 빌드 결과
│
├── docs/                        # 문서
│   ├── architecture.md         # 아키텍처
│   ├── api.md                  # API 명세
│   ├── deployment.md           # 배포 가이드
│   └── troubleshooting.md      # 문제 해결
│
└── README.md                   # 프로젝트 소개
```

---

## 📚 주요 문서 링크

```
📖 Architecture (시스템 아키텍처)
   → 시스템 전체 구조, 데이터 흐름, 디자인 패턴

📖 Modules (주요 모듈)
   → Frontend, Backend, Database 각 모듈별 상세 설명

📖 API Reference (API 문서)
   → REST API 엔드포인트, 요청/응답 형식

📖 Database (데이터베이스)
   → MySQL 스키마, 테이블 설계, 관계도

📖 Deployment (배포)
   → AWS 서버리스 배포 가이드 (STEP 16-20)

📖 Contributing (기여 가이드)
   → Git 워크플로우, 코드 스타일, PR 프로세스
```

---

## 🔑 핵심 개념

### 3-1. 기술 스택

| 레이어 | 기술 | 버전 |
|--------|------|------|
| **Frontend** | React | 18.0+ |
| | React Router | 6.0+ |
| | Axios | 1.0+ |
| **Backend** | Spring Boot | 3.5.6 |
| | Spring Data JPA | - |
| | Maven | 3.8.0+ |
| **Database** | MySQL | 8.0 |
| **Deployment** | AWS (Serverless) | - |
| | CloudFront | CDN |
| | ECS Fargate | Container |
| | RDS | Managed DB |
| **DevOps** | GitHub Actions | CI/CD |
| | Docker | Container |

### 3-2. 주요 설계 원칙

```
1️⃣ RESTful API 설계
   ✅ HTTP Method 올바른 사용 (GET, POST, PUT, DELETE)
   ✅ 상태 코드 정확한 반환 (200, 201, 400, 404, 500)
   ✅ URI 설계 (명사 기반, /api/users, /api/posts 등)

2️⃣ Spring Boot Best Practice
   ✅ Dependency Injection (DI)
   ✅ 계층 구조 (Controller → Service → Repository)
   ✅ 트랜잭션 관리 (@Transactional)
   ✅ 글로벌 예외 처리 (@RestControllerAdvice)

3️⃣ React Best Practice
   ✅ 함수형 컴포넌트 (클래스 컴포넌트 제외)
   ✅ Hooks 활용 (useState, useEffect, useContext)
   ✅ 컴포넌트 재사용성
   ✅ 상태 관리 (localStorage, Context API)

4️⃣ 데이터베이스 설계
   ✅ JPA Entity 매핑
   ✅ 외래키 관계 설정
   ✅ 인덱싱 최적화
   ✅ 트랜잭션 일관성 (ACID)
```

---

## 🧪 테스트

### 4-1. Frontend 테스트

```bash
cd frontend

# 로컬 개발 서버에서 수동 테스트
npm start

# 주요 테스트 항목:
✅ 로그인/회원가입 기능
✅ 게시글 CRUD 동작
✅ 댓글 CRUD 동작
✅ 쪽지 기능
✅ 반응형 디자인 (모바일 375px, 태블릿 768px, 데스크톱)
✅ 새로고침 후 데이터 유지
```

### 4-2. Backend 테스트

```bash
cd backend

# Postman 또는 curl로 API 테스트
# 예시: 모든 게시글 조회
curl http://localhost:8081/api/posts

# 또는 Spring Boot 내장 테스트 실행
mvn test
```

### 4-3. Postman Collection

```
저장 위치: docs/postman-collection.json

포함 내용:
- User API (로그인, 회원가입, 프로필)
- Post API (CRUD)
- Comment API (CRUD)
- Message API (CRUD)

사용법:
1. Postman 열기
2. Import → 파일 선택
3. 각 요청 실행해서 API 테스트
```

---

## 🐛 자주 묻는 질문 (FAQ)

### Q1: 로컬에서 Backend 시작이 안 돼요

**A:**

```bash
# 1. MySQL이 실행 중인지 확인
mysql -u root -p
# 또는 MySQL Workbench에서 확인

# 2. 데이터베이스 생성 확인
SHOW DATABASES;
# eoullim 데이터베이스가 있는지 확인

# 3. application.properties 설정 확인
spring.datasource.url=jdbc:mysql://localhost:3306/eoullim
spring.datasource.username=root
spring.datasource.password=your_password

# 4. Maven 재빌드
mvn clean install

# 5. 포트 충돌 확인
# 8081 포트가 이미 사용 중이면 변경:
server.port=8081  # application.properties에 추가
```

### Q2: Frontend에서 Backend API 호출이 안 돼요

**A:**

```javascript
// frontend/src/services/api.js 확인
const API_BASE_URL = process.env.REACT_APP_API_URL || 'http://localhost:8081/api';

// .env 파일 설정
REACT_APP_API_URL=http://localhost:8081/api

// CORS 설정 (Backend - application.properties)
server.servlet.context-path=/api
```

### Q3: 게시글 작성 후 목록에 안 보여요

**A:**

```
1. Backend API가 정상 작동하는지 Postman으로 테스트
2. MySQL에 데이터가 실제로 저장되는지 확인
3. Frontend의 api.js에서 엔드포인트 URL 정확한지 확인
4. 브라우저 개발자 도구 (F12) → Network에서 API 요청 확인
5. Console 탭에서 에러 메시지 확인
```

### Q4: 반응형 디자인이 안 맞아요

**A:**

```bash
# 모바일 시뮬레이션
1. 브라우저 개발자 도구 (F12) 열기
2. Ctrl+Shift+M (또는 Cmd+Shift+M) → 반응형 뷰
3. 375px (모바일), 768px (태블릿), 1024px (데스크톱) 테스트

# CSS 미디어 쿼리 확인
@media (max-width: 430px) { ... }
@media (min-width: 768px) { ... }
```

---

## 📞 커뮤니케이션

### 5-1. 문제 발생 시

```
1. GitHub Issues에 보고
   - 제목: [BUG] 또는 [FEATURE] 접두사 사용
   - 상세: 재현 단계, 예상 동작, 실제 동작

2. Slack/Discord에서 실시간 논의
   - #eoullim-dev: 개발 관련 논의
   - #eoullim-bugs: 버그 보고

3. Pull Request 리뷰
   - 코드 변경 제출 시 PR 생성
   - 협업자 리뷰 후 병합
```

### 5-2. 역할 분담

```
Frontend Developer:
- React 컴포넌트 개발
- UI/UX 개선
- 반응형 디자인

Backend Developer:
- Spring Boot API 개발
- 데이터베이스 설계
- 트랜잭션 관리

DevOps Engineer:
- AWS 배포 (STEP 16-20)
- CI/CD 파이프라인
- 모니터링 및 로깅
```

---

## 📅 프로젝트 일정

```
Week 1-2: Backend 개발 (STEP 1-12) ✅ 완료
Week 3: Frontend 연결 + 통합 (STEP 13-15) ✅ 완료
Week 4: AWS 배포 (STEP 16-20) 🔄 진행 중

다음: MSA 리팩토링 (3-4주)
```

---

## 📝 체크리스트

### MVP 완성 확인

```
[ ] Frontend
  [ ] 모든 페이지 UI/UX 개선
  [ ] 모든 CRUD 기능 동작
  [ ] 반응형 디자인 확인
  [ ] 새로고침 후 데이터 유지

[ ] Backend
  [ ] 모든 API 엔드포인트 구현
  [ ] Postman에서 모든 API 테스트
  [ ] 에러 처리 및 예외 관리
  [ ] 데이터 검증

[ ] Database
  [ ] MySQL 테이블 생성
  [ ] 초기 데이터 로드
  [ ] 인덱싱 최적화
  [ ] 백업 설정

[ ] 배포 준비
  [ ] Docker 이미지 생성
  [ ] GitHub Actions CI/CD 설정
  [ ] AWS 계정 생성
  [ ] 배포 전 최종 테스트
```

---

## 🎓 학습 자료

### 주요 기술 문서

```
React:
https://react.dev/learn

Spring Boot:
https://spring.io/guides/gs/building-web/

MySQL:
https://dev.mysql.com/doc/

AWS:
https://aws.amazon.com/ko/getting-started/
```

---

## 📞 지원

```
질문이나 문제가 있으면:

1. 이 위키의 다른 문서 확인
2. GitHub Issues에서 기존 이슈 검색
3. 팀 Slack 채널에서 질문
4. 코드 리뷰 요청 (PR)
```

---

**다음 문서**: [[Architecture - 시스템 아키텍처 설명](https://claude.ai/chat/architecture.md)](./architecture.md)