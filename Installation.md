# Installation / 설치 방법

## WordPress.org에서 설치 (권장)

1. WordPress 관리자 > **플러그인 > 새로 추가**
2. "ncloud outbound mailer" 검색
3. **"지금 설치"** 클릭
4. **"활성화"** 클릭

---

## 수동 설치

### 방법 1: ZIP 파일 업로드

1. [GitHub Releases](https://github.com/Daworks/wp-plugins-ncloud-outbound-mailer/releases)에서 최신 ZIP 파일 다운로드
2. WordPress 관리자 > **플러그인 > 새로 추가 > 플러그인 업로드**
3. ZIP 파일 선택 후 **"지금 설치"** 클릭
4. **"활성화"** 클릭

### 방법 2: FTP 업로드

1. [GitHub Releases](https://github.com/Daworks/wp-plugins-ncloud-outbound-mailer/releases)에서 최신 ZIP 파일 다운로드
2. ZIP 파일 압축 해제
3. `ncloud-outbound-mailer` 폴더를 `/wp-content/plugins/` 디렉토리에 업로드
4. WordPress 관리자 > **플러그인**에서 "Ncloud Outbound Mailer" 활성화

---

## 설치 확인

설치가 완료되면:

1. WordPress 관리자 > **설정** 메뉴에 "Ncloud Mailer" 항목이 표시됩니다.
2. 클릭하여 설정 페이지로 이동합니다.

---

## 다음 단계

1. [Configuration](Configuration) - 플러그인 설정
2. [Domain Setup](Domain-Setup) - 발신 도메인 인증

---

## 시스템 요구사항

| 항목 | 최소 요구사항 |
|------|--------------|
| WordPress | 5.6 이상 |
| PHP | 7.4 이상 |
| PHP Extensions | cURL, JSON, OpenSSL |

### PHP 확장 모듈 확인

```php
<?php
// 필수 확장 모듈 확인
$required = ['curl', 'json', 'openssl'];
foreach ($required as $ext) {
    echo $ext . ': ' . (extension_loaded($ext) ? 'OK' : 'Missing') . "\n";
}
```

---

## 문제 해결

설치 중 문제가 발생하면 [Troubleshooting](Troubleshooting) 페이지를 참조하세요.
