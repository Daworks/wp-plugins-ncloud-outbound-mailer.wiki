# Changelog / 변경 이력

모든 주요 변경사항이 이 파일에 기록됩니다.

형식은 [Keep a Changelog](https://keepachangelog.com/ko/1.0.0/)를 따릅니다.

---

## [1.0.2] - 2025-01-20

### Changed / 변경
- MIT 라이선스로 변경

### Added / 추가
- LICENSE 파일 추가
- GitHub Wiki 문서 추가

---

## [1.0.1] - 2025-01-20

### Added / 추가
- 한국어(ko_KR) 번역 지원
- 국제화(i18n)를 위한 `load_plugin_textdomain` 추가
- POT 템플릿 파일의 번역 문자열 업데이트

### Changed / 변경
- 없음

### Fixed / 수정
- 없음

---

## [1.0.0] - 2024-12-01

### Added / 추가
- Ncloud Cloud Outbound Mailer API를 통한 이메일 발송
- WordPress 관리자 설정 페이지
- 다중 리전 지원 (한국, 싱가포르, 일본)
- HTML 및 일반 텍스트 이메일 지원
- CC/BCC 지원
- 이메일 발송 로그 (최근 100개)
- API 연결 테스트 기능
- 테스트 이메일 발송 기능
- 주요 WordPress 플러그인 호환성 (Contact Form 7, WooCommerce 등)

### 필터
- `ncloud_mailer_before_send` - 발송 전 메일 데이터 수정
- `ncloud_mailer_fallback_on_error` - 오류 시 기본 wp_mail 폴백
- `ncloud_mailer_enable_logging` - 로깅 활성화/비활성화

### 액션
- `ncloud_mailer_init` - 플러그인 초기화 완료 후
- `ncloud_mailer_after_send` - 이메일 발송 성공 후
- `ncloud_mailer_error` - 이메일 발송 오류 시

---

## 예정된 기능

- [ ] 이메일 템플릿 지원
- [ ] 대량 발송 최적화
- [ ] 발송 통계 대시보드
- [ ] 첨부 파일 지원 개선

---

## 버전 관리

이 프로젝트는 [Semantic Versioning](https://semver.org/lang/ko/)을 따릅니다.

- **MAJOR**: 호환되지 않는 API 변경
- **MINOR**: 하위 호환성을 유지하며 기능 추가
- **PATCH**: 하위 호환성을 유지하며 버그 수정

---

## 링크

- [GitHub Releases](https://github.com/Daworks/wp-plugins-ncloud-outbound-mailer/releases)
- [WordPress.org Plugin Page](https://wordpress.org/plugins/ncloud-outbound-mailer/)
