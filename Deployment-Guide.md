# 배포 가이드

## Docker 배포

### 1. 빌드

```bash
docker compose build
```

### 2. 실행

```bash
docker compose up -d
```

### 3. 로그 확인

```bash
docker compose logs -f
```

### 4. 재배포

```bash
docker compose build --no-cache
docker compose up -d --force-recreate
docker image prune -f
```

## Dockerfile 구조

```dockerfile
# 1단계: 의존성 설치
FROM node:22-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci

# 2단계: 빌드
FROM node:22-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

# 3단계: 실행
FROM node:22-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production

# 보안: non-root 유저
RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

# standalone 출력 복사
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public
COPY --from=builder /app/content ./content

# Contact 폼 메시지 저장 디렉토리
RUN mkdir -p data/messages
RUN chown -R nextjs:nodejs data

USER nextjs
EXPOSE 3100
CMD ["node", "server.js"]
```

## Nginx 설정

파일: `/etc/nginx/sites-available/krdn.kr`

```nginx
# HTTP -> HTTPS 리다이렉트
server {
    listen 80;
    server_name krdn.kr www.krdn.kr;
    return 301 https://$host$request_uri;
}

# HTTPS
server {
    listen 443 ssl http2;
    server_name krdn.kr www.krdn.kr;

    ssl_certificate /home/gon/.acme.sh/krdn.kr_ecc/fullchain.cer;
    ssl_certificate_key /home/gon/.acme.sh/krdn.kr_ecc/krdn.kr.key;

    location / {
        proxy_pass http://localhost:3100;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /_next/static {
        proxy_pass http://localhost:3100;
        add_header Cache-Control "public, max-age=31536000, immutable";
    }
}
```

## 명령어 요약

| 작업 | 명령어 |
|------|--------|
| 빌드 | `docker compose build` |
| 시작 | `docker compose up -d` |
| 중지 | `docker compose down` |
| 로그 | `docker compose logs -f` |
| 재시작 | `docker compose restart` |
| 상태 확인 | `docker ps` |
