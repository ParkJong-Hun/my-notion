# VIPER

<aside>
💡

View, Interactor, Presenter, Entity, Router.
iOS의 표준 GUI 패턴.

</aside>

### View

- 화면에 보이는 UI 담당
    - ex/ ViewController, SwiftUI, XIB
- 사용자의 입력을 받아 Presenter로 전달하고, Presenter가 내려준 데이터를 단순하게 화면에 보여줌

### Presenter

- View와 Interactor 사이의 중재자 역할
    - ex/ ViewModel
- View에서 사용자 이벤트를 받아 Interactor에게 데이터 처리를 요청하고, Interactor가 처리한 결과를 View가 보여줄 수 있는 형태로 가공해 전달

### Interactor

- 앱의 핵심 비즈니스 로직 담당
- 데이터를 가져오거나, 데이터를 조작하는 작업 수행
- UI와 완전히 독립

### Entity

- 순수한 데이터 모델

### Router

- 화면 전환 로직 담당