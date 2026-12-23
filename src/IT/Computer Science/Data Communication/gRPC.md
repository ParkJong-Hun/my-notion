# gRPC

<aside>
💡

Google Remote Procedure Calls.

Google에서 개발한 고성능 RPC 프레임워크.

HTTP/2를 기반으로 하는 Protocol Buffers를 사용.

작고 빠르며, 스트리밍에 강함.

스키마 기반으로 작성되기 때문에 강타입 코드 생성이 가능.

브라우저 지원은 제한적이라 grpc-web 또는 프록시가 필요함.

디버깅이 힘들며 외부 공개 API로는 진입장벽 존재.

네트워크 통신 기능이 있고, proto에서 message 정의 외에도 service, rpc 메서드 시그니처 정의 등이 필요.

</aside>

### service

- 여러 rpc들의 모음 단위.

### rpc

- 각각의 요청/반환 인터페이스 단위.

### message

- 각 전송 데이터 단위.