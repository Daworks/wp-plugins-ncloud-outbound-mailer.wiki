# Troubleshooting / 문제 해결

자주 발생하는 문제와 해결 방법입니다.

---

## 연결 오류

### "API credentials are not configured"

**원인**: Access Key 또는 Secret Key가 입력되지 않았습니다.

**해결**:
1. **설정 > Ncloud Mailer** 이동
2. Access Key와 Secret Key 입력
3. "설정 저장" 클릭

---

### "API connection failed"

**원인**: API 인증 정보가 올바르지 않거나 네트워크 문제입니다.

**해결**:
1. Access Key와 Secret Key가 정확한지 확인
2. [Ncloud 콘솔](https://console.ncloud.com/)에서 인증키 상태 확인
3. 서버의 외부 네트워크 연결 확인
4. 방화벽에서 `mail.apigw.ntruss.com` 허용 확인

---

## 이메일 발송 오류

### "Sender address is not verified"

**원인**: 발신자 이메일 주소의 도메인이 인증되지 않았습니다.

**해결**:
1. [Domain Setup](Domain-Setup) 페이지를 참조하여 도메인 인증
2. 발신자 이메일 주소가 인증된 도메인인지 확인
3. 예: `noreply@example.com` → `example.com` 도메인 인증 필요

---

### "Invalid sender address"

**원인**: 발신자 이메일 주소 형식이 올바르지 않습니다.

**해결**:
1. 유효한 이메일 주소 형식인지 확인
2. 특수문자나 공백이 포함되지 않았는지 확인
3. 예: `user@example.com` (O), `user @example.com` (X)

---

### "Rate limit exceeded"

**원인**: API 요청 한도를 초과했습니다.

**해결**:
1. 잠시 후 다시 시도
2. 대량 발송 시 발송 간격 조절
3. Ncloud 콘솔에서 요청 한도 확인

---

## 이메일이 수신되지 않음

### 스팸함 확인

1. 수신자의 스팸/정크 메일함 확인
2. 발신자를 연락처에 추가하도록 안내

### 도메인 인증 확인

1. SPF 레코드가 올바르게 설정되었는지 확인
2. DKIM이 활성화되었는지 확인
3. DMARC 정책이 `reject`가 아닌지 확인

### 발송 로그 확인

1. **설정 > Ncloud Mailer** 하단의 "최근 이메일 로그" 확인
2. 상태가 "발송 완료"인지 확인
3. 오류가 있다면 상세 메시지 확인

---

## 플러그인 충돌

### 다른 SMTP 플러그인과 충돌

**증상**: 이메일이 중복 발송되거나 발송되지 않음

**해결**:
1. 다른 SMTP/메일 플러그인 비활성화:
   - WP Mail SMTP
   - Easy WP SMTP
   - Post SMTP
   - 기타 메일 관련 플러그인
2. Ncloud Outbound Mailer만 사용

### wp_mail 함수 충돌

**증상**: "Cannot redeclare wp_mail()" 오류

**해결**:
1. `wp_mail`을 재정의하는 다른 플러그인/테마 코드 확인
2. 해당 코드 제거 또는 비활성화

---

## 디버깅

### WordPress 디버그 모드 활성화

`wp-config.php`에 다음 코드 추가:

```php
define( 'WP_DEBUG', true );
define( 'WP_DEBUG_LOG', true );
define( 'WP_DEBUG_DISPLAY', false );
```

### 로그 확인

```bash
tail -f wp-content/debug.log | grep "Ncloud Mailer"
```

### 로그 형식

```
[Ncloud Mailer Error] {code}: {message} (To: {recipients}, Subject: {subject})
```

---

## API 응답 코드

| 코드 | 설명 | 해결 방법 |
|------|------|----------|
| 200 | 성공 | - |
| 400 | 잘못된 요청 | 요청 파라미터 확인 |
| 401 | 인증 실패 | Access Key/Secret Key 확인 |
| 403 | 권한 없음 | 도메인 인증 확인 |
| 429 | 요청 한도 초과 | 잠시 후 재시도 |
| 500 | 서버 오류 | Ncloud 상태 확인 |

---

## 추가 지원

문제가 해결되지 않으면:

1. **GitHub Issues**: [이슈 등록](https://github.com/Daworks/wp-plugins-ncloud-outbound-mailer/issues)
2. **WordPress.org 포럼**: [지원 요청](https://wordpress.org/support/plugin/ncloud-outbound-mailer/)

이슈 등록 시 다음 정보를 포함해주세요:
- WordPress 버전
- PHP 버전
- 플러그인 버전
- 오류 메시지 전문
- 재현 단계
