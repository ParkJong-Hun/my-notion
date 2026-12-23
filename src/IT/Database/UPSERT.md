# UPSERT

<aside>
💡

`INSERT … ON CONFLICT DO UPDATE` / `ON DUPLICATE KEY UPDATE` 

충돌이 나면 업데이트하고 없으면 삽입하는 원자적 연산.

일일 주문 집계를 예로 들자면, 통계 테이블로서 반영하는 것에 의미가 있음.

</aside>