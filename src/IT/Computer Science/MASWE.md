# MASWE

<aside>
💡

Mobile Application Security Weakness Enumeration.

모바일 애플리케이션 보안 약점 목록.

OWASP에서 모바일 앱의 보안 취약점과 약점을 체계적으로 분류, 정의하기 위해 만든 기준.

MASVS와 MASTG와 유기적으로 연결됨.

</aside>

### MASVS

- 보안 요구사항.
- 무엇을 지켜야하는가.

### MASWE

- 구체적인 보안 약점 목록.
- 어떤 결함이 존재하는가.

### MASTG

- 테스트 및 검증 방법.
- 어떻게 점검할 것인가.

- 예시
    - STORAGE
        - 민감 정보와 평문 저장
    - CRYPTO
        - 취약한 암호 알고리즘 및 키 관리
    - AUTH
        - 불안전한 생체 인증 구현
    - NETWORK
        - TLS 검증 우회 및 미흡
    - PLATFORM
        - IPC 컴포넌트 노출 및 딥링크 취약점
    - CODE
        - 디버깅 코드 잔존 및 메모리 변조
    - RESILIENCE
        - 루팅/탈옥 탐지 우회 및 난독화 미흡
    - PRIVACY
        - 과도한 권한 요구 및 무단 추적