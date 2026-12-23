# Transaction Isolation Level

<aside>
💡

여러 트랜잭션이 동시에 데이터를 읽고 쓸 때, 다른 트랜잭션의 변경 사항을 어디까지 볼 수 있는지 정하는 단계.

보통 Read Uncommitted → Read Committed → Repeatable Read → Seriaiizable 순으로 엄격.

격리 수준이 낮으면 Dirty Read, Non-Repeatable Read, Phantom Read 같은 정합성 문제가 생길 수 있으며, 높이면 락 대기, 데드락이 늘어나 동시 처리량이 줄어듬.

</aside>

### 격리 수준

- Read Uncommitted
    - 가장 빠르지만 데이터가 엉망이 될 수 있어 실무에서 거의 안씀
    - 모든 정합성 문제 발생 가능
- Read Comitted
    - 완료된 데이터만 읽음 (PostgreSQL, Oracle 기본값)
    - Dirty Read는 방지
- Repeatable Read
    - 내 트랜잭션 동안 같은 조회는 항상 같은 값을 보장 (MySQL InnoDB 기본값. 단, MySQL은 특수한 락 메커니즘 덕분에 일반적인 Phantom Read도 대부분 방지)
    - Dirty Read, Non-Repeatable Read 방지
- Serializable
    - 가장 안전하지만 사실상 한 줄 세우기라 성능이 크게 떨어짐
    - 모두 방지

### 정합성 문제

- Dirty Read
    - 오염된 읽기
    - 아직 완료되지 않은 남은 수정 중의 데이터를 읽어버리는 현상.
    - 상대방이 에러로 롤백하면 나는 없는 데이터를 읽은 셈이 됨.
- Non-Repeatable Read
    - 반복 불가능한 읽기
    - 내 작업 도중에 남이 데이터를 수정하고 완료해 버려서, 같은 조회 쿼리를 두 번 실행했을 때 값이 다르게 나오는 현상.
- Phantom Read
    - 유령 읽기
    - 내 작업 도중에 남이 새 데이터를 추가해서, 아까 없던 줄이 조회되는 현상.