---
title: "toThrow() 한 줄이 만료 테스트를 무력화했다"
description: "어떤 에러든 통과시키는 단언은 엉뚱한 에러에도 초록불을 켠다. 만료 검사를 지워도 통과하던 테스트와, 에러 타입을 좁혀 고친 방법."
published: 2026-12-01
tags: ["testing", "vitest", "ai-agent"]
---

## 문제

미리보기 → 실행 구조의 주문 API에 "만료된 미리보기는 실행할 수 없다" 테스트를 붙였습니다. 5분 만료인데 6분 뒤에 실행하면 거절돼야 합니다.

```ts
const plan = await preview(changeAddress(1024, "새 주소"));
advanceTime(6 * 60 * 1000);
await expect(execute(plan.id)).rejects.toThrow();
```

초록불이 들어왔습니다. 그런데 `execute`에서 만료 검사를 통째로 지워도 이 테스트는 그대로 통과했습니다.

## 원인

`execute(plan.id)`에 쓰기 키를 넘기지 않았습니다. 기본값은 읽기 키라서 `execute`는 만료 검사까지 가기도 전에 권한 오류(`ForbiddenError`)를 던집니다. `toThrow()`는 **어떤 에러든** 받으므로 권한 오류도 "거절됐다"로 셉니다. 테스트 이름은 만료를 말하지만, 실제로 확인한 건 "뭔가 실패했다"뿐이었습니다.

## 고친 방법

기대하는 에러 타입을 적고, 그 에러까지 갈 수 있게 쓰기 키를 넘겼습니다.

```ts
await expect(execute(plan.id, WRITE_KEY)).rejects.toThrow(ExpiredError);
```

만료 검사를 지운 변이(`MUTATE_EXPIRY=1 npx vitest run`)로 다시 돌리면 이제 이 테스트가 실패합니다. 원래 테스트는 같은 변이에서도 통과합니다.

| 테스트 | 원래 코드 | 만료 검사를 지운 코드 |
|---|---|---|
| `rejects.toThrow()` (키 없음) | 통과 | **통과** |
| `rejects.toThrow(ExpiredError)` (쓰기 키) | 통과 | 실패 |

AI가 써 준 테스트에서 특히 자주 보이는 모양입니다. 거절 테스트에는 에러 타입(또는 코드)을 적고, 지키려는 검사를 일부러 지웠을 때 테스트가 깨지는지 한 번 확인하면 이런 테스트를 걸러낼 수 있습니다.

전체 예제(`orders.ts`, `orders.test.ts`)는 vitest로 돌려 확인했습니다. 더 긴 이야기는 [AI가 만든 "통과한 테스트"를 믿지 않는 법](https://simsimeee.github.io/posts/verify-agent-tests/)에 있습니다.
