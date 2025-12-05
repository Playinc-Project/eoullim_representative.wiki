# 어울림 (Eoullim) - Modules 가이드

## 📦 3. Modules - 주요 모듈별 상세 문서

**최종 업데이트**: 2025-12-04  
**버전**: MVP v1.0

---

## 🎯 모듈 개요

어울림은 크게 4가지 주요 모듈로 구성되어 있습니다:

```
1. Frontend Module (React)
2. Backend Module (Spring Boot)
3. Database Module (MySQL)
4. DevOps Module (Docker, GitHub Actions)
```

---

## 📱 1. Frontend Module (React)

### 1-1. 프로젝트 구조

```
frontend/
├── public/
│   ├── index.html
│   ├── favicon.ico
│   └── manifest.json
│
├── src/
│   ├── components/                 # 재사용 가능한 컴포넌트
│   │   ├── Auth/
│   │   │   ├── Login.jsx          # 로그인
│   │   │   ├── Signup.jsx         # 회원가입
│   │   │   ├── Auth.css           # 인증 스타일
│   │   │   └── index.js
│   │   │
│   │   └── Common/
│   │       ├── Header.jsx          # 헤더
│   │       ├── Footer.jsx          # 푸터
│   │       └── Navigation.jsx      # 네비게이션
│   │
│   ├── pages/                      # 라우트별 페이지 컴포넌트
│   │   ├── Splash/
│   │   │   ├── Splash.jsx
│   │   │   └── Splash.css
│   │   │
│   │   ├── Main/
│   │   │   ├── Main.jsx            # 공지사항 메인
│   │   │   └── Main.css
│   │   │
│   │   ├── Board/
│   │   │   ├── BoardPage.jsx       # 게시판
│   │   │   ├── BoardPage.css
│   │   │   └── WritePage.jsx       # 게시글 작성
│   │   │
│   │   ├── Post/
│   │   │   ├── PostDetailPage.jsx  # 게시글 상세
│   │   │   └── PostDetailPage.css
│   │   │
│   │   ├── Message/
│   │   │   ├── MessagePage.jsx     # 쪽지함
│   │   │   └── MessagePage.css
│   │   │
│   │   └── Profile/
│   │       ├── ProfilePage.jsx     # 프로필
│   │       └── ProfilePage.css
│   │
│   ├── services/                   # API 및 유틸리티 서비스
│   │   ├── api.js                  # ★ REST API 호출 (핵심!)
│   │   └── storage.js              # localStorage 관리
│   │
│   ├── App.js                      # 라우팅 설정
│   ├── App.css                     # 전역 스타일
│   ├── index.js                    # 진입점
│   └── index.css                   # 기본 스타일
│
├── .env                            # 환경 변수
├── package.json                    # 의존성
├── package-lock.json
└── .gitignore
```

### 1-2. 핵심 파일: api.js

```javascript
// frontend/src/services/api.js (★ 가장 중요한 파일!)

import axios from 'axios';

// API 기본 URL
const API_BASE_URL = process.env.REACT_APP_API_URL || 'http://localhost:8080/api';

// Axios 인스턴스 생성
const api = axios.create({
  baseURL: API_BASE_URL,
  headers: {
    'Content-Type': 'application/json',
  },
});

// 요청 인터셉터: 토큰 자동 추가
api.interceptors.request.use((config) => {
  const token = localStorage.getItem('token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// 응답 인터셉터: 에러 처리
api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      // 토큰 만료 → 로그인 페이지로
      localStorage.removeItem('token');
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);

// Auth API
export const authAPI = {
  signup: (email, password, username) =>
    api.post('/users/signup', { email, password, username }),
  
  login: (email, password) =>
    api.post('/users/login', { email, password }),
  
  getProfile: (userId) =>
    api.get(`/users/${userId}`),
  
  updateProfile: (userId, data) =>
    api.put(`/users/${userId}`, data),
};

// Post API (게시글)
export const postAPI = {
  create: (userId, title, content) =>
    api.post('/posts', { title, content }, { params: { userId } }),
  
  getAll: () =>
    api.get('/posts'),
  
  getOne: (postId) =>
    api.get(`/posts/${postId}`),
  
  update: (postId, userId, title, content) =>
    api.put(`/posts/${postId}`, { title, content }, { params: { userId } }),
  
  delete: (postId, userId) =>
    api.delete(`/posts/${postId}`, { params: { userId } }),
};

// Comment API (댓글)
export const commentAPI = {
  create: (postId, userId, content) =>
    api.post('/comments', { content }, { params: { postId, userId } }),
  
  getByPost: (postId) =>
    api.get(`/comments/post/${postId}`),
  
  delete: (commentId, userId) =>
    api.delete(`/comments/${commentId}`, { params: { userId } }),
};

// Message API (쪽지)
export const messageAPI = {
  send: (senderId, recipientId, content) =>
    api.post('/messages', { content }, { params: { senderId, recipientId } }),
  
  getReceived: (userId) =>
    api.get(`/messages/received/${userId}`),
  
  delete: (messageId, userId) =>
    api.delete(`/messages/${messageId}`, { params: { userId } }),
};

export default api;
```

**사용 예시**:

```javascript
// Main.jsx에서
import { postAPI } from '../../services/api';

useEffect(() => {
  postAPI.getAll()
    .then(response => setPosts(response.data))
    .catch(error => console.error('API Error:', error));
}, []);
```

### 1-3. 주요 컴포넌트: BoardPage

```javascript
// frontend/src/pages/Board/BoardPage.jsx

import React from 'react';
import { Link, useNavigate } from 'react-router-dom';
import './BoardPage.css';

const BoardPage = () => {
  const navigate = useNavigate();
  const samplePosts = Array(5).fill({
    author: '익명',
    date: '12/04',
    title: '어울림 짱짱굿!',
    content: '솔까 어울림 최고지 않남?',
    category: '자유게시판',
    likes: 100,
    comments: 100
  }).map((post, index) => ({ ...post, id: index + 1 }));

  return (
    <div className="main-container">
      <header className="board-header">
        <button onClick={() => navigate('/main')} className="back-button">
          ←
        </button>
        <h1 className="board-title">자유게시판</h1>
      </header>

      <div className="posts-wrapper">
        <div className="posts-list">
          {samplePosts.map(post => (
            <div 
              key={post.id} 
              className="post-card" 
              onClick={() => navigate(`/post/${post.id}`)}
              style={{ cursor: 'pointer' }}
            >
              <div className="post-header">
                <span className="post-category">{post.category}</span>
              </div>
              <div className="post-main">
                <h3 className="post-title">{post.title}</h3>
                <p className="post-content">{post.content}</p>
              </div>
              <div className="post-footer">
                <div className="footer-left">
                  <span className="post-author">{post.author}</span>
                  <span className="post-date">{post.date}</span>
                </div>
                <div className="post-stats">
                  <span className="likes">👍 {post.likes}</span>
                  <span className="comments">💬 댓글</span>
                </div>
              </div>
            </div>
          ))}
        </div>

        {/* FAB 버튼 - 절대 위치 (posts-wrapper 기준) */}
        <div className="fab-wrapper">
          <Link to="/board/write" className="add-button-link">
            <button className="add-button">+</button>
          </Link>
        </div>
      </div>
    </div>
  );
};

export default BoardPage;
```

### 1-4. 환경 변수

```bash
# frontend/.env

# API URL
REACT_APP_API_URL=http://localhost:8080/api

# 프로덕션 배포 시
# REACT_APP_API_URL=https://api.eoullim.com
```

### 1-5. 의존성

```json
{
  "dependencies": {
    "react": "^18.0.0",
    "react-dom": "^18.0.0",
    "react-router-dom": "^6.0.0",
    "axios": "^1.0.0"
  },
  "devDependencies": {
    "react-scripts": "5.0.0"
  }
}
```

---

## 🖥️ 2. Backend Module (Spring Boot)

### 2-1. 프로젝트 구조

```
backend/
├── src/
│   ├── main/
│   │   ├── java/com/eoullim/
│   │   │   ├── controller/         # REST 컨트롤러
│   │   │   │   ├── UserController.java
│   │   │   │   ├── PostController.java
│   │   │   │   ├── CommentController.java
│   │   │   │   └── MessageController.java
│   │   │   │
│   │   │   ├── service/            # 비즈니스 로직
│   │   │   │   ├── UserService.java
│   │   │   │   ├── PostService.java
│   │   │   │   ├── CommentService.java
│   │   │   │   └── MessageService.java
│   │   │   │
│   │   │   ├── repository/         # 데이터 접근
│   │   │   │   ├── UserRepository.java
│   │   │   │   ├── PostRepository.java
│   │   │   │   ├── CommentRepository.java
│   │   │   │   └── MessageRepository.java
│   │   │   │
│   │   │   ├── domain/             # Entity
│   │   │   │   ├── User.java
│   │   │   │   ├── Post.java
│   │   │   │   ├── Comment.java
│   │   │   │   └── Message.java
│   │   │   │
│   │   │   ├── config/             # 설정
│   │   │   │   ├── CorsConfig.java
│   │   │   │   └── AppConfig.java
│   │   │   │
│   │   │   ├── exception/          # 예외 처리
│   │   │   │   └── GlobalExceptionHandler.java
│   │   │   │
│   │   │   └── EoullimApplication.java  # 진입점
│   │   │
│   │   └── resources/
│   │       ├── application.properties    # 설정
│   │       ├── application-dev.properties
│   │       ├── application-prod.properties
│   │       └── data.sql                 # 초기 데이터
│   │
│   └── test/java/...                   # 테스트
│
├── pom.xml                          # Maven 설정
└── target/                          # 빌드 결과
```

### 2-2. 핵심 Entity: Post

```java
// backend/src/main/java/com/eoullim/domain/Post.java

package com.eoullim.domain;

import jakarta.persistence.*;
import lombok.*;
import java.time.LocalDateTime;

@Entity
@Table(name = "posts")
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
public class Post {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false)
    private String title;
    
    @Column(nullable = false, columnDefinition = "TEXT")
    private String content;
    
    @Column(nullable = false)
    private Long userId;  // 작성자 ID
    
    @Column(name = "view_count", columnDefinition = "INT DEFAULT 0")
    private Integer viewCount = 0;
    
    @Column(name = "like_count", columnDefinition = "INT DEFAULT 0")
    private Integer likeCount = 0;
    
    @Column(nullable = false, updatable = false)
    private LocalDateTime createdAt = LocalDateTime.now();
    
    @Column
    private LocalDateTime updatedAt = LocalDateTime.now();
    
    @PreUpdate
    public void onUpdate() {
        this.updatedAt = LocalDateTime.now();
    }
}
```

### 2-3. 핵심 Service: PostService

```java
// backend/src/main/java/com/eoullim/service/PostService.java

package com.eoullim.service;

import com.eoullim.domain.Post;
import com.eoullim.repository.PostRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.util.List;

@Service
@RequiredArgsConstructor
@Transactional
public class PostService {
    
    private final PostRepository postRepository;
    
    // CREATE
    public Post createPost(String title, String content, Long userId) {
        Post post = new Post();
        post.setTitle(title);
        post.setContent(content);
        post.setUserId(userId);
        return postRepository.save(post);
    }
    
    // READ (모두)
    @Transactional(readOnly = true)
    public List<Post> getAllPosts() {
        return postRepository.findAll();
    }
    
    // READ (하나)
    @Transactional(readOnly = true)
    public Post getPostById(Long id) {
        return postRepository.findById(id)
            .orElseThrow(() -> new RuntimeException("Post not found"));
    }
    
    // UPDATE
    public Post updatePost(Long id, String title, String content, Long userId) {
        Post post = getPostById(id);
        
        // 소유자 확인
        if (!post.getUserId().equals(userId)) {
            throw new RuntimeException("Unauthorized");
        }
        
        post.setTitle(title);
        post.setContent(content);
        return postRepository.save(post);
    }
    
    // DELETE
    public void deletePost(Long id, Long userId) {
        Post post = getPostById(id);
        
        // 소유자 확인
        if (!post.getUserId().equals(userId)) {
            throw new RuntimeException("Unauthorized");
        }
        
        postRepository.deleteById(id);
    }
}
```

### 2-4. 핵심 Controller: PostController

```java
// backend/src/main/java/com/eoullim/controller/PostController.java

package com.eoullim.controller;

import com.eoullim.domain.Post;
import com.eoullim.service.PostService;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import java.util.List;

@RestController
@RequestMapping("/api/posts")
@RequiredArgsConstructor
@CrossOrigin(origins = "http://localhost:3000")
public class PostController {
    
    private final PostService postService;
    
    // CREATE
    @PostMapping
    public ResponseEntity<Post> createPost(
        @RequestBody Post post,
        @RequestParam Long userId) {
        
        Post createdPost = postService.createPost(
            post.getTitle(),
            post.getContent(),
            userId
        );
        return ResponseEntity.status(HttpStatus.CREATED).body(createdPost);
    }
    
    // READ (모두)
    @GetMapping
    public ResponseEntity<List<Post>> getAllPosts() {
        List<Post> posts = postService.getAllPosts();
        return ResponseEntity.ok(posts);
    }
    
    // READ (하나)
    @GetMapping("/{id}")
    public ResponseEntity<Post> getPostById(@PathVariable Long id) {
        Post post = postService.getPostById(id);
        return ResponseEntity.ok(post);
    }
    
    // UPDATE
    @PutMapping("/{id}")
    public ResponseEntity<Post> updatePost(
        @PathVariable Long id,
        @RequestBody Post post,
        @RequestParam Long userId) {
        
        Post updatedPost = postService.updatePost(
            id,
            post.getTitle(),
            post.getContent(),
            userId
        );
        return ResponseEntity.ok(updatedPost);
    }
    
    // DELETE
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deletePost(
        @PathVariable Long id,
        @RequestParam Long userId) {
        
        postService.deletePost(id, userId);
        return ResponseEntity.noContent().build();
    }
}
```

### 2-5. 설정 파일

```properties
# backend/src/main/resources/application.properties

# Server
server.port=8080
server.servlet.context-path=/api

# MySQL
spring.datasource.url=jdbc:mysql://localhost:3306/eoullim
spring.datasource.username=root
spring.datasource.password=password123
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# JPA/Hibernate
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect
spring.jpa.properties.hibernate.format_sql=true

# Logging
logging.level.root=INFO
logging.level.com.eoullim=DEBUG
```

### 2-6. 의존성 (pom.xml)

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <version>3.5.6</version>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
    <version>3.5.6</version>
</dependency>
<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
    <version>8.0.33</version>
</dependency>
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <version>1.18.30</version>
    <scope>provided</scope>
</dependency>
```

---

## 💾 3. Database Module (MySQL)

### 3-1. 테이블 스키마

```sql
-- users 테이블
CREATE TABLE users (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    email VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    username VARCHAR(100) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_email (email)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- posts 테이블
CREATE TABLE posts (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL,
    title VARCHAR(255) NOT NULL,
    content LONGTEXT NOT NULL,
    view_count INT DEFAULT 0,
    like_count INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_user_id (user_id),
    INDEX idx_created_at (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- comments 테이블
CREATE TABLE comments (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    post_id BIGINT NOT NULL,
    user_id BIGINT NOT NULL,
    content LONGTEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (post_id) REFERENCES posts(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_post_id (post_id),
    INDEX idx_user_id (user_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- messages 테이블
CREATE TABLE messages (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    sender_id BIGINT NOT NULL,
    recipient_id BIGINT NOT NULL,
    content LONGTEXT NOT NULL,
    is_read BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP NULL,
    FOREIGN KEY (sender_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (recipient_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_recipient_id (recipient_id),
    INDEX idx_is_read (is_read)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 3-2. ER 다이어그램

```
┌─────────────┐
│   users     │
├─────────────┤
│ id (PK)     │
│ email       │
│ password    │
│ username    │
│ created_at  │
│ updated_at  │
└─────┬───────┘
      │ 1:N
      ├─────────────────┬──────────────┬─────────────────┐
      │                 │              │                 │
      ▼                 ▼              ▼                 ▼
  posts          comments         messages         messages
  (user_id)      (user_id)      (sender_id)    (recipient_id)
  (user_id)      (post_id)
      │
      └─────────────────▼
                   comments
                  (post_id)
```

### 3-3. 데이터 관계

```
User 1 —— N Post
User 1 —— N Comment
User 1 —— N Message (sender)
User 1 —— N Message (recipient)
Post 1 —— N Comment
```

---

## 🐳 4. DevOps Module

### 4-1. Docker (Dockerfile)

```dockerfile
# Dockerfile (Backend)

FROM openjdk:17-jdk-slim

WORKDIR /app

# JAR 파일 복사
COPY target/eoullim-backend-0.0.1-SNAPSHOT.jar app.jar

# 실행
ENTRYPOINT ["java", "-jar", "app.jar"]

EXPOSE 8080
```

### 4-2. GitHub Actions (CI/CD)

```yaml
# .github/workflows/deploy.yml

name: Deploy to AWS

on:
  push:
    branches: [main]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      # Backend 빌드
      - name: Build Backend
        run: |
          cd backend
          mvn clean install
      
      # Frontend 빌드
      - name: Build Frontend
        run: |
          cd frontend
          npm install
          npm run build
      
      # Docker 이미지 푸시
      - name: Push to ECR
        run: |
          aws ecr get-login-password | docker login --username AWS --password-stdin ${{ secrets.AWS_ACCOUNT_ID }}.dkr.ecr.ap-northeast-2.amazonaws.com
          docker build -t eoullim-backend:latest ./backend
          docker tag eoullim-backend:latest ${{ secrets.AWS_ACCOUNT_ID }}.dkr.ecr.ap-northeast-2.amazonaws.com/eoullim-backend:latest
          docker push ${{ secrets.AWS_ACCOUNT_ID }}.dkr.ecr.ap-northeast-2.amazonaws.com/eoullim-backend:latest
      
      # ECS 업데이트
      - name: Update ECS
        run: |
          aws ecs update-service \
            --cluster eoullim-cluster \
            --service eoullim-backend-service \
            --force-new-deployment
```

---

## ✅ 체크리스트

### 모듈 검토 항목

```
Frontend Module:
[ ] api.js 모든 엔드포인트 정의
[ ] 모든 페이지 API 연동
[ ] 에러 처리 일관성
[ ] 토큰 자동 포함

Backend Module:
[ ] 모든 Entity 정의
[ ] 모든 Repository 상속
[ ] 모든 Service 비즈니스 로직
[ ] 모든 Controller CRUD

Database Module:
[ ] 테이블 생성
[ ] 외래키 설정
[ ] 인덱스 생성
[ ] 초기 데이터 로드

DevOps Module:
[ ] Dockerfile 작성
[ ] GitHub Actions 설정
[ ] 환경 변수 설정
[ ] CI/CD 파이프라인 테스트
```

---

**다음 문서**: [[Diagrams - 자동 생성된 다이어그램 모음](https://claude.ai/chat/diagrams.md)](./diagrams.md)