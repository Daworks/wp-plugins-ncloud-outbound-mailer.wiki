# Developer Guide / 개발자 가이드

Ncloud Outbound Mailer 플러그인을 확장하거나 커스터마이징하기 위한 개발자 문서입니다.

---

## 아키텍처

```
ncloud-outbound-mailer/
├── ncloud-outbound-mailer.php   # 메인 플러그인 파일
├── includes/
│   ├── API/
│   │   ├── class-client.php     # Ncloud API 클라이언트
│   │   └── class-signature.php  # HMAC-SHA256 서명 생성
│   ├── Admin/
│   │   └── class-settings.php   # 관리자 설정 페이지
│   └── class-mail-handler.php   # wp_mail 대체 핸들러
├── admin/
│   ├── css/admin.css            # 관리자 스타일
│   └── js/admin.js              # 관리자 스크립트
└── languages/                    # 번역 파일
```

---

## 필터 (Filters)

### ncloud_mailer_before_send

이메일 발송 전 데이터를 수정합니다.

```php
add_filter( 'ncloud_mailer_before_send', function( $body, $mail_data ) {
    // $body: API로 전송될 배열
    // $mail_data: 원본 메일 데이터

    // 예: 모든 이메일에 BCC 추가
    $body['recipients'][] = [
        'address' => 'archive@example.com',
        'name'    => 'Archive',
        'type'    => 'B', // BCC
    ];

    return $body;
}, 10, 2 );
```

**$body 구조:**

```php
[
    'senderAddress' => 'sender@example.com',
    'senderName'    => 'Sender Name',
    'title'         => 'Email Subject',
    'body'          => '<html>...</html>',
    'recipients'    => [
        [
            'address' => 'to@example.com',
            'name'    => 'Recipient Name',
            'type'    => 'R', // R=To, C=CC, B=BCC
        ],
    ],
]
```

---

### ncloud_mailer_fallback_on_error

API 오류 시 기본 PHP mail 함수로 폴백합니다.

```php
// 항상 폴백 활성화
add_filter( 'ncloud_mailer_fallback_on_error', '__return_true' );

// 조건부 폴백
add_filter( 'ncloud_mailer_fallback_on_error', function( $fallback, $error ) {
    // 특정 오류 코드에서만 폴백
    if ( $error['code'] === 'RATE_LIMIT_EXCEEDED' ) {
        return true;
    }
    return false;
}, 10, 2 );
```

---

### ncloud_mailer_enable_logging

이메일 로깅을 제어합니다.

```php
// 로깅 비활성화
add_filter( 'ncloud_mailer_enable_logging', '__return_false' );

// 조건부 로깅
add_filter( 'ncloud_mailer_enable_logging', function( $enabled ) {
    // 관리자만 로깅
    return current_user_can( 'manage_options' );
} );
```

---

## 액션 (Actions)

### ncloud_mailer_init

플러그인 초기화 완료 후 실행됩니다.

```php
add_action( 'ncloud_mailer_init', function( $plugin ) {
    // 플러그인 인스턴스에 접근
    $api_client = $plugin->get_api_client();
    $mail_handler = $plugin->get_mail_handler();
} );
```

---

### ncloud_mailer_after_send

이메일 발송 성공 후 실행됩니다.

```php
add_action( 'ncloud_mailer_after_send', function( $response, $mail_data ) {
    // $response: API 응답
    // $mail_data: 발송된 메일 데이터

    // 예: 외부 서비스에 알림
    wp_remote_post( 'https://webhook.example.com', [
        'body' => json_encode( [
            'event'     => 'email_sent',
            'to'        => $mail_data['to'],
            'subject'   => $mail_data['subject'],
            'requestId' => $response['requestId'],
        ] ),
    ] );
}, 10, 2 );
```

---

### ncloud_mailer_error

이메일 발송 오류 시 실행됩니다.

```php
add_action( 'ncloud_mailer_error', function( $error, $mail_data ) {
    // $error: 오류 정보 ['code' => '...', 'message' => '...']
    // $mail_data: 실패한 메일 데이터

    // 예: 오류 로깅
    error_log( sprintf(
        '[Ncloud Mailer] Failed to send email to %s: %s',
        implode( ', ', (array) $mail_data['to'] ),
        $error['message']
    ) );

    // 예: 관리자에게 알림
    if ( $error['code'] === 'AUTHENTICATION_FAILED' ) {
        wp_mail(
            get_option( 'admin_email' ),
            'Ncloud Mailer: Authentication Error',
            'API 인증에 실패했습니다. 설정을 확인해주세요.'
        );
    }
}, 10, 2 );
```

---

## 이메일 로그 접근

### 로그 조회

```php
$logs = get_transient( 'ncloud_mailer_logs' );

if ( $logs ) {
    foreach ( $logs as $log ) {
        echo sprintf(
            "%s - %s - %s - %s\n",
            $log['time'],
            $log['status'],
            implode( ', ', $log['to'] ),
            $log['subject']
        );
    }
}
```

### 로그 구조

```php
[
    'time'       => '2024-01-15 10:30:00',  // 발송 시간
    'status'     => 'success',              // success 또는 error
    'to'         => ['user@example.com'],   // 수신자 목록
    'subject'    => 'Email Subject',        // 이메일 제목
    'request_id' => 'abc123...',            // 성공 시 Request ID
    'code'       => 'ERROR_CODE',           // 실패 시 오류 코드
    'message'    => 'Error message',        // 실패 시 오류 메시지
]
```

### 로그 삭제

```php
delete_transient( 'ncloud_mailer_logs' );
```

---

## API 클라이언트 직접 사용

```php
// 플러그인 인스턴스 가져오기
$plugin = \NcloudMailer\ncloud_mailer();
$client = $plugin->get_api_client();

// 연결 테스트
$result = $client->test_connection();
if ( $result['success'] ) {
    echo 'API 연결 성공';
} else {
    echo 'API 연결 실패: ' . $result['message'];
}

// 직접 이메일 발송
$response = $client->send_mail( [
    'to'      => 'user@example.com',
    'subject' => 'Test Email',
    'body'    => '<h1>Hello</h1><p>This is a test.</p>',
    'headers' => [],
] );
```

---

## 서명 생성

Ncloud API는 HMAC-SHA256 서명이 필요합니다.

```php
use NcloudMailer\API\Signature;

$signature = new Signature( $access_key, $secret_key );

$headers = $signature->generate_headers(
    'POST',
    '/api/v1/mails',
    $timestamp
);

// 결과:
// [
//     'x-ncp-apigw-timestamp' => '1234567890000',
//     'x-ncp-iam-access-key'  => 'ACCESS_KEY',
//     'x-ncp-apigw-signature-v2' => 'SIGNATURE',
// ]
```

---

## 테스트

### PHPUnit 테스트 실행

```bash
cd /path/to/plugin
./vendor/bin/phpunit
```

### 특정 테스트 실행

```bash
./vendor/bin/phpunit --filter SignatureTest
```

### 커버리지 리포트

```bash
./vendor/bin/phpunit --coverage-html coverage/
```

---

## 기여하기

1. [GitHub 저장소](https://github.com/Daworks/wp-plugins-ncloud-outbound-mailer) Fork
2. Feature 브랜치 생성: `git checkout -b feature/my-feature`
3. 변경사항 커밋: `git commit -m 'Add my feature'`
4. 브랜치 푸시: `git push origin feature/my-feature`
5. Pull Request 생성

### 코딩 표준

- [WordPress Coding Standards](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/) 준수
- PHP 7.4+ 호환성 유지
- DocBlock 주석 작성
