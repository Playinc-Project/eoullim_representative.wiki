# 🚀 어울림 (Eoullim) 코드 위키

**프로젝트 상태**: MVP v1.0 완성 ✅  
**다음 단계**: AWS 서버리스 배포 (STEP 16-20)  
**협업자 용도**: 코드 리뷰 및 팔로업

---

## 📖 위키 문서 구조

본 위키는 협업자가 어울림 프로젝트의 코드를 이해하고 리뷰하기 위한 완전한 가이드입니다.

### 🎯 4가지 주요 섹션

```
1. Overview (개요)
   → 프로젝트 소개 및 빠른 시작 가이드

2. Architecture (아키텍처)
   → 시스템 전체 구조 및 설계 원칙

3. Modules (모듈)
   → Frontend, Backend, Database 상세 문서

4. Diagrams (다이어그램)
   → 시각화된 데이터 흐름 및 플로우
```

---

## 🚀 빠른 네비게이션

### 🔰 처음 읽어야 할 문서

```
1️⃣ 이 페이지 (지금 읽는 중!)
    ↓
2️⃣ WIKI_1_OVERVIEW.md (프로젝트 개요)
    ├─ 프로젝트 소개
    ├─ 빠른 시작 가이드
    ├─ 프로젝트 구조
    └─ FAQ
    ↓
3️⃣ WIKI_2_ARCHITECTURE.md (시스템 아키텍처)
    ├─ 전체 시스템 구조
    ├─ 계층 구조 (Layered)
    ├─ 데이터 흐름
    └─ 설계 패턴
```

### 👨‍💻 역할별 추천 문서

```
Frontend 개발자:
├─ WIKI_1_OVERVIEW.md → 1-1, 1-2, 2-1, 2-2
├─ WIKI_3_MODULES.md → Section 1 (Frontend Module)
├─ WIKI_2_ARCHITECTURE.md → 3-1 (Frontend Architecture)
└─ WIKI_4_DIAGRAMS.md → 1-1, 3-1 (UI Flow)

Backend 개발자:
├─ WIKI_1_OVERVIEW.md → 1-1, 1-2, 2-1, 2-2
├─ WIKI_3_MODULES.md → Section 2 (Backend Module)
├─ WIKI_2_ARCHITECTURE.md → 3-2 (Backend Architecture)
└─ WIKI_4_DIAGRAMS.md → 2-1, 2-2 (API Flow)

DevOps 엔지니어:
├─ WIKI_1_OVERVIEW.md → 모두 읽기
├─ WIKI_3_MODULES.md → Section 3, 4 (Database, DevOps)
├─ WIKI_2_ARCHITECTURE.md → 7 (배포 아키텍처)
└─ WIKI_4_DIAGRAMS.md → 5 (배포 구조)

QA/테스터:
├─ WIKI_1_OVERVIEW.md → 4 (테스트)
├─ WIKI_2_ARCHITECTURE.md → 4-2 (API 엔드포인트)
├─ WIKI_3_MODULES.md → 2-4 (Controller 예제)
└─ WIKI_4_DIAGRAMS.md → 3-1 (사용자 플로우)
```

---

## 📚 문서별 핵심 내용 요약

### 📖 1. Overview (프로젝트 개요)

**길이**: ~15분 읽기  
**난이도**: ⭐☆☆☆☆ (입문)

```
핵심 내용:
✓ 어울림이란 무엇인가?
✓ 주요 기능 목록
✓ 기술 스택 (React, Spring Boot, MySQL)
✓ 로컬 개발 환경 설정 방법
✓ 프로젝트 폴더 구조
✓ 자주 묻는 질문 (FAQ)

읽고 나면 알 수 있는 것:
→ 프로젝트의 목표와 현재 상태
→ 로컬에서 직접 코드 실행하는 방법
→ 기본적인 문제 해결 방법
```

**🎯 추천 대상**:
- 프로젝트 처음 접하는 사람
- 로컬 개발 환경 설정 필요한 사람
- 기술 스택 확인하려는 사람

---

### 🏗️ 2. Architecture (시스템 아키텍처)

**길이**: ~20분 읽기  
**난이도**: ⭐⭐⭐☆☆ (중급)

```
핵심 내용:
✓ 전체 시스템 구조 (Frontend, Backend, Database)
✓ 계층별 아키텍처 (Presentation → Database)
✓ 데이터 흐름 (게시글 생성/조회)
✓ 모듈별 상세 설명 (Frontend, Backend, Database)
✓ Request/Response 사이클
✓ 보안 설계 (인증, 암호화)
✓ 성능 최적화 전략
✓ 배포 아키텍처 (AWS 서버리스)

읽고 나면 알 수 있는 것:
→ 전체 시스템이 어떻게 동작하는가
→ 각 계층의 책임과 역할
→ 데이터가 어떻게 흐르는가
→ 보안과 성능이 어떻게 구현되는가
```

**🎯 추천 대상**:
- 전체 시스템을 이해하려는 사람
- 새로운 기능 추가 전에 읽어야 할 문서
- 아키텍처 리뷰를 하려는 사람

---

### 📦 3. Modules (주요 모듈별 상세)

**길이**: ~30분 읽기  
**난이도**: ⭐⭐⭐⭐☆ (고급)

```
핵심 내용:
✓ Frontend Module (React)
  - 프로젝트 구조
  - api.js (★ 가장 중요한 파일)
  - 주요 컴포넌트 (BoardPage)
  - 환경 변수 설정

✓ Backend Module (Spring Boot)
  - 프로젝트 구조
  - Entity 예제 (Post)
  - Service 예제 (PostService)
  - Controller 예제 (PostController)
  - 설정 파일 (application.properties)

✓ Database Module (MySQL)
  - 테이블 스키마 (SQL)
  - ER 다이어그램
  - 데이터 관계

✓ DevOps Module
  - Dockerfile
  - GitHub Actions CI/CD

읽고 나면 알 수 있는 것:
→ 각 모듈의 실제 코드
→ 각 파일의 역할과 책임
→ 모듈 간 통신 방식
→ 실제 구현 패턴
```

**🎯 추천 대상**:
- 특정 모듈을 깊이 있게 이해하려는 사람
- 코드 리뷰를 하려는 사람
- 새로운 기능을 구현하려는 사람
- 버그를 디버깅하려는 사람

---

### 📊 4. Diagrams (시각화 다이어그램)

**길이**: ~15분 읽기  
**난이도**: ⭐⭐☆☆☆ (입문~중급)

```
핵심 내용:
✓ 시스템 아키텍처 다이어그램
✓ 계층별 아키텍처 시각화
✓ 데이터 흐름 다이어그램
  - 게시글 생성 (Create)
  - 게시글 조회 (Read)
  - 댓글 추가 (Create Comment)
✓ 사용자 상호작용 플로우
  - 회원가입 → 로그인 → 게시글 작성
✓ 데이터베이스 ER 다이어그램
✓ 배포 아키텍처 (AWS)
✓ CI/CD 파이프라인

읽고 나면 알 수 있는 것:
→ 시스템 구조를 한눈에 파악
→ 데이터가 어떻게 움직이는지 시각화
→ 사용자의 관점에서 흐름 이해
→ 배포 구조 이해
```

**🎯 추천 대상**:
- 시각적으로 이해하기를 선호하는 사람
- 시스템 전체를 빠르게 파악하고 싶은 사람
- 다른 팀원에게 설명할 때 참고하려는 사람

---

## 🔄 읽는 순서 추천

### 시나리오 1: 완전 초보자

```
1️⃣ 이 페이지 (2분)
    ↓
2️⃣ WIKI_1_OVERVIEW.md (15분)
    - 프로젝트 소개
    - 빠른 시작 가이드
    ↓
3️⃣ 로컬에서 코드 직접 실행 (30분)
    cd frontend && npm start
    cd backend && mvn spring-boot:run
    ↓
4️⃣ WIKI_4_DIAGRAMS.md (15분)
    - 시각적 이해
    ↓
5️⃣ WIKI_2_ARCHITECTURE.md (20분)
    - 전체 아키텍처 이해
    ↓
6️⃣ WIKI_3_MODULES.md (필요시)
    - 특정 모듈 깊이 있게 학습

총 소요 시간: ~1.5시간
```

### 시나리오 2: 경험 많은 개발자

```
1️⃣ WIKI_2_ARCHITECTURE.md (10분)
    - 빠르게 전체 구조 파악
    ↓
2️⃣ WIKI_4_DIAGRAMS.md (10분)
    - 핵심 플로우 확인
    ↓
3️⃣ WIKI_3_MODULES.md (자유선택)
    - 궁금한 모듈만 확인
    ↓
4️⃣ 코드 리뷰 시작

총 소요 시간: ~30분
```

### 시나리오 3: 특정 모듈만 관심 있는 개발자

```
Frontend 개발자:
1️⃣ WIKI_1_OVERVIEW.md 2-1, 2-2 섹션
2️⃣ WIKI_3_MODULES.md Section 1 (Frontend)
3️⃣ WIKI_4_DIAGRAMS.md 1-1, 3-1 섹션
4️⃣ 코드 리뷰 시작

Backend 개발자:
1️⃣ WIKI_1_OVERVIEW.md 2-1, 2-2 섹션
2️⃣ WIKI_3_MODULES.md Section 2 (Backend)
3️⃣ WIKI_4_DIAGRAMS.md 2-1, 2-2 섹션
4️⃣ 코드 리뷰 시작

총 소요 시간: ~45분
```

---

## 🎯 코드 리뷰 체크리스트

이 위키를 읽은 후, 다음 항목들을 확인하며 코드를 리뷰하세요:

### Frontend 코드 리뷰

```
[ ] API 호출
  [ ] api.js에서 모든 엔드포인트 정의되어 있는가?
  [ ] 각 페이지가 올바른 API를 호출하는가?
  [ ] 에러 처리가 있는가?
  [ ] 로딩 상태가 표시되는가?

[ ] UI/UX
  [ ] 디자인이 와이어프레임과 일치하는가?
  [ ] 반응형 디자인이 구현되어 있는가?
  [ ] 모바일(375px), 태블릿(768px), 데스크톱 테스트 완료?
  [ ] 색상이 일관되는가? (Purple #9B59B6)
  [ ] FAB 버튼 위치가 정확한가?

[ ] CRUD 기능
  [ ] Create: 작성 후 목록에 즉시 보이는가?
  [ ] Read: 모든 페이지에서 데이터가 표시되는가?
  [ ] Update: 수정 기능이 있고 DB에 반영되는가?
  [ ] Delete: 삭제 후 목록에서 사라지는가?

[ ] 상태 관리
  [ ] localStorage 사용이 올바른가?
  [ ] 토큰이 올바르게 저장/로드되는가?
  [ ] 페이지 새로고침 후 데이터가 유지되는가?
```

### Backend 코드 리뷰

```
[ ] Entity 설계
  [ ] 모든 필드가 정의되어 있는가?
  [ ] @Column, @JoinColumn 어노테이션이 있는가?
  [ ] created_at, updated_at이 자동 관리되는가?
  [ ] 외래키 관계가 정확한가?

[ ] Repository 구현
  [ ] JpaRepository를 상속하는가?
  [ ] 필요한 커스텀 쿼리가 정의되어 있는가?
  [ ] 쿼리 메서드 이름이 명확한가?

[ ] Service 구현
  [ ] 비즈니스 로직이 분리되어 있는가?
  [ ] @Transactional 어노테이션이 있는가?
  [ ] null 체크와 예외 처리가 있는가?
  [ ] 로깅이 적절한 레벨로 되어 있는가?

[ ] Controller 구현
  [ ] @RestController, @CrossOrigin 어노테이션이 있는가?
  [ ] 모든 CRUD 메서드가 구현되어 있는가?
  [ ] HTTP 상태 코드가 올바른가? (201, 200, 204, 400, 404)
  [ ] @RequestBody, @PathVariable, @RequestParam이 올바른가?
  [ ] 응답 형식이 일관되는가?

[ ] 예외 처리
  [ ] GlobalExceptionHandler가 있는가?
  [ ] 모든 예외가 처리되는가?
  [ ] 에러 응답 형식이 일관되는가?

[ ] API 테스트
  [ ] Postman으로 모든 엔드포인트 테스트 완료?
  [ ] 성공 케이스 확인?
  [ ] 에러 케이스 확인?
  [ ] 권한 확인 로직 있는가?
```

### Database 코드 리뷰

```
[ ] 테이블 설계
  [ ] 모든 테이블이 생성되었는가?
  [ ] Primary Key가 정의되어 있는가?
  [ ] Foreign Key가 올바르게 설정되어 있는가?
  [ ] Unique 제약조건이 있는가? (예: email)
  [ ] Default 값이 설정되어 있는가?

[ ] 인덱싱
  [ ] 조회가 빈번한 컬럼에 인덱스가 있는가?
  [ ] 외래키에 인덱스가 있는가?
  [ ] 정렬/필터링이 빈번한 컬럼에 인덱스가 있는가?

[ ] 초기 데이터
  [ ] data.sql에 샘플 데이터가 있는가?
  [ ] 테스트에 필요한 최소 데이터가 충분한가?

[ ] 정규화
  [ ] 테이블이 3NF까지 정규화되었는가?
  [ ] 중복 데이터가 없는가?
```

---

## 🚀 다음 단계 (STEP 16-20)

현재 MVP 완성 후, 다음은 AWS 서버리스 배포입니다!

```
STEP 16: AWS 서버리스 배포 기초
├─ AWS 계정 생성
├─ IAM 사용자 설정
└─ AWS CLI 설치

STEP 17: Frontend 배포 (S3 + CloudFront)
├─ React 빌드
├─ S3 버킷 생성
├─ CloudFront 배포
└─ CDN 캐싱 설정

STEP 18: Backend 배포 (ECS + RDS)
├─ Docker 이미지 생성
├─ ECR에 푸시
├─ ECS 클러스터 설정
└─ RDS MySQL 생성

STEP 19: API Gateway 연동
├─ API Gateway 생성
├─ ALB 설정
├─ CORS 설정
└─ 모든 엔드포인트 테스트

STEP 20: 모니터링 & 최적화
├─ CloudWatch 설정
├─ Auto Scaling 설정
├─ 성능 최적화
└─ 배포 완료!

예상 시간: 3-4일
```

**배포 가이드**: `/mnt/user-data/outputs/AWS_FREE_TIER_COST_OPTIMIZATION.md` 참고

---

## 📞 문의 및 지원

### 이 위키에서 찾을 수 없는 내용

```
1. 특정 버그 해결: GitHub Issues 생성
2. 기술 논의: Slack/Discord #eoullim-dev
3. 코드 리뷰: Pull Request 생성
4. 배포 관련: STEP 16-20 가이드 참고
```

### 위키 업데이트

이 위키는 프로젝트가 진행됨에 따라 계속 업데이트됩니다.

```
최근 업데이트: 2025-12-04
버전: MVP v1.0
다음 업데이트 예정: STEP 16-20 배포 후
```

---

## 📊 빠른 통계

```
프로젝트 규모:
├─ Frontend 컴포넌트: 20+
├─ Backend 엔드포인트: 12+
├─ Database 테이블: 4
├─ 코드 라인 수: 5,000+
└─ 문서 라인 수: 2,000+

개발 시간:
├─ Backend (STEP 1-12): 2주
├─ Frontend (STEP 13-15): 1주
├─ 통합 테스트: 3-4일
└─ 총 개발 시간: ~4주

다음 마일스톤:
└─ AWS 배포 (STEP 16-20): 3-4일
```

---

## 🎓 학습 자료

각 위키 문서에서 추천하는 외부 학습 자료:

```
React:
https://react.dev/learn

Spring Boot:
https://spring.io/guides/gs/building-web/

MySQL:
https://dev.mysql.com/doc/

AWS:
https://aws.amazon.com/ko/getting-started/

Git:
https://git-scm.com/book/en/v2
```

---

## ✅ 준비 완료!

이제 협업자가 코드를 이해하고 리뷰하기 위한 모든 준비가 완료되었습니다!

**다음 단계**:
1. 이 페이지 협업자에게 공유
2. 역할별 추천 문서 참고
3. 코드 리뷰 체크리스트 사용
4. 질문/피드백 환영!

---

## 📚 전체 문서 목록

```
1. 이 파일 (WIKI_INDEX.md)
   → 네비게이션 및 개요

2. WIKI_1_OVERVIEW.md
   → 프로젝트 개요 및 빠른 시작

3. WIKI_2_ARCHITECTURE.md
   → 시스템 아키텍처 설명

4. WIKI_3_MODULES.md
   → 주요 모듈별 상세 문서

5. WIKI_4_DIAGRAMS.md
   → 시각화 다이어그램 모음
```

---