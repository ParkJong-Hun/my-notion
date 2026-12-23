# Kafka

<aside>
💡

분산 커밋 로그. 스트림 중심.

Producer가 Topic의 Partition에 이벤트를 append-only 로그 형태로 기록.

Consumer가 읽어도 메시지가 즉시 삭제되지 않고 Retention 동안 남음.

각 Consmer Group이 Offset을 관리해, 과거 데이터를 Replay하거나, 서로 다른 목적의 여러 Consumer Group이 같은 토픽을 독립적으로 소비하기 쉬움.

주문, 결제, 클릭 센서 등 도메인 이벤트 스트림을 여러 서비스나 데이터 파이프라인이 함께 소비할 때 사용.

대용량 트래픽 처리, 이벤트 재처리, 장애 시 과거 시점부터 복구가 중요할 때.

</aside>