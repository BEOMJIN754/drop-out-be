<div align="center">

<img src="docs/images/banner.png" alt="DROP" width="100%" />

# DROP. — Backend

**흩어진 패션 브랜드의 발매 일정을, 관심 브랜드만 골라 한곳에서.**

브랜드 공식 사이트를 직접 수집하고, 사용자별 팔로우·브랜드 요청을 관리하는 Spring Boot API 서버

[![Java](https://img.shields.io/badge/Java-21-007396?style=flat-square&logo=openjdk&logoColor=white)](#)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1-6DB33F?style=flat-square&logo=springboot&logoColor=white)](#)
[![Spring Security](https://img.shields.io/badge/Spring%20Security-Session%20%2B%20CSRF-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)](#)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)](#)
[![jsoup](https://img.shields.io/badge/jsoup-1.21-E34F26?style=flat-square)](#)
[![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white)](#)

[Frontend 저장소 →](https://github.com/BEOMJIN754/drop-out-fe)

</div>

---

## 목차

- [기획 배경](#-기획-배경)
- [주요 기능](#-주요-기능)
- [시스템 액터](#-시스템-액터)
- [아키텍처](#-아키텍처)
- [데이터 모델](#-데이터-모델)
- [API](#-api)
- [크롤러](#-크롤러)
- [설계 포인트](#-설계-포인트)
- [실행 방법](#-실행-방법)
- [테스트](#-테스트)
- [프로젝트 구조](#-프로젝트-구조)
- [개선 방향](#-개선-방향)

## 💡 기획 배경

패션 브랜드의 새 컬렉션·협업 발매 정보는 공식 홈페이지, SNS, 뉴스 페이지 등 브랜드마다 다른 곳에 올라옵니다. 여러 브랜드를 지켜보는 사람은 같은 사이트를 반복해서 들어가야 하고, 규모가 작은 브랜드나 SPA 브랜드의 협업 소식은 통합 서비스에서 찾기 어렵습니다.

| Pain point | DROP의 해결 |
| --- | --- |
| 브랜드별로 분산된 발매 정보 | 브랜드 공식 사이트를 직접 수집해 한 DB에 모음 |
| 반복적인 탐색 비용 | 발매 예정 → 최근 발매 → 일정 미정 순으로 한 화면에 정리 |
| 개인화된 발매 정보 확인의 어려움 | 관심 브랜드 팔로우 → **My Drop** 에서 그 브랜드 일정만 확인 |
| 작은 브랜드에 대한 낮은 접근성 | 사용자가 원하는 브랜드를 **요청**하고 관리자가 검토 |

## ✨ 주요 기능

- **브랜드·릴리즈 조회** — 브랜드 목록, 브랜드별 릴리즈, 릴리즈 상세 (발매 상태는 조회 시점에 계산)
- **세션 로그인** — 서버 세션 + CSRF 토큰, `USER` / `ADMIN` 역할 분리
- **브랜드 팔로우** — 세션 사용자 기준으로만 팔로우/언팔로우 (클라이언트에서 사용자 ID를 받지 않음)
- **브랜드 등록 요청** — 회원이 요청 → 관리자가 `PENDING → APPROVED / REJECTED` 처리, 20건 단위 페이지네이션
- **공식 사이트 크롤러 4종** — Supreme · Palace · SAN SAN GEAR · SPAO, API 서버와 분리된 단독 실행

## 👥 시스템 액터

<img src="docs/images/actors.png" alt="시스템 액터" width="100%" />

| 액터 | 할 수 있는 일 |
| --- | --- |
| 비회원 | 브랜드 검색, 릴리즈 조회, 공식 사이트 이동 |
| 회원 | 관심 브랜드 팔로우/해제, My Drop 조회, 브랜드 요청 |
| 관리자 | 브랜드 요청 전체 조회, 승인·거절 |
| 외부 브랜드 사이트 *(Secondary)* | 크롤러가 발매 정보를 수집하는 대상 |

## 🏗 아키텍처

```mermaid
flowchart LR
    subgraph Client
        FE["Vue 3 + Vite<br/>(drop-out-fe)"]
    end

    subgraph API["Spring Boot API :8080"]
        SEC["Spring Security<br/>Session · CSRF · Role"]
        CTRL["Auth / Brand / Release<br/>Follow / Request Controller"]
        SVC["Service · JPA Repository"]
        SEC --> CTRL --> SVC
    end

    subgraph Crawler["CrawlerApplication (./gradlew crawl)"]
        MGR["CrawlerManager<br/>Virtual Thread 병렬 실행"]
        C1["Supreme"]
        C2["Palace"]
        C3["SAN SAN GEAR"]
        C4["SPAO"]
        MGR --> C1 & C2 & C3 & C4
    end

    DB[("PostgreSQL<br/>dropout")]
    EXT["브랜드 공식 사이트 / 공개 API"]

    FE -- "/api (Vite proxy)" --> SEC
    SVC --> DB
    C1 & C2 & C3 & C4 -- "jsoup / JSON" --> EXT
    C1 & C2 & C3 & C4 -- "upsert" --> DB
```

- API 서버는 크롤러를 실행하지 않습니다. 크롤러는 별도 진입점(`CrawlerApplication`)으로 한 번 돌고 종료되며, HTTP 포트를 열지 않아 API 서버가 켜져 있어도 함께 실행할 수 있습니다.

## 🗂 데이터 모델

<img src="docs/images/data-model.png" alt="데이터 모델" width="100%" />

<details>
<summary><b>ERD (PostgreSQL <code>dropout.public</code>)</b></summary>
<br/>
<img src="docs/images/erd.png" alt="ERD" width="640" />
</details>

| 관계 | 설명 |
| --- | --- |
| users — brands | M:N 팔로우 관계를 `brand_follows` 로 풀어 1:M 두 개로 나눔. `(user_id, brand_id)` 유니크 |
| users — brand_requests | 1:M. 요청은 반드시 요청한 사용자가 있어야 함 (`user_id` 필수 FK) |
| brands — releases | 1:M. 릴리즈는 반드시 브랜드에 속함 |

- **ID**: 모든 ID는 DB가 생성하는 `bigint`. 생성 요청에는 `id`·`slug` 를 받지 않음
- **Enum**: `EnumType.STRING` + PostgreSQL `CHECK` 제약으로 저장 (ordinal 사용 안 함)

| Enum | 값 |
| --- | --- |
| `UserRole` | `USER`, `ADMIN` |
| `BrandCategory` | `STREETWEAR`, `SKATE_STREETWEAR`, `TECHNICAL_STREETWEAR`, `CASUAL_COLLABORATION`, `SPORTSWEAR`, `CONTEMPORARY`, `OTHER` |
| `ReleaseType` | `DROP`, `COLLAB`, `CAPSULE`, `SEASONAL`, `LIMITED`, `OTHER` |
| `ReleaseStatus` | `UPCOMING`, `RELEASED`, `UNKNOWN` — 저장하지 않고 발매 시각/날짜로 조회 시 계산 |
| `RequestStatus` | `PENDING`, `APPROVED`, `REJECTED` |

- 발매 일정은 `release_at`(날짜+시각 확정) → `release_date`(날짜만 확정) → `null`(미정) 순으로 저장하고, 원문의 일정 문구는 `date_label` 에 그대로 남겨 상세 화면에서 출처로 보여줍니다.

## 🔌 API

전체 명세: [`demo/openapi.yml`](demo/openapi.yml)

<details open>
<summary><b>인증</b> — 전체 페이지, 로그인 모달</summary>

| 기능 | Method | URL | 권한 |
| --- | --- | --- | --- |
| 로그인 (세션 생성) | `POST` | `/api/auth/login` | 공개 |
| 현재 사용자·권한 조회 | `GET` | `/api/auth/me` | 로그인 |
| CSRF 토큰 발급 | `GET` | `/api/auth/csrf` | 공개 |
| 로그아웃 | `POST` | `/api/auth/logout` | 로그인 |

</details>

<details open>
<summary><b>브랜드 · 릴리즈</b> — 홈, Brands, Discover, 릴리즈 상세</summary>

| 기능 | Method | URL | 권한 |
| --- | --- | --- | --- |
| 브랜드 전체 조회 | `GET` | `/api/brands` | 공개 |
| 브랜드 단건 조회 | `GET` | `/api/brands/{id}` | 공개 |
| 브랜드 생성 | `POST` | `/api/brands/create` | 로그인 |
| 전체 / 브랜드별 릴리즈 조회 | `GET` | `/api/releases` · `/api/releases?brand={brandId}` | 공개 |
| 릴리즈 단건 조회 | `GET` | `/api/releases/{id}` | 공개 |
| 릴리즈 생성 | `POST` | `/api/releases` | 로그인 |

</details>

<details open>
<summary><b>팔로우</b> — Brands, My Drop, 릴리즈 상세</summary>

| 기능 | Method | URL | 권한 |
| --- | --- | --- | --- |
| 내 팔로우 브랜드 ID 목록 | `GET` | `/api/me/follows` | 회원 |
| 브랜드 팔로우 (중복 없음) | `PUT` | `/api/me/follows/{brandId}` | 회원 |
| 브랜드 언팔로우 | `DELETE` | `/api/me/follows/{brandId}` | 회원 |

</details>

<details open>
<summary><b>브랜드 요청</b> — Request, 관리자 요청 목록</summary>

| 기능 | Method | URL | 권한 |
| --- | --- | --- | --- |
| 브랜드 등록 요청 | `POST` | `/api/brand/requests` | 회원 |
| 내 요청 목록 (20건씩) | `GET` | `/api/brand/requests?page={page}` | 회원 |
| 전체 요청 목록 (최신순 20건씩) | `GET` | `/api/brand/admin/requests?page={page}` | 관리자 |
| 요청 승인 · 거절 | `PATCH` | `/api/brand/admin/requests/{id}/status` | 관리자 |

```jsonc
// PATCH /api/brand/admin/requests/{id}/status
{ "status": "APPROVED" }   // 또는 "REJECTED" — 잘못된 값 400, 없는 요청 404
```

</details>

## 🕷 크롤러

브랜드마다 발매 정보를 올리는 방식이 달라, 사이트별 파서를 따로 두고 공통 인터페이스 `ReleaseCrawler` 로 묶었습니다.

| 브랜드 | 수집 대상 | 일정 처리 |
| --- | --- | --- |
| **Supreme** | 공식 뉴스 첫 페이지, 아시아 발매일 (CDN 데이터셋은 `SUPREME_DATASET` 로 설정) | 발매일이 없으면 `null` 유지 |
| **Palace** | 공지 링크 최대 8개, 한국 매장 발매 시각 | 연도는 홈페이지 시즌으로 추정하고 공지 요일과 대조 |
| **SAN SAN GEAR** | 홈페이지 현재 컬렉션 + 공식 JSON-LD 로고 | 같은 URL이라도 컬렉션 제목이 바뀌면 새 레코드 |
| **SPAO** | 공식 콜라보 기획전 배너 공개 API | 배너 이미지 날짜를 발매일로 쓰지 않음 → `COLLAB`·`UNKNOWN` |

```bash
cd demo
./gradlew crawl          # 활성화된 크롤러를 병렬로 한 번 실행하고 종료
```

- `CrawlerManager` 가 **Virtual Thread** 로 크롤러를 동시에 실행하고 모두 끝날 때까지 기다립니다. 성공·실패는 크롤러마다 따로 로그를 남깁니다.
- 브랜드는 이름으로, 릴리즈는 `(brand_id, source_url, title)` 로 찾아 **upsert** — 다시 수집해도 ID와 생성 시각이 유지되고 중복 행이 생기지 않습니다.
- 수집에 실패하거나 응답이 비면 **기존 데이터를 지우지 않습니다.**
- 크롤러별로 끌 수 있습니다: `SUPREME_CRAWLER_ENABLED`, `PALACE_CRAWLER_ENABLED`, `SANSAN_CRAWLER_ENABLED`, `SPAO_CRAWLER_ENABLED` (`false`)

## 🧩 설계 포인트

**1. 지어내지 않는 발매일**
확인되지 않은 날짜는 `null` 로 두고 화면에서 "미정"으로 표시합니다. 원문 일정 문구는 `date_label` 로 남겨 출처를 보여주고, 날짜가 확정된 릴리즈만 캘린더(`.ics`) 다운로드를 허용합니다.

**2. 세션 사용자 기준 권한**
팔로우·요청 API는 세션의 사용자만 대상으로 하고 사용자 ID를 클라이언트에서 받지 않습니다. 응답은 DTO로만 내보내 사용자 엔티티와 비밀번호 해시가 직렬화되지 않습니다. `/api/brand/admin/**` 는 `ADMIN` 역할만 접근합니다.

**3. 안전한 스키마 변경**
slug 기반 ID → 숫자 ID, 문자열 → Enum 전환을 트랜잭션 SQL 마이그레이션으로 진행했습니다 ([`demo/migrations`](demo/migrations)). 변경 전 `pg_dump` 백업을 남기고, 매칭되지 않는 데이터가 있으면 전체 롤백합니다. 이후 Hibernate는 `ddl-auto=validate` 로 두어 지운 컬럼이 몰래 다시 생기지 않게 했습니다.

**4. API 서버와 크롤러 분리**
처음에는 서버 시작 후 1시간 간격으로 크롤러가 돌았지만, 수집 실패가 API에 영향을 주지 않도록 별도 진입점(`./gradlew crawl`)으로 분리했습니다.

## 🚀 실행 방법

**요구 사항**: JDK 21, PostgreSQL

```bash
cd demo

# DB 연결 (기본값: jdbc:postgresql://localhost:5432/dropout)
export DB_URL=jdbc:postgresql://localhost:5432/dropout
export DB_USERNAME=<user>
export DB_PASSWORD=<password>

# 빈 DB에서 처음 한 번만: 스키마 생성
./gradlew bootRun --args='--spring.jpa.hibernate.ddl-auto=update'

# 이후 실행 (ddl-auto=validate)
./gradlew bootRun
```

- 회원가입 API는 없습니다. `LOGIN_SEED_USERNAME`, `LOGIN_SEED_PASSWORD` 를 주면 계정이 없을 때 하나 만들어 줍니다 (기본 역할 `USER`).
- 프론트엔드는 [drop-out-fe](https://github.com/BEOMJIN754/drop-out-fe) 에서 `npm run dev` — Vite가 `/api` 를 `localhost:8080` 으로 프록시합니다.

## ✅ 테스트

```bash
cd demo
SUPREME_CRAWLER_ENABLED=false PALACE_CRAWLER_ENABLED=false \
SANSAN_CRAWLER_ENABLED=false SPAO_CRAWLER_ENABLED=false \
./gradlew test
```

| 구분 | 테스트 |
| --- | --- |
| 파서 | `SupremeParserTests`, `PalaceParserTests`, `SansanGearParserTests`, `SpaoParserTests` |
| 통합 (PostgreSQL) | `NumericIdsIntegrationTests`, `EnumIntegrationTests`, `BrandFollowIntegrationTests`, `RequestPaginationIntegrationTests` |
| 서비스 | `LoginServiceTests`, `CurrentUserServiceTests`, `BrandRequestTests`, `CrawlerManagerTests` |

- 통합 테스트는 PostgreSQL이 필요하며 DB 쓰기를 롤백합니다.
- `SUPREME_CAPTURE`, `PALACE_CAPTURE_DIR`, `SANSAN_CAPTURE`, `SPAO_CAPTURE` 로 실제 수집 응답을 캡처해 파서를 검증할 수 있습니다.

## 📁 프로젝트 구조

```
demo/
├── openapi.yml                       # API 명세
├── migrations/                       # 트랜잭션 SQL 마이그레이션 (숫자 ID, Enum, 요청 상태, 사용자 관계)
└── src/main/java/com/dropout
    ├── crawler/                      # CrawlerApplication, CrawlerManager (단독 실행)
    └── demo
        ├── config/WebSecurityConfig  # 세션 · CSRF · 역할
        └── domain
            ├── user/                 # 로그인, 현재 사용자, 시드 계정
            ├── brand/                # 브랜드 엔티티 · API
            ├── release/              # 릴리즈 API + 브랜드별 Crawler / Parser
            ├── follow/               # 브랜드 팔로우
            └── request/              # 브랜드 요청 · 관리자 검토
```

## 🔭 개선 방향

1. **범용 크롤러** — 브랜드가 늘수록 사이트별 크롤러가 많아지는 문제를 범용 크롤러로 해결
2. **생성 API 권한 강화** — 브랜드·릴리즈 생성 API를 현재 로그인 사용자에서 `ADMIN` 전용으로 제한
3. **브랜드 추가 자동화** — 요청이 승인되면 브랜드명·링크로 범용 크롤러가 바로 수집 (에이전트 활용 가능)
4. **드롭 시간 알림**, **사이트 내 Drop 일정 캘린더**
5. **도메인 확장** — 가구 브랜드, 음원 발매일 등 다른 "발매일을 기다리는" 영역

---

<div align="center">

**이범진** · 1인 프로젝트 (기획 · 백엔드 · 프론트엔드 · 크롤러)

</div>
