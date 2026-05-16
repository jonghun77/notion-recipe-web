# Notion CMS 레시피 웹 — PRD

| 항목 | 내용 |
|------|------|
| 문서명 | Notion CMS 레시피 웹 MVP 제품 요구사항 정의서 |
| 버전 | v1.0.0 |
| 작성일 | 2026-05-16 |
| 상태 | Draft |

**한 줄 요약**: 노션에 레시피를 작성하면 웹사이트에 자동으로 반영되는 콘텐츠 관리 시스템

---

## 1. 프로젝트 개요

노션을 CMS(콘텐츠 관리 시스템)로 활용해 레시피를 작성하면, Next.js 웹사이트에 자동으로 반영되는 서비스입니다.

**핵심 흐름**:

```
작성자가 노션에 레시피 입력
        ↓
Notion API로 데이터 조회
        ↓
Next.js 웹사이트에 자동 반영
        ↓
방문자가 웹에서 레시피 확인
```

---

## 2. 주요 기능

### F-001: 레시피 목록 페이지

- 노션에 작성된 레시피 전체를 카드 형태로 나열
- 카테고리 필터 (한식, 양식, 일식, 중식, 디저트 등)
- 난이도 필터 (쉬움, 보통, 어려움)
- 조리 시간 기준 정렬
- 레시피 검색 (제목 기반)

### F-002: 레시피 상세 페이지

- 레시피 제목, 대표 이미지, 설명
- 재료 목록 (이름, 양, 단위)
- 단계별 조리 순서 (텍스트 + 선택적 이미지)
- 조리 시간, 난이도, 인분 수 표시
- 태그 표시 (예: `#채식`, `#밀프렙`, `#30분요리`)

### F-003: 노션 자동 연동

- 노션 데이터베이스 변경 시 웹에 자동 반영 (ISR, 60초 간격)
- 노션에서 `게시` 상태로 변경한 레시피만 웹에 노출
- 이미지는 노션에 첨부한 파일을 그대로 사용

### F-004: 정적 페이지 생성 (SEO 최적화)

- 각 레시피를 정적 HTML로 미리 생성 (SSG)
- `og:image`, `og:description` 등 소셜 메타태그 자동 생성
- 레시피별 고유 URL (`/recipes/[slug]`)

---

## 3. 기술 스택

| 분류 | 기술 | 선택 이유 |
|------|------|---------|
| **Framework** | Next.js 15.5.3 (App Router) | SSG + ISR 지원, 파일 기반 라우팅 |
| **Runtime** | React 19.1.0 + TypeScript 5 | 타입 안전성, 최신 리액트 기능 활용 |
| **Styling** | TailwindCSS v4 + shadcn/ui | 빠른 UI 개발, 일관된 디자인 시스템 |
| **CMS** | Notion API v1 | 익숙한 편집 환경, 무료, 이미지 호스팅 포함 |
| **배포** | Vercel | Next.js 최적화, 자동 ISR 지원 |
| **이미지 최적화** | Next.js Image (`next/image`) | Notion 이미지 자동 최적화 |

---

## 4. Notion 데이터베이스 구조

### 4.1 메인 데이터베이스: `Recipes`

노션 레시피 1개 = 데이터베이스 페이지 1개

| 필드명 | 타입 | 필수 | 설명 | 예시 |
|--------|------|------|------|------|
| `title` | Title | 필수 | 레시피 제목 | `된장찌개` |
| `slug` | Rich Text | 필수 | URL 경로 식별자 (영문, 하이픈만) | `doenjang-jjigae` |
| `status` | Select | 필수 | `Draft` / `Published` / `Archived` | `Published` |
| `category` | Select | 필수 | 음식 분류 | `한식` |
| `difficulty` | Select | 필수 | `쉬움` / `보통` / `어려움` | `보통` |
| `cook_time` | Number | 필수 | 총 조리 시간 (분 단위) | `30` |
| `servings` | Number | 필수 | 인분 수 | `2` |
| `description` | Rich Text | 필수 | 레시피 한 줄 설명 | `구수하고 깊은 맛의 된장찌개` |
| `thumbnail` | Files & Media | 필수 | 대표 이미지 (1장) | — |
| `tags` | Multi-select | 선택 | 태그 목록 | `#국물요리`, `#발효식품` |
| `published_at` | Date | 선택 | 웹 노출 날짜 | `2024-01-15` |
| `calories` | Number | 선택 | 1인분 칼로리 (kcal) | `320` |

### 4.2 레시피 본문 구조 (노션 페이지 본문)

레시피 상세 내용은 노션 페이지 본문에 아래 규칙으로 작성한다.

```
## 재료
- 두부: 1/2모 (150g)
- 된장: 2큰술
- 애호박: 1/2개
- 대파: 1대
- 물: 500ml

## 만드는 방법
1. 냄비에 물 500ml를 넣고 끓인다.
2. 된장 2큰술을 넣고 잘 풀어준다.
3. 두부와 애호박을 넣고 10분간 끓인다.
4. 대파를 넣고 불을 끈다.

## 팁
- 멸치 육수를 사용하면 더 깊은 맛을 낼 수 있다.
```

> Notion 페이지 본문을 `@notionhq/client`의 `blocks.children.list` API로 파싱한다.

### 4.3 카테고리 목록 (Select 옵션)

| 카테고리 | 설명 |
|---------|------|
| 한식 | 한국 전통 요리 |
| 양식 | 서양 요리 |
| 일식 | 일본 요리 |
| 중식 | 중국 요리 |
| 디저트 | 케이크, 쿠키, 음료 |
| 간식 | 분식, 야식 |

---

## 5. 화면 구성

### 5.1 전체 페이지 목록

| URL | 페이지명 | 렌더링 방식 |
|-----|---------|-----------|
| `/` | 홈 (레시피 목록) | ISR (60초) |
| `/recipes/[slug]` | 레시피 상세 | SSG + ISR |
| `/category/[name]` | 카테고리별 목록 | ISR (60초) |

### 5.2 홈 페이지 (`/`)

```
┌────────────────────────────────────────────────────────┐
│  [헤더] 로고 + 사이트명                                    │
├────────────────────────────────────────────────────────┤
│  [히어로] 최신 레시피 1개 - 대형 배너                        │
├────────────────────────────────────────────────────────┤
│  [필터 바]                                               │
│  전체 | 한식 | 양식 | 일식 | 중식 | 디저트                  │
│  난이도: 전체 | 쉬움 | 보통 | 어려움                        │
├────────────────────────────────────────────────────────┤
│  [레시피 카드 그리드] 3열 (데스크톱) / 2열 (태블릿) / 1열     │
│  ┌──────┐ ┌──────┐ ┌──────┐                            │
│  │ 이미지│ │ 이미지│ │ 이미지│                            │
│  │제목  │ │제목  │ │제목  │                            │
│  │카테고리│ │카테고리│ │카테고리│                          │
│  │⏱30분 │ │⏱45분 │ │⏱20분 │                            │
│  └──────┘ └──────┘ └──────┘                            │
├────────────────────────────────────────────────────────┤
│  [푸터] 저작권                                           │
└────────────────────────────────────────────────────────┘
```

**카드 1개에 표시되는 정보**:
- 대표 이미지 (16:9 비율)
- 레시피 제목
- 카테고리 배지
- 조리 시간 아이콘 + 분
- 난이도 아이콘

### 5.3 레시피 상세 페이지 (`/recipes/[slug]`)

```
┌────────────────────────────────────────────────────────┐
│  [헤더]                                                  │
├────────────────────────────────────────────────────────┤
│  [대표 이미지] - 전체 너비                                 │
├────────────────────────────────────────────────────────┤
│  [메타 정보]                                             │
│  제목 (h1) | 카테고리 | 태그 목록                          │
│  ⏱ 30분  👤 2인분  📊 보통  🔥 320kcal                   │
├────────────────────────────────────────────────────────┤
│  [설명] 한 줄 레시피 소개                                   │
├───────────────────────┬────────────────────────────────┤
│  [재료 목록]            │  [만드는 방법]                   │
│  • 두부 150g           │  1. 냄비에 물을 끓인다.           │
│  • 된장 2큰술           │  2. 된장을 넣고 풀어준다.         │
│  • 애호박 1/2개         │  3. 재료를 넣고 10분 끓인다.      │
│                        │  4. 대파를 넣고 불을 끈다.        │
├───────────────────────┴────────────────────────────────┤
│  [팁 섹션] (있을 경우)                                     │
│  💡 멸치 육수를 사용하면 더 깊은 맛을 낼 수 있다.            │
├────────────────────────────────────────────────────────┤
│  [연관 레시피] 같은 카테고리 3개                             │
└────────────────────────────────────────────────────────┘
```

### 5.4 반응형 브레이크포인트

| 화면 | 범위 | 카드 열 수 | 레이아웃 |
|------|------|---------|---------|
| 모바일 | ~767px | 1열 | 재료/방법 세로 스택 |
| 태블릿 | 768px~1023px | 2열 | 재료/방법 세로 스택 |
| 데스크톱 | 1024px~ | 3열 | 재료/방법 좌우 2열 |

---

## 6. MVP 범위

### 포함 (Must Have)

| 기능 | 설명 |
|------|------|
| 레시피 목록 | 카드 그리드, 카테고리 필터 |
| 레시피 상세 | 재료, 조리 순서, 메타 정보 |
| 노션 자동 연동 | ISR 60초, `Published` 상태만 노출 |
| 반응형 디자인 | 모바일 / 태블릿 / 데스크톱 |
| SEO 기본 | 페이지별 title, description, og 태그 |

### 제외 (Out of Scope — MVP)

| 기능 | 이유 |
|------|------|
| 회원가입 / 로그인 | 콘텐츠 소비 위주 서비스, MVP에 불필요 |
| 즐겨찾기 / 북마크 | 로그인 선행 필요 |
| 댓글 / 평점 | 별도 DB 필요 |
| 레시피 검색 | 목록 필터로 MVP 대체 |
| 다국어 지원 | 한국어만 지원 |
| 이미지 업로드 UI | 노션에서 직접 업로드 |

---

## 7. 기술 아키텍처

### 7.1 폴더 구조

```
src/
├── app/
│   ├── page.tsx                    # 홈 (레시피 목록)
│   ├── recipes/
│   │   └── [slug]/
│   │       ├── page.tsx            # 레시피 상세
│   │       └── loading.tsx         # 스켈레톤 UI
│   └── category/
│       └── [name]/
│           └── page.tsx            # 카테고리별 목록
├── components/
│   ├── recipe/
│   │   ├── recipe-card.tsx         # 목록 카드
│   │   ├── recipe-grid.tsx         # 카드 그리드
│   │   ├── recipe-header.tsx       # 상세 상단 정보
│   │   ├── recipe-ingredients.tsx  # 재료 목록
│   │   ├── recipe-steps.tsx        # 조리 순서
│   │   └── category-filter.tsx     # 카테고리 필터 바
│   └── layout/
│       ├── header.tsx
│       └── footer.tsx
└── lib/
    ├── notion/
    │   ├── client.ts               # Notion API 클라이언트
    │   ├── recipes.ts              # 레시피 조회 함수
    │   └── blocks.ts               # 본문 블록 파싱
    └── types/
        └── recipe.ts               # TypeScript 타입 정의
```

### 7.2 데이터 흐름

```mermaid
sequenceDiagram
    participant V as Vercel (빌드/ISR)
    participant N as Notion API
    participant B as 방문자 브라우저

    Note over V,N: 빌드 시 또는 ISR 재생성 시
    V->>N: POST /databases/{id}/query (Published 필터)
    N-->>V: 레시피 목록 JSON
    V->>N: GET /blocks/{page_id}/children (본문 파싱)
    N-->>V: 블록 JSON
    V->>V: HTML 정적 생성

    Note over B,V: 방문자 접속 시
    B->>V: GET /recipes/doenjang-jjigae
    V-->>B: 캐시된 HTML 즉시 응답 (< 100ms)
```

### 7.3 환경 변수

| 변수명 | 설명 | 필수 |
|--------|------|------|
| `NOTION_API_KEY` | Notion Integration Secret Key | 필수 |
| `NOTION_RECIPES_DATABASE_ID` | Recipes 데이터베이스 ID | 필수 |

### 7.4 TypeScript 타입 정의

```typescript
// lib/types/recipe.ts

type RecipeStatus = 'Draft' | 'Published' | 'Archived'
type RecipeCategory = '한식' | '양식' | '일식' | '중식' | '디저트' | '간식'
type RecipeDifficulty = '쉬움' | '보통' | '어려움'

interface RecipeIngredient {
  readonly name: string
  readonly amount: string   // 예: "150g", "2큰술"
}

interface RecipeStep {
  readonly order: number
  readonly description: string
  readonly imageUrl?: string
}

interface Recipe {
  readonly id: string                   // 노션 페이지 ID
  readonly slug: string                 // URL 식별자
  readonly title: string
  readonly description: string
  readonly category: RecipeCategory
  readonly difficulty: RecipeDifficulty
  readonly cookTime: number             // 분 단위
  readonly servings: number             // 인분
  readonly calories?: number            // kcal, 선택
  readonly tags: readonly string[]
  readonly thumbnailUrl: string
  readonly ingredients: readonly RecipeIngredient[]
  readonly steps: readonly RecipeStep[]
  readonly tips: readonly string[]
  readonly publishedAt: string          // ISO 8601
  readonly status: RecipeStatus
}

// 목록에서 사용하는 요약 타입 (상세 내용 제외)
type RecipeSummary = Pick<
  Recipe,
  'id' | 'slug' | 'title' | 'description' | 'category' |
  'difficulty' | 'cookTime' | 'servings' | 'tags' |
  'thumbnailUrl' | 'publishedAt'
>
```

---

## 8. 비기능 요구사항

| 항목 | 요구사항 | 측정 방법 |
|------|---------|---------|
| 초기 로딩 속도 | LCP 2.5초 이내 | Lighthouse 모바일 기준 |
| 이미지 최적화 | WebP 자동 변환, lazy loading | `next/image` 기본 설정 |
| SEO | 레시피별 고유 title + description + og:image | 소셜 공유 미리보기 테스트 |
| 노션 반영 지연 | 최대 60초 (ISR 주기) | 노션 수정 후 새로고침 확인 |
| 브라우저 지원 | Chrome, Safari, Edge 최신 버전 | 수동 테스트 |

---

## 9. 개발 마일스톤

| Phase | 작업 내용 | 완료 기준 | 예상 소요 |
|-------|---------|---------|---------|
| **Phase 1** | Notion API 연동 + 타입 정의 | `fetchRecipes()` 호출 시 `RecipeSummary[]` 반환 확인 | 1일 |
| **Phase 2** | 레시피 목록 페이지 | `/` 접속 시 카드 그리드 렌더링 + 카테고리 필터 동작 | 2일 |
| **Phase 3** | 레시피 상세 페이지 | `/recipes/[slug]` 에서 재료/조리순서 정상 표시 | 1일 |
| **Phase 4** | SEO + 배포 | Vercel 배포 후 og:image 소셜 공유 확인 | 1일 |

---

## 10. 향후 기능 (Post-MVP)

| 우선순위 | 기능 | 이유 |
|---------|------|------|
| 높음 | 레시피 검색 | 레시피 수 증가 시 필터만으로 탐색 어려움 |
| 높음 | 즐겨찾기 (로컬스토리지) | 로그인 없이 구현 가능 |
| 중간 | 조리 타이머 | 상세 페이지에서 인터랙티브 경험 향상 |
| 중간 | 재료 인분 수 조절 | 수량 자동 계산 |
| 낮음 | 회원가입 + 댓글 | 커뮤니티 기능 확장 |
| 낮음 | 영문 지원 | 해외 사용자 확장 |
