# LSM-Tree

<aside>
💡

Log-Structured Merge-Tree.

쓰기를 메모리 버퍼와 디스크의 불변 파일에 순차적으로 쌓고, 백그라운드에서 병합, 정리하는 구조.

랜덤 디스크 쓰기 대신 순차 쓰기를 극대화해 쓰기 중심 워크로드나 분산 스토리지, NoSQL, 일부 엔진에 유리.

읽기 시 여러 파일을 확인해야하거나 Compaction I/O 스파이크가 생길 수 있음.

</aside>