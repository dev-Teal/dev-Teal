[![Full-Stack Developer — Swift, Kotlin, Node.js, React](./assets/intro.svg)](https://teal-portfolio.vercel.app/)

# 안녕하세요, 풀스택 개발자 이병현입니다.

**러닝포인트에서 랭킹마라톤의 iOS와 Android 앱, 서버, 웹사이트와 관리자 페이지를 개발합니다.**

iOS 개발 멘토로 일할 때는 교육생이 어디서 막혔는지 먼저 듣고, 함께 코드를 한 줄씩 따라가며 원인을 찾았습니다. 지금도 사용자가 겪는 불편과 동료가 매일 반복하는 일에서 개선할 점을 찾습니다.

사용자 문의가 들어오면 운영 데이터와 코드를 대조해 원인을 추적합니다. 새 기능은 실제 사용 패턴을 바탕으로 설계하고, 부하 테스트로 성능을 검증합니다. 직접 QA와 배포를 진행한 뒤에는 운영 지표를 살펴 사용자가 겪던 문제가 줄었는지 확인합니다.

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
