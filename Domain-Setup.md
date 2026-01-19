# Domain Setup / 도메인 설정

Ncloud Cloud Outbound Mailer를 통해 이메일을 발송하려면 발신 도메인을 등록하고 인증해야 합니다.

---

## 개요

도메인 인증은 다음 항목으로 구성됩니다:

| 항목 | 필수 여부 | 설명 |
|------|----------|------|
| 도메인 인증 토큰 | **필수** | 도메인 소유권 확인 |
| SPF 레코드 | **필수** | 발신 서버 인증 |
| DKIM 레코드 | 권장 | 이메일 위변조 방지 |
| DMARC 레코드 | 권장 | 인증 실패 처리 정책 |

---

## 1단계: 도메인 등록

1. [Ncloud 콘솔](https://console.ncloud.com/) 로그인
2. **Cloud Outbound Mailer > Domain Management** 이동
3. **"+ 도메인 등록"** 버튼 클릭
4. 도메인명 입력 (예: `example.com`)
5. 등록 완료

---

## 2단계: 도메인 인증 토큰

도메인 소유권을 확인하기 위한 TXT 레코드를 추가합니다.

### Ncloud 콘솔에서 토큰 확인

1. Domain Management에서 등록한 도메인 선택
2. **"인증 토큰"** 항목의 **"보기"** 클릭
3. 토큰 값 복사

### DNS 레코드 추가

| 설정 | 값 |
|------|-----|
| 호스트 | `@` (또는 도메인 루트) |
| 타입 | `TXT` |
| 값 | (복사한 인증 토큰) |
| TTL | 3600 (또는 기본값) |

### 인증 확인

1. DNS 레코드 추가 후 Ncloud 콘솔에서 **"새로 고침"** 클릭
2. 상태가 **"인증 완료"**로 변경되면 성공

> **참고**: DNS 전파에 최대 24-48시간이 소요될 수 있습니다.

---

## 3단계: SPF 레코드

SPF(Sender Policy Framework)는 Ncloud 서버가 도메인을 대신하여 이메일을 보낼 수 있도록 권한을 부여합니다.

### DNS 레코드 추가

| 설정 | 값 |
|------|-----|
| 호스트 | `@` |
| 타입 | `TXT` |
| 값 | `v=spf1 include:_spfblocka.ncloud.com ~all` |
| TTL | 3600 |

### 기존 SPF 레코드가 있는 경우

기존 SPF 레코드에 Ncloud를 추가합니다:

```
# 기존
v=spf1 include:_spf.google.com ~all

# 수정 후
v=spf1 include:_spf.google.com include:_spfblocka.ncloud.com ~all
```

### 활성화

Ncloud 콘솔에서 SPF 항목의 **"사용"** 버튼을 클릭하여 활성화합니다.

---

## 4단계: DKIM 레코드

DKIM(DomainKeys Identified Mail)은 이메일에 디지털 서명을 추가하여 위변조를 방지합니다.

### Ncloud 콘솔에서 DKIM 키 확인

1. Domain Management에서 도메인 선택
2. **"DKIM"** 항목의 **"보기"** 클릭
3. DKIM 공개키 값 복사

### DNS 레코드 추가

| 설정 | 값 |
|------|-----|
| 호스트 | `ncloud._domainkey` |
| 타입 | `TXT` |
| 값 | (복사한 DKIM 공개키) |
| TTL | 3600 |

### 활성화

Ncloud 콘솔에서 DKIM 항목의 **"사용"** 버튼을 클릭하여 활성화합니다.

---

## 5단계: DMARC 레코드 (권장)

DMARC(Domain-based Message Authentication, Reporting & Conformance)는 SPF/DKIM 인증 실패 시 이메일 처리 방법을 지정합니다.

### DNS 레코드 추가

| 설정 | 값 |
|------|-----|
| 호스트 | `_dmarc` |
| 타입 | `TXT` |
| 값 | `v=DMARC1; p=none; rua=mailto:dmarc@yourdomain.com` |
| TTL | 3600 |

### DMARC 정책 옵션

| 정책 | 설명 |
|------|------|
| `p=none` | 모니터링만 (시작 시 권장) |
| `p=quarantine` | 스팸함으로 이동 |
| `p=reject` | 거부 (가장 엄격) |

> **권장**: 처음에는 `p=none`으로 시작하여 모니터링 후 점진적으로 강화하세요.

---

## DNS 레코드 요약

| 타입 | 호스트 | 값 |
|------|--------|-----|
| TXT | `@` | (인증 토큰) |
| TXT | `@` | `v=spf1 include:_spfblocka.ncloud.com ~all` |
| TXT | `ncloud._domainkey` | (DKIM 공개키) |
| TXT | `_dmarc` | `v=DMARC1; p=none; rua=mailto:dmarc@yourdomain.com` |

---

## DNS 설정 예시 (주요 DNS 제공업체)

### Cloudflare

1. Cloudflare 대시보드 > DNS
2. "Add record" 클릭
3. Type: TXT, Name: @, Content: (값)

### AWS Route 53

1. Route 53 > Hosted zones > 도메인 선택
2. "Create record" 클릭
3. Record type: TXT, Record name: (호스트), Value: (값)

### 가비아

1. 가비아 DNS 관리
2. 레코드 추가 > TXT 선택
3. 호스트, 값 입력

---

## 문제 해결

### 인증이 완료되지 않는 경우

1. **DNS 전파 대기**: 최대 48시간까지 소요될 수 있습니다.
2. **레코드 확인**: `dig` 또는 온라인 DNS 조회 도구로 확인
   ```bash
   dig TXT yourdomain.com
   dig TXT ncloud._domainkey.yourdomain.com
   ```
3. **오타 확인**: 복사/붙여넣기 시 앞뒤 공백 제거

### SPF 레코드 충돌

도메인당 SPF 레코드는 하나만 허용됩니다. 여러 서비스를 사용하는 경우 하나의 레코드에 모두 포함하세요.

---

## 다음 단계

도메인 인증이 완료되면 [Configuration](Configuration) 페이지에서 플러그인을 설정하세요.
