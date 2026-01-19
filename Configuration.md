# Configuration / 설정 가이드

플러그인 설정 페이지에서 API 인증 정보와 발신자 정보를 구성합니다.

**경로**: WordPress 관리자 > **설정 > Ncloud Mailer**

---

## API 설정

### Ncloud 메일러 활성화

- **활성화**: Ncloud API를 통해 이메일을 발송합니다.
- **비활성화**: 기본 WordPress 이메일 방식(PHP mail)을 사용합니다.

> **참고**: API 설정이 완료되지 않은 상태에서 활성화하면 이메일 발송이 실패합니다.

### 리전 (Region)

Ncloud 서비스 리전을 선택합니다:

| 리전 | 코드 | API 엔드포인트 |
|------|------|----------------|
| 한국 | KR | `https://mail.apigw.ntruss.com` |
| 싱가포르 | SGN | `https://mail.apigw.ntruss.com` |
| 일본 | JPN | `https://mail.apigw.ntruss.com` |

> **팁**: 한국에서 사용하는 경우 **Korea (KR)**를 선택하세요.

### Access Key

Ncloud API Access Key를 입력합니다.

**발급 경로**: [Ncloud 콘솔](https://console.ncloud.com/) > 마이페이지 > 계정 관리 > 인증키 관리

### Secret Key

Ncloud API Secret Key를 입력합니다.

> **주의**: Secret Key는 안전하게 보관하세요. 노출 시 즉시 재발급 받으세요.

---

## 발신자 설정

### 발신자 이메일 주소 (Sender Email Address)

이메일의 "보낸 사람" 주소입니다.

**요구사항**:
- Ncloud 콘솔에서 **인증된 도메인**의 이메일 주소여야 합니다.
- 예: `noreply@yourdomain.com`, `info@yourdomain.com`

> **중요**: 인증되지 않은 도메인의 이메일 주소는 발송이 거부됩니다.

### 발신자 이름 (Sender Name)

이메일의 "보낸 사람" 이름입니다.

- 예: `My Website`, `고객센터`, `홍길동`
- 기본값: WordPress 사이트 이름

---

## 연결 테스트

### API 연결 테스트

"연결 테스트" 버튼을 클릭하여 API 인증 정보가 올바른지 확인합니다.

**성공 시**: "API 연결에 성공했습니다." 메시지 표시
**실패 시**: 오류 코드와 메시지 표시

### 테스트 이메일 발송

1. 테스트 이메일 주소 입력
2. "테스트 이메일 발송" 버튼 클릭
3. 수신함 확인

---

## 이메일 로그

최근 100개의 이메일 발송 기록을 확인할 수 있습니다.

| 컬럼 | 설명 |
|------|------|
| 시간 | 발송 시간 |
| 상태 | 성공/실패 |
| 수신자 | 받는 사람 이메일 |
| 제목 | 이메일 제목 |
| 상세 | Request ID 또는 오류 메시지 |

---

## 설정 예시

```
활성화: ✓ 체크
리전: Korea (KR)
Access Key: ABCDEFGHIJKLMNOP
Secret Key: ********************************
발신자 이메일: noreply@example.com
발신자 이름: My Website
```

---

## 다음 단계

도메인이 아직 인증되지 않았다면 [Domain Setup](Domain-Setup) 페이지를 참조하세요.
