---
title: "재고는 왜 마이너스가 되는가 — 동시성 제어 3가지 도구"
date: 2026-12-24 09:35:00 +0900
categories: [dev]
tags: [동시성, 락, 트랜잭션, JPA, 데이터정합성]
---

결제 시스템을 만들다 보면 반드시 만나는 장면이 있다. 재고 1개 남은 상품에 두 명이 **동시에** 결제 버튼을 누른다. 그리고 재고가 `-1`이 된다.

"트랜잭션으로 묶었는데 왜요?" — 이 글은 그 질문에 대한 답이다. 원인을 짚고, 실무에서 쓰는 세 가지 도구(**원자적 쿼리 · 비관적 락 · 낙관적 락**)를 언제 어떻게 고르는지 정리한다.

## 문제의 본질: Read-Modify-Write

재고 차감 로직은 보통 이렇게 생겼다.

```java
Stock stock = stockRepository.findById(id);  // 1. 읽기
stock.setQty(stock.getQty() - 1);            // 2. 계산
stockRepository.save(stock);                  // 3. 쓰기
```

읽고(Read) → 계산하고(Modify) → 쓴다(Write). 문제는 **읽기와 쓰기 사이의 틈**이다.

```
시간   트랜잭션 A            트랜잭션 B
 1    read qty = 1
 2                         read qty = 1
 3    write qty = 0
 4                         write qty = 0   ← A의 차감이 사라짐
```

둘 다 `1`을 읽었기 때문에, 둘 다 `0`을 쓴다. 실제로 2개가 팔렸는데 재고는 `0`이 아니라 한 번만 줄었다. 이게 **갱신 손실(Lost Update)**이다. 재고가 마이너스로 빠지는 오버셀도 같은 뿌리에서 나온다.

## 트랜잭션으로 감싸도 안 막힌다

가장 흔한 오해. `@Transactional`을 붙였으니 안전하다고 믿는 것이다. 하지만 대부분의 DB 기본 격리수준인 **Read Committed**에서 일반 `SELECT`는 **잠금을 걸지 않는다.**

```sql
BEGIN;
SELECT qty FROM stock WHERE id = 1;    -- 잠금 없음! A도 B도 1을 읽는다
UPDATE stock SET qty = 0 WHERE id = 1;
COMMIT;
```

트랜잭션은 "원자성·일관성"을 보장하지만, **"내가 읽은 값을 남이 바꾸지 못하게"는 보장하지 않는다.** 그건 격리수준 또는 락의 영역이다. 그래서 도구가 필요하다.

## 도구 1. 원자적 UPDATE 쿼리

가장 단순하고, 대부분의 경우 가장 좋은 답. 읽기-수정-쓰기를 **DB 한 문장**으로 합쳐서 틈 자체를 없앤다.

```sql
UPDATE stock
SET qty = qty - 1
WHERE id = 1 AND qty >= 1;
```

`qty = qty - 1`은 애플리케이션이 읽은 과거 값이 아니라 **DB가 그 순간의 실제 값**으로 계산한다. `AND qty >= 1` 덕분에 재고가 없으면 **0행이 갱신되고**, 그걸로 품절을 판정한다.

```java
int updated = stockRepository.decreaseStock(id);  // 영향받은 행 수
if (updated == 0) {
    throw new OutOfStockException();
}
```

- **장점**: 빠르고, 락 관리가 필요 없고, 코드가 짧다.
- **한계**: "읽은 값으로 복잡한 비즈니스 분기"가 필요하면 한 문장으로 표현하기 어렵다.

> 단순 증감(재고, 잔액, 카운터)이라면 고민 없이 이것부터 고려하자.

## 도구 2. 비관적 락 (Pessimistic Lock)

"어차피 충돌한다"고 비관적으로 가정하고, **읽는 순간부터 행을 잠근다.** 뒤에 온 트랜잭션은 앞의 트랜잭션이 끝날 때까지 기다린다.

```sql
SELECT qty FROM stock WHERE id = 1 FOR UPDATE;  -- B는 여기서 대기
```

JPA라면 `@Lock`으로 건다.

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("select s from Stock s where s.id = :id")
Stock findByIdForUpdate(@Param("id") Long id);
```

- **장점**: 충돌이 **잦을 때** 재시도 없이 확실하게 직렬화된다.
- **단점**: 락을 쥔 동안 다른 요청이 **대기**한다 → 처리량 저하, 그리고 **데드락 위험**. 트랜잭션을 짧게 유지하는 게 생명이다.

인기 상품 선착순처럼 **경합이 심한 핫스팟**에 어울린다.

## 도구 3. 낙관적 락 (Optimistic Lock)

"충돌은 드물다"고 낙관적으로 가정한다. 잠그지 않고, **쓰는 순간에 "내가 읽은 뒤 아무도 안 바꿨는지" 검증**한다. 버전 컬럼으로.

```java
@Entity
public class Stock {
    @Version
    private Long version;   // 수정될 때마다 자동 +1
    private int qty;
}
```

실제로 날아가는 SQL은 이렇다.

```sql
UPDATE stock SET qty = 0, version = 6
WHERE id = 1 AND version = 5;   -- 이미 6이면 0행 → 예외
```

누군가 먼저 바꿔 `version`이 올라갔다면 내 업데이트는 0행이 되고 `OptimisticLockException`이 터진다. 그러면 **다시 읽어서 재시도**한다.

```java
@Retryable(retryFor = OptimisticLockException.class,
           maxAttempts = 3, backoff = @Backoff(delay = 50))
public void decrease(Long id) { ... }
```

- **장점**: 락을 걸지 않으니 평상시 빠르고 데드락이 없다.
- **단점**: 충돌 시 **예외 → 재시도**를 직접 다뤄야 한다. 경합이 심하면 재시도가 폭증해 오히려 느려진다.

## 그래서 뭘 골라야 하나

| 상황 | 추천 |
| --- | --- |
| 단순 증감 (재고·잔액·카운터) | **원자적 UPDATE** |
| 충돌 드묾 + 복잡한 비즈니스 로직 | **낙관적 락** |
| 충돌 잦음 (인기상품·선착순) | **비관적 락** |
| 극단적 트래픽 (티켓팅) | DB 밖으로 — Redis 원자연산 등 |

마지막 줄은 덧붙이자면, 진짜 트래픽이 몰리는 구간은 DB까지 가기 전에 막는 편이 낫다. 예전에 실시간 결제로 전환하면서 재고 선점을 **Redis 원자 연산(`DECR`) 후 음수 검사**로 처리한 적이 있다. DB 락으로 버티기엔 경합이 너무 심했기 때문이다. 핵심 아이디어는 같다 — **읽고 쓰는 틈을 없애거나, 그 틈에서의 변경을 감지하는 것.**

## 한 줄 요약

Lost Update는 "**읽은 값을 믿고 덮어쓰기**" 때문에 생긴다. 해법도 셋 중 하나다.

1. **읽기-쓰기를 쪼개지 마라** → 원자적 UPDATE
2. **읽을 때 잠가라** → 비관적 락
3. **쓸 때 안 바뀌었는지 검사하라** → 낙관적 락

도구가 세 개인 이유는, 트래픽과 비즈니스 로직에 따라 정답이 달라지기 때문이다. 중요한 건 **"트랜잭션만 걸면 안전하다"는 착각에서 벗어나는 것**이다.
