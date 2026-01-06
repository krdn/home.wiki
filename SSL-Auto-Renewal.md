# SSL 자동 갱신

## 인증서 정보

| 항목 | 값 |
|------|-----|
| 도메인 | krdn.kr, www.krdn.kr |
| 발급기관 | Let's Encrypt |
| 인증서 타입 | ECC (ec-256) |
| 발급일 | 2026-01-06 |
| 만료일 | 2026-04-06 |
| 갱신 예정일 | 2026-02-04 (만료 60일 전) |

## 인증서 파일 위치

```
~/.acme.sh/krdn.kr_ecc/
├── ca.cer
├── fullchain.cer      # Nginx에서 사용
├── krdn.kr.cer
├── krdn.kr.conf       # acme.sh 설정
├── krdn.kr.csr
├── krdn.kr.csr.conf
└── krdn.kr.key        # 개인키 (Nginx에서 사용)
```

## 자동 갱신 설정

### Cron Job

```bash
# crontab -l
23 13 * * * "/home/gon/.acme.sh"/acme.sh --cron --home "/home/gon/.acme.sh" > /dev/null
```

- 매일 13:23에 실행
- 만료 60일 전에 자동 갱신

### Reload Hook

```bash
# 갱신 후 자동으로 Nginx reload
~/.acme.sh/acme.sh --install-cert -d krdn.kr -d www.krdn.kr \
  --key-file ~/.acme.sh/krdn.kr_ecc/krdn.kr.key \
  --fullchain-file ~/.acme.sh/krdn.kr_ecc/fullchain.cer \
  --reloadcmd "sudo systemctl reload nginx"
```

### Sudoers 설정

```bash
# /etc/sudoers.d/acme-nginx
gon ALL=(ALL) NOPASSWD: /usr/bin/systemctl reload nginx
```

## 수동 갱신

```bash
# 갱신 테스트 (dry-run)
~/.acme.sh/acme.sh --cron --home ~/.acme.sh

# 강제 갱신
~/.acme.sh/acme.sh --renew -d krdn.kr --force

# 인증서 목록 확인
~/.acme.sh/acme.sh --list
```

## 갱신 프로세스

```
1. Cron이 매일 13:23에 acme.sh --cron 실행
2. acme.sh가 인증서 만료 60일 전인지 확인
3. 갱신 필요시 Let's Encrypt에서 새 인증서 발급 (DNS-01)
4. 새 인증서 설치 후 sudo systemctl reload nginx 실행
5. Nginx가 새 인증서로 HTTPS 서비스 계속
```

## 인증서 확인

```bash
# 만료일 확인
echo | openssl s_client -connect krdn.kr:443 -servername krdn.kr 2>/dev/null | \
  openssl x509 -noout -dates

# 인증서 상세 정보
echo | openssl s_client -connect krdn.kr:443 -servername krdn.kr 2>/dev/null | \
  openssl x509 -noout -text
```

## 트러블슈팅

### 갱신 실패 시

1. 로그 확인: `~/.acme.sh/acme.sh.log`
2. DNS TXT 레코드 확인 (DNS-01 방식)
3. 수동 갱신 시도: `--force` 옵션 사용

### Nginx reload 실패 시

1. sudoers 설정 확인
2. Nginx 설정 테스트: `sudo nginx -t`
3. 수동 reload: `sudo systemctl reload nginx`

## 관련 이슈

- [#6 SSL 자동 갱신 설정](https://github.com/krdn/home/issues/6)
