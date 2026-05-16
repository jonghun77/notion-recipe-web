# Notion Recipe Web

노션에 레시피를 작성하면 웹사이트에 자동으로 반영되는 콘텐츠 관리 시스템입니다.

## 주요 기능

- **노션 CMS 연동**: 노션 데이터베이스를 CMS로 활용, 레시피 작성 즉시 웹 반영
- **레시피 목록**: 카테고리·난이도 필터가 있는 카드 그리드
- **레시피 상세**: 재료 목록, 단계별 조리 순서, 팁 섹션
- **자동 최신화**: ISR(증분 정적 재생성)으로 노션 수정 후 최대 60초 내 반영
- **SEO 최적화**: 레시피별 og 태그 자동 생성

## 기술 스택

| 분류 | 기술 |
|------|------|
| Framework | Next.js 15.5.3 (App Router) |
| Runtime | React 19.1.0 + TypeScript 5 |
| Styling | TailwindCSS v4 + shadcn/ui |
| CMS | Notion API v1 |
| 배포 | Vercel |

## 시작하기

### 1. 저장소 클론

```bash
git clone https://github.com/jonghun77/notion-recipe-web.git
cd notion-recipe-web
```

### 2. 의존성 설치

```bash
npm install
```

### 3. 환경 변수 설정

`.env.local` 파일을 생성하고 아래 값을 입력합니다.

```bash
NOTION_API_KEY=your_notion_integration_secret
NOTION_RECIPES_DATABASE_ID=your_database_id
```

> **노션 설정 방법**: [Notion Integration 생성 가이드](https://developers.notion.com/docs/create-a-notion-integration)

### 4. 개발 서버 실행

```bash
npm run dev
```

브라우저에서 [http://localhost:3000](http://localhost:3000)을 열어 확인합니다.

## 노션 데이터베이스 구조

`docs/PRD.md` 문서의 **섹션 4. Notion 데이터베이스 구조**를 참고하세요.

레시피 데이터베이스에 필요한 필드 목록:

| 필드명 | 타입 | 필수 |
|--------|------|------|
| `title` | Title | 필수 |
| `slug` | Rich Text | 필수 |
| `status` | Select (`Published` / `Draft`) | 필수 |
| `category` | Select | 필수 |
| `difficulty` | Select | 필수 |
| `cook_time` | Number (분) | 필수 |
| `servings` | Number (인분) | 필수 |
| `description` | Rich Text | 필수 |
| `thumbnail` | Files & Media | 필수 |
| `tags` | Multi-select | 선택 |

## 주요 명령어

```bash
npm run dev        # 개발 서버 실행 (Turbopack)
npm run build      # 프로덕션 빌드
npm run check-all  # 린트 + 타입 검사 통합 실행
```

## 프로젝트 문서

- [`docs/PRD.md`](docs/PRD.md) — 제품 요구사항 정의서
- [`docs/PRD_PROMPT.md`](docs/PRD_PROMPT.md) — PRD 생성 메타 프롬프트
- [`docs/guides/`](docs/guides/) — 개발 가이드 모음
- [`CLAUDE.md`](CLAUDE.md) — Claude Code 개발 지침

## 라이선스

MIT
