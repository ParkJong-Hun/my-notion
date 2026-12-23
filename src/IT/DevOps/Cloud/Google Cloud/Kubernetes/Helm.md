# Helm

<aside>
💡

Kubernetes를 위한 패키지 매니저.

스마트폰의 앱스토어나 리눅스의 opt, yum, MacOS의 homebrew 같은 것처럼 Kubernetes 환경에서 복잡한 앱을 쉽게 설치하고 관리할 수 있게 해주는 도구.

</aside>

### 왜 사용?

Kubernetes에 앱을 하나 띄우려면 보통 여러 개의 설정 파일이 필요.

- Deployment
    - 컨테이너 실행 방식
- Service
    - 네트워크 설정
- ConfigMap
    - 환경 설정
- Secret
    - 보안 정보

만약 똑같은 앱을 각각 여러개 띄워야하면 수많은 YAML 파일 내의 IP 주소나 복제본 개수를 일일이 수정해야 함.

Helm은 이를 자동화하고 템플릿화함.

### 주요 개념

- Chart
    - 쿠버네티스 리소스를 만드는 데 필요한 정보가 담긴 패키지
- Repository
    - 차트들을 모아두고 공유하는 온라인 공간
- Release
    - 특정 차트가 쿠버네티스 클러스터에 실제로 설치된 상태

### 템플릿

- 설정값(변수)만 따로 모은 `values.yaml` 파일을 수정하면 수십 개의 YAML 파일을 한 번에 제어 가능
- `helm rollback`으로 업데이트에서 문제가 생겼을 때 되돌릴 수 있음
- 잘 만들어진 차트를 가져와서 명령어 하나로 바로 설치 가능
- 여러 리소스 간 의존성을 알아서 관리

### 간단한 예시

```jsx
Chart(Templates) + Values(Config) = Manifest(Final YAML)
```