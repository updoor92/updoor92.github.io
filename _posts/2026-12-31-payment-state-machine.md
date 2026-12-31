---
title: "결제 멱등키의 상태 머신 — STARTED / COMPLETED / FAILED"
date: 2026-12-31 09:30:00 +0900
categories: [dev]
tags: [멱등성, 상태머신, 결제, 트랜잭션, 분산시스템]
---

[트랜잭션 3단 분리](/dev/2026/12/28/idempotency-rdb-transaction.html) 글에서 멱등키를 `STARTED`로 점유하고 `COMPLETED`로 기록한다고 썼다. [펜싱 토큰](/dev/2026/12/30/idempotency-fencing-token.html) 글에선 `STARTED` 고착을 구출했다. 이 상태값들을 흘려보내지 말고 정면으로 보자. 멱등키 레코드는 "있다/없다"가 아니라 **생명주기를 가진 상태 머신**이다. 그 상태를 제대로 설계하면 재시도·고착·중복이 깔끔하게 갈린다.

## 세 가지 상태

멱등키 한 건은 세 상태를 오간다.

- **STARTED** — 점유됨. 외부 PG 호출이 진행 중이거나, 아직 결과가 확정되지 않은 **중간 상태**.
- **COMPLETED** — 성공 확정. 결제가 끝났고 결과가 저장된 **최종 상태**.
- **FAILED** — 실패 확정. PG 거절 등으로 끝난 **최종 상태**.

핵심은 **중간 상태(STARTED)와 최종 상태(COMPLETED/FAILED)를 구분**한다는 데 있다. 같은 멱등키로 재요청이 왔을 때, 지금이 "처리 중"인지 "이미 끝남"인지에 따라 응답이 완전히 달라지기 때문이다.

## 상태 전이

<figure style="text-align:center;margin:1.75rem 0">
  <img src="/assets/diagrams/payment-state-machine.svg" alt="결제 멱등키 상태 머신 — STARTED에서 COMPLETED/FAILED로 전이" loading="lazy" style="max-width:100%;height:auto;border-radius:10px;border:1px solid #e2e8f0;background:#fff">
</figure>

- **(없음) → STARTED**: 1단계에서 멱등키를 점유한다. `INSERT ... ON CONFLICT DO NOTHING`으로 최초 점유자만 진입한다.
- **STARTED → COMPLETED**: 3단계. PG 승인이 성공하면 결과를 기록하며 전이한다.
- **STARTED → FAILED**: PG가 거절했거나 영구 실패로 끝났을 때 전이한다.
- **STARTED → STARTED (고착)**: 외부 호출 도중 서버가 죽으면 최종 상태로 못 넘어가고 멈춘다. 이 고착을 [펜싱 토큰으로 인계](/dev/2026/12/30/idempotency-fencing-token.html)해 구출한다.

**COMPLETED와 FAILED는 종착역**이다. 한 번 들어가면 다시 나오지 않는다.

## 상태에 따라 재요청 응답이 갈린다

같은 멱등키로 요청이 또 오면, **현재 상태만 보고** 답을 정한다.

| 현재 상태 | 재요청 응답 |
|---|---|
| **COMPLETED** | 저장된 성공 결과를 **그대로 반환**. 다시 결제하지 않는다. |
| **FAILED** | 저장된 실패 결과를 반환(또는 새 멱등키로 재시도 유도). |
| **STARTED** | "처리 중" — **409 + Retry-After**. 잠시 뒤 다시 오게 한다. |

이 분기가 멱등성의 실질이다. **COMPLETED를 다시 긁지 않고**, **STARTED를 두 번 실행하지 않는다.** 만약 FAILED라는 상태가 없다면, 실패한 결제가 영원히 STARTED로 남아 "처리 중"으로만 보이거나, 아예 흔적 없이 사라져 재시도 판단을 못 한다. **실패를 명시적 상태로 두는 것**이 재시도 설계의 출발점이다.

## 전이는 조건부로만

상태 머신에서 가장 중요한 규칙은 **전이가 항상 현재 상태를 조건으로 건다**는 것이다.

```sql
-- STARTED일 때만 COMPLETED로 전이
UPDATE idempotency_keys
   SET status = 'COMPLETED', ...
 WHERE idempotency_key = :key
   AND status = 'STARTED';
```

`WHERE status = 'STARTED'`가 없으면, 이미 COMPLETED된 건을 FAILED로 덮거나, 끝난 결제를 다시 건드릴 수 있다. 조건부 전이는 **"종착역에서는 아무 데도 못 간다"**를 DB 레벨에서 강제한다. 여기에 [펜싱 토큰 조건](/dev/2026/12/30/idempotency-fencing-token.html)(`AND fencing_token = :n`)을 함께 걸면, 좀비 서버의 뒤늦은 전이까지 막는다.

## 정리

- 멱등키는 단순 플래그가 아니라 **STARTED → COMPLETED / FAILED** 로 흐르는 상태 머신이다.
- **중간 상태(STARTED)와 최종 상태(COMPLETED/FAILED)를 구분**해야, 재요청에 "처리 중(409)"과 "이미 끝남(결과 반환)"을 정확히 답할 수 있다.
- **FAILED를 명시적 상태로** 둬야 실패한 결제의 재시도·조회가 깔끔해진다.
- 전이는 **항상 현재 상태를 조건으로**(`WHERE status = 'STARTED'`) 건다. 종착역에서는 못 움직인다. 펜싱 토큰과 결합하면 좀비 전이도 막는다.

상태를 흐릿하게 두면 "처리 중인지 끝났는지"가 모호해지고, 그 모호함이 곧 이중 출금이나 고착으로 이어진다. 상태 머신은 그 모호함을 없애는 뼈대다.
