# 안녕하세요, 이병현입니다.

**문제를 재현해 원인을 좁히고, 수정한 내용이 실제로 동작하는지 확인하는 개발자입니다.**

사용자가 겪는 현상에서 출발해 화면과 API, 데이터의 흐름을 따라 원인을 찾습니다. iOS와 Android, 서버와 웹을 직접 다루며 문제를 해결하고, 테스트와 자동화로 같은 문제의 재발을 줄입니다.

## 해결해 온 문제

랭킹마라톤의 앱과 서버, 웹 및 운영 도구를 개발하며 다음 문제들을 다뤘습니다.

- **러닝 기록의 신뢰성**: GPS 지연과 네트워크 단절에 대비해 기록 저장과 재전송을 구현하고, 서버의 구간별 페이스 분석과 캐시를 보완했습니다.
- **플랫폼과 상태의 불일치**: iOS와 Android의 멤버십 상태와 화면 흐름을 맞추고, 소셜 반응과 알림의 중복 방지, 재시도와 삭제 처리를 구현했습니다.
- **반복되는 운영 작업**: React로 공식 게시물과 예약 메일 관리 화면을 개발하고, Next.js로 땅문서 조회와 인쇄 기능을 구현했습니다.
- **사용자 이탈 구간 파악**: 가입과 멤버십 이벤트 수집, BigQuery와 SQL 집계, 운영 대시보드를 연결해 이탈 구간을 확인할 수 있게 했습니다.
- **배포 환경에서만 드러나는 오류**: TestFlight의 이미지 누락 원인을 파일명 정규화 차이에서 찾고, Xcode Cloud 빌드 전에 실행되는 에셋 검증기를 연결했습니다.

## 개발할 때 중요하게 생각하는 것

로그와 데이터로 원인을 확인하고, 기존 앱과 API의 동작을 보존하며 수정합니다. 변경한 내용은 회귀 테스트와 실기기, 격리된 DB를 연결한 통합 테스트로 확인합니다.

<details>
<summary>주로 사용하는 기술</summary>

- **iOS**: Swift, UIKit, SwiftUI, Combine, Swift Concurrency
- **Android**: Kotlin, Jetpack Compose, Coroutines, StateFlow, Hilt
- **Server**: TypeScript, Node.js, Express, NestJS, MySQL, PostgreSQL, Redis
- **Web**: React, Next.js, TypeScript
- **Data & Delivery**: Firebase Analytics, BigQuery, Docker, AWS, Xcode Cloud

</details>
