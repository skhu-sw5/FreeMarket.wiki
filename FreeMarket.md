# FreeMarket 프로젝트
FreeMarket은 개인 간 온라인 중고 거래 플랫폼 애플리케이션입니다. 사용자들은 상품을 등록하고, 검색하며, 구매할 수 있습니다.

## 주요 기능

- 회원 가입 및 로그인(일반/판매자/관리자)
- 상품 등록, 검색, 구매
- 주문 및 결제 관리
- 리뷰 시스템

## 기술 스택

- Backend: Spring Boot 3.4.4, Java 21
- Security: Spring Security, JWT
- DateBase: H2(개발), MySQL(운영), RDS
- Frontend: HTML, CSS, JavaScript, Vue
- 빌드 도구: Gradle

## 목차

1. [개발 환경 설정](#개발-환경-설정)
2. [프로젝트 구조](#프로젝트-구조)
3. [도메인 모델](#도메인-모델)
4. [API 명세](#도메인-모델)
5. [프론트엔드 가이드](#프론트엔드-가이드)
6. [배포 가이드](#배포-가이드)

# 개발 환경 설정

- JDK 21
- Git
- IDE (IntelliJ IDEA 권장)
- H2 (개발 환경용)

H2 콘솔은 애플리케이션 실행 후 다음 URL에서 접근 가능합니다
http://localhost:8080/h2-console

- JDBC URL: jdbc:h2:tcp://localhost/~/freemarket
- 사용자명: sa
- 비밀번호: (빈 문자열)
 
### application-secret.yml 설정
프로젝트 루트에 src/main/resources/application-secret.yml 파일을 생성하고 다음 내용을 추가합니다
```java
spring:
  config:
    activate:
      on-profile: secret

# MySQL 데이터베이스 연결 정보
mysql:
  host: localhost
  port: 3306
  database: freemarket
  username: root
  password: your_password

# JWT 설정
jwt:
  secret-key: your_jwt_secret_key
  access-token-validity-in-seconds: 3600     # 1시간
  refresh-token-validity-in-seconds: 2592000 # 30일
```

# 프로젝트 구조
![image](https://github.com/user-attachments/assets/437b59a3-aeff-4d6f-85e2-92bc1155ced3)
