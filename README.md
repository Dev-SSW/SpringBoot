# SpringBoot — Spring 학습 프로젝트 모음

> Java와 Spring Boot를 처음 학습하면서 진행한 **강의 실습, 복습, 개인 응용 프로젝트**를 모아둔 저장소입니다.

JPA 기반 쇼핑몰 예제를 시작으로 Spring Data JPA, QueryDSL, Spring Security 및 로그인 방식을 단계적으로 학습했습니다. 각 폴더는 **별도의 Gradle 프로젝트**이며, 하나의 서비스나 통합 애플리케이션을 구성하는 모듈은 아닙니다.

## 프로젝트 한눈에 보기

| 프로젝트 | 구분 | 학습 및 구현 내용 |
| --- | --- | --- |
| [`jpashop`](jpashop/) | 강의 실습 | JPA 엔티티 연관관계, 회원·상품·주문 도메인, 서비스 계층 |
| [`JpaShop_API`](JpaShop_API/) | 강의 실습 | REST API 응답 설계, DTO 변환, 지연 로딩과 조회 최적화 |
| [`JpaShop_Review`](JpaShop_Review/) | 복습 | JPA 쇼핑몰 예제를 다시 구현하며 도메인·계층 구조 복습 |
| [`DataJpa`](DataJpa/) | 강의 실습 | Spring Data JPA 리포지토리, 페이징, Projection, EntityGraph |
| [`querydsl`](querydsl/) | 강의 실습 | QueryDSL 타입 안전 조회, 동적 조건, 페이징과 DTO 조회 |
| [`JpaShop_Complete`](JpaShop_Complete/) | 개인 응용 | 쇼핑몰 예제에 Spring Data JPA와 QueryDSL을 결합 |
| [`Spring_Login`](Spring_Login/) | 구현 연습 | 쿠키·세션 로그인, Spring Security 폼 로그인, Google OAuth2 |
| [`Spring_Login_JWT`](Spring_Login_JWT/) | 구현 연습 | JWT 발급·검증, Spring Security 인증 필터, 권한 처리 |

## 1. JPA 쇼핑몰 학습

### [`jpashop`](jpashop/) — JPA와 도메인 모델의 기초

- 회원, 상품, 주문, 배송 등 쇼핑몰 엔티티와 연관관계를 모델링했습니다.
- Repository·Service·Controller를 분리하고 주문 생성·취소, 재고 처리 등의 흐름을 실습했습니다.

### [`JpaShop_API`](JpaShop_API/) — JPA를 활용한 API 개발

- 회원·주문 API에서 엔티티 직접 반환과 DTO 반환 방식의 차이를 학습했습니다.
- Fetch Join, 지연 로딩, 컬렉션 조회, 페이징 및 DTO 직접 조회 등 여러 조회 방식을 비교하는 예제를 구현했습니다.

### [`JpaShop_Review`](JpaShop_Review/) — 쇼핑몰 예제 복습

- 기존 JPA 쇼핑몰 예제를 다시 작성하며 엔티티, 리포지토리, 서비스, MVC 화면의 연결을 복습했습니다.
- 회원·상품·주문 기능과 관련 테스트를 통해 기본적인 도메인 로직을 재확인했습니다.

## 2. 데이터 접근 기술 학습 및 응용

### [`DataJpa`](DataJpa/) — Spring Data JPA

- `JpaRepository`, 메서드 이름 기반 쿼리, `@Query`, 페이징·정렬 등을 실습했습니다.
- DTO Projection, `@EntityGraph`, 벌크 수정, 조회 힌트 및 비관적 락 예제를 다뤘습니다.

### [`querydsl`](querydsl/) — QueryDSL

- `JPAQueryFactory`를 이용한 타입 안전 쿼리와 조건별 동적 조회를 학습했습니다.
- 조인, DTO 조회, 페이징 및 사용자 정의 리포지토리 구현을 실습했습니다.

### [`JpaShop_Complete`](JpaShop_Complete/) — 학습 내용 통합 응용

- 앞서 만든 JPA 쇼핑몰의 조회 계층에 Spring Data JPA와 QueryDSL을 적용했습니다.
- 주문 조회를 중심으로 조건 검색과 DTO 기반 조회를 별도 리포지토리 구현으로 구성했습니다.

## 3. 인증·인가 방식 학습

### [`Spring_Login`](Spring_Login/) — 쿠키·세션·Spring Security

- 쿠키와 `HttpSession`을 각각 이용한 로그인·로그아웃 흐름을 구현했습니다.
- Spring Security 폼 로그인, 역할 기반 접근 제어, Google OAuth2 로그인을 실습했습니다.

### [`Spring_Login_JWT`](Spring_Login_JWT/) — JWT 기반 인증

- 로그인 시 JWT를 발급하고 `Authorization: Bearer` 헤더의 토큰을 검사하는 흐름을 구현했습니다.
- Spring Security의 로그인 필터와 요청 인증 필터를 분리하여 인증 정보를 처리했습니다.

## 기술 및 참고 사항

- **언어·프레임워크:** Java 17, Spring Boot 3.1~3.3 계열 (프로젝트별 버전 상이)
- **학습 기술:** Spring MVC, Spring Data JPA, Hibernate, QueryDSL, Spring Security, OAuth2, JWT, Thymeleaf
- **데이터베이스:** H2 또는 MySQL (프로젝트별 설정에 따름)
- JPA와 데이터 접근 기술 관련 프로젝트는 **김영한 님의 Spring/JPA 강의 실습**을 바탕으로 하며, 복습과 응용을 위한 프로젝트도 포함합니다.
- 이 저장소는 **학습 과정의 코드 기록**입니다. 별도의 운영 서비스나 통합 배포 프로젝트로 설명하지 않습니다.