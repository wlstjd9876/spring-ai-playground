# Spring AI Playground

Spring AI 학습 및 LLM 관련 프로젝트를 위한 다양한 설정 테스트 환경

## 프로젝트 개요

이 프로젝트는 Spring AI를 활용한 LLM(Large Language Model) 애플리케이션 개발을 학습하고, 다양한 AI 기능을 실험하기 위한 플레이그라운드입니다.

## 기술 스택

- **Java**: 25
- **Spring Boot**: 3.5.6
- **Spring AI**: 1.0.3
- **Database**: MySQL, PostgreSQL (PGVector)
- **Build Tool**: Gradle

## 주요 기능

### AI 모델
- **Anthropic Claude**: Spring AI Anthropic 모델 통합

### Vector Store
- **PGVector**: PostgreSQL 기반 벡터 저장소
- 벡터 검색 및 임베딩 관리

### Chat Memory
- **JDBC 기반 대화 이력 관리**: 채팅 세션 및 컨텍스트 영구 저장

### 추가 기능
- **WebSocket**: 실시간 통신 지원
- **Spring Actuator**: 애플리케이션 모니터링 및 관리
- **JPA**: 데이터베이스 연동

## 시작하기

### 필수 요구사항

- JDK 25
- MySQL 데이터베이스
- PostgreSQL (PGVector 확장 설치 필요)

### 설치 및 실행

1. 저장소 클론
```bash
git clone <repository-url>
cd spring-ai-playground
```

2. 빌드
```bash
./gradlew build
```

3. 실행
```bash
./gradlew bootRun
```

## 환경 설정

`src/main/resources/application.properties` 파일에서 다음 설정을 추가해야 합니다:

```properties
# Anthropic API 설정
spring.ai.anthropic.api-key=your-api-key

# 데이터베이스 설정
spring.datasource.url=jdbc:mysql://localhost:3306/your-database
spring.datasource.username=your-username
spring.datasource.password=your-password

# PGVector 설정
spring.ai.vectorstore.pgvector.host=localhost
spring.ai.vectorstore.pgvector.port=5432
spring.ai.vectorstore.pgvector.database=vectordb
```

## 프로젝트 구조

```
spring-ai-playground/
├── src/
│   ├── main/
│   │   ├── java/kr/co/hohou/springaiplayground/
│   │   │   └── SpringAiPlaygroundApplication.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
└── build.gradle
```

## 학습 목표

- Spring AI 프레임워크 이해
- LLM 모델 통합 및 활용
- Vector Store를 활용한 의미 검색
- Chat Memory를 통한 대화 컨텍스트 관리
- 실시간 AI 채팅 애플리케이션 구현

## 라이선스

MIT License