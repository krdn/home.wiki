# 프로젝트 구조

## 디렉토리 구조

```
home/
├── src/
│   ├── app/
│   │   ├── layout.tsx          # 전역 레이아웃 + 메타데이터
│   │   ├── page.tsx            # 메인 페이지
│   │   ├── about/page.tsx      # About 페이지
│   │   ├── docs/page.tsx       # Documentation 페이지
│   │   ├── blog/
│   │   │   ├── page.tsx        # 블로그 목록
│   │   │   └── [slug]/page.tsx # 블로그 상세
│   │   ├── api/
│   │   │   └── contact/route.ts # Contact API
│   │   ├── sitemap.ts          # sitemap.xml 생성
│   │   └── robots.ts           # robots.txt 생성
│   ├── components/
│   │   ├── Header.tsx
│   │   ├── Footer.tsx
│   │   ├── Hero.tsx
│   │   ├── Services.tsx
│   │   ├── TechStack.tsx
│   │   ├── Portfolio.tsx
│   │   ├── Team.tsx
│   │   ├── Blog.tsx
│   │   ├── Contact.tsx
│   │   └── ui/                 # shadcn/ui 컴포넌트
│   └── lib/
│       └── blog.ts             # 블로그 유틸리티
├── content/
│   └── blog/                   # MDX 블로그 글
├── public/                     # 정적 파일
├── Dockerfile                  # Docker 빌드
├── docker-compose.yml          # Docker Compose
└── next.config.ts              # Next.js 설정
```

## 주요 파일 설명

### `src/app/layout.tsx`
- 전역 메타데이터 (OG 태그, Twitter Card)
- 폰트 설정 (Geist Sans, Geist Mono)
- 다크 모드 기본 설정

### `src/lib/blog.ts`
- MDX 파일 파싱
- 읽기 시간 계산
- 날짜별 정렬

### `src/app/api/contact/route.ts`
- POST: 메시지 저장 (파일 기반)
- 입력 검증 및 XSS 방지
- `data/messages/` 디렉토리에 JSON 저장

## 기술 스택

| 분류 | 기술 |
|------|------|
| Framework | Next.js 16.1.1 (App Router) |
| Language | TypeScript |
| Styling | Tailwind CSS 4.0 |
| UI | shadcn/ui |
| Blog | MDX (gray-matter, reading-time) |
| Container | Docker (multi-stage build) |
| Web Server | Nginx (reverse proxy) |
