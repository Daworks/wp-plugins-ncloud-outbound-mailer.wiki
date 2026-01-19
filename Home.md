# Ncloud Outbound Mailer for WordPress

[![WordPress Plugin](https://img.shields.io/badge/WordPress.org-Plugin-blue.svg)](https://wordpress.org/plugins/ncloud-outbound-mailer/)
[![License: GPL v2](https://img.shields.io/badge/License-GPL%20v2-blue.svg)](https://www.gnu.org/licenses/gpl-2.0)

Ncloud Cloud Outbound Mailer API를 통해 WordPress 이메일을 발송하는 플러그인입니다.

**Developed by [Design Arete](https://daworks.io)**

---

## 주요 기능

- WordPress 관리자 페이지에서 간편한 설정
- 다중 리전 지원 (한국, 싱가포르, 일본)
- HTML 및 일반 텍스트 이메일 지원
- CC/BCC 지원
- 최근 100개 이메일 발송 로그
- 연결 테스트 및 테스트 이메일 발송 기능
- 주요 플러그인과 호환 (Contact Form 7, WooCommerce 등)
- 한국어 지원

---

## 빠른 시작

### 1. 플러그인 설치
[Installation](Installation) 페이지를 참조하세요.

### 2. Ncloud 서비스 가입
[Ncloud Cloud Outbound Mailer](https://www.ncloud.com/product/applicationService/cloudOutboundMailer) 서비스에 가입합니다.

### 3. API 인증키 발급
[Ncloud 콘솔](https://console.ncloud.com/) > 마이페이지 > 계정 관리 > 인증키 관리에서 Access Key와 Secret Key를 발급받습니다.

### 4. 도메인 설정
[Domain Setup](Domain-Setup) 페이지를 참조하여 발신 도메인을 등록하고 인증합니다.

### 5. 플러그인 설정
WordPress 관리자 > **설정 > Ncloud Mailer**에서 API 인증키와 발신자 정보를 입력합니다.

### 6. 테스트
"연결 테스트" 버튼으로 API 연결을 확인하고, 테스트 이메일을 발송해봅니다.

---

## 문서 목차

| 페이지 | 설명 |
|--------|------|
| [Installation](Installation) | 설치 방법 |
| [Configuration](Configuration) | 설정 가이드 |
| [Domain Setup](Domain-Setup) | 도메인 인증 설정 |
| [Troubleshooting](Troubleshooting) | 문제 해결 |
| [Developer Guide](Developer-Guide) | 개발자 문서 |
| [Changelog](Changelog) | 변경 이력 |

---

## 요구 사항

- WordPress 5.6 이상
- PHP 7.4 이상
- Ncloud Cloud Outbound Mailer 서비스 가입
- Ncloud API Access Key 및 Secret Key

---

## 지원

- **GitHub Issues**: [버그 리포트 및 기능 요청](https://github.com/Daworks/wp-plugins-ncloud-outbound-mailer/issues)
- **WordPress.org**: [플러그인 페이지](https://wordpress.org/plugins/ncloud-outbound-mailer/)

---

## 라이선스

GPL v2 or later

Copyright (c) 2024 Design Arete. All rights reserved.
