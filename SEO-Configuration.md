# SEO 설정

## 메타데이터 구조

### 전역 메타데이터 (`layout.tsx`)

```typescript
export const metadata: Metadata = {
  metadataBase: new URL("https://krdn.kr"),
  title: {
    default: "KRDN - AI로 자동화를 혁신하다",
    template: "%s | KRDN",
  },
  description: "AI Agent, AI Orchestrator, 워크플로우 자동화 솔루션...",
  keywords: ["AI Agent", "AI Orchestrator", "자동화", ...],
  openGraph: {
    title: "KRDN - AI로 자동화를 혁신하다",
    description: "...",
    url: "https://krdn.kr",
    siteName: "KRDN",
    locale: "ko_KR",
    type: "website",
    images: [{ url: "/og-image.png", width: 1200, height: 630 }],
  },
  twitter: {
    card: "summary_large_image",
    title: "KRDN - AI로 자동화를 혁신하다",
    description: "...",
    images: ["/og-image.png"],
  },
  robots: {
    index: true,
    follow: true,
    googleBot: { ... },
  },
};
```

## sitemap.xml

파일: `src/app/sitemap.ts`

```typescript
import { MetadataRoute } from "next";
import { getAllPosts } from "@/lib/blog";

export default function sitemap(): MetadataRoute.Sitemap {
  const baseUrl = "https://krdn.kr";

  // 정적 페이지
  const staticPages = [
    { url: baseUrl, changeFrequency: "weekly", priority: 1 },
    { url: `${baseUrl}/about`, changeFrequency: "monthly", priority: 0.8 },
    { url: `${baseUrl}/docs`, changeFrequency: "weekly", priority: 0.8 },
    { url: `${baseUrl}/blog`, changeFrequency: "weekly", priority: 0.9 },
  ];

  // 블로그 포스트 (동적)
  const posts = getAllPosts();
  const blogPages = posts.map((post) => ({
    url: `${baseUrl}/blog/${post.slug}`,
    lastModified: new Date(post.date),
    changeFrequency: "monthly",
    priority: 0.7,
  }));

  return [...staticPages, ...blogPages];
}
```

## robots.txt

파일: `src/app/robots.ts`

```typescript
import { MetadataRoute } from "next";

export default function robots(): MetadataRoute.Robots {
  return {
    rules: [
      {
        userAgent: "*",
        allow: "/",
        disallow: ["/api/", "/data/"],
      },
    ],
    sitemap: "https://krdn.kr/sitemap.xml",
    host: "https://krdn.kr",
  };
}
```

## 페이지별 메타데이터

### About 페이지

```typescript
export const metadata: Metadata = {
  title: "About",  // -> "About | KRDN"
  description: "KRDN은 AI Agent와 워크플로우 자동화를 통해...",
  openGraph: {
    title: "About KRDN",
    url: "https://krdn.kr/about",
  },
  alternates: {
    canonical: "https://krdn.kr/about",
  },
};
```

### 블로그 포스트 (동적)

```typescript
export async function generateMetadata({ params }) {
  const post = getPostBySlug(params.slug);

  return {
    title: post.title,
    description: post.description,
    openGraph: {
      title: post.title,
      type: "article",
      publishedTime: post.date,
      authors: ["KRDN"],
    },
  };
}
```

## 확인 URL

| 파일 | URL |
|------|-----|
| sitemap.xml | https://krdn.kr/sitemap.xml |
| robots.txt | https://krdn.kr/robots.txt |

## 관련 이슈

- [#5 SEO 메타데이터 추가](https://github.com/krdn/home/issues/5)
