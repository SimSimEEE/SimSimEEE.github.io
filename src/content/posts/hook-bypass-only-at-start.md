---
title: "훅 우회는 명령 맨 앞의 변수 할당에서만 인정한다"
description: "커밋 게이트의 우회 변수를 명령 문자열 어디서든 찾았더니, 커밋 메시지에 그 글자를 적기만 해도 게이트가 꺼졌다. 판정 자리를 명령 맨 앞으로 고정해 닫은 기록."
published: 2026-12-08
tags: ["claude-code", "hooks", "git"]
---

## 문제

커밋 게이트에는 탈출구가 하나 있습니다. 급할 때 사유를 붙여 게이트를 건너뛰는 환경변수입니다. 이 글에서는 `GATE_SKIP`이라고 부르겠습니다.

```bash
GATE_SKIP="hotfix docs" git commit -m "fix typo"
```

Claude Code의 `PreToolUse` 훅은 Bash 명령 문자열에서 이 할당을 찾아, 사유가 4자 이상이면 게이트 없이 통과시켰습니다. 찾는 방법은 이랬습니다.

```bash
printf '%s' "$CMD" | grep -q 'GATE_SKIP='
```

문자열 **어디에든** `GATE_SKIP=`이 있으면 우회로 봤습니다. 그래서 아래 명령들이 모두 게이트를 건너뛰었습니다.

```bash
git commit -m "explain GATE_SKIP=abcd in docs"   # 메시지에 적기만 함
git commit -m x # GATE_SKIP=abcd                 # 주석
GATE_SKIP=abcd echo hi; git commit -m x          # 다른 명령 앞의 할당
```

마지막 줄은 특히 헷갈립니다. 셸에서 명령 앞의 할당은 **그 명령에만** 붙습니다. `echo`에는 `GATE_SKIP`이 보이지만, 뒤의 `git commit`에는 보이지 않습니다. 사람이 읽기에도, 셸이 실행하기에도 우회가 아닌데 훅은 우회로 판정했습니다.

이 구멍은 처음에 "커밋 메시지에 그 글자가 있으면 오탐이 나겠지만, 막는 쪽으로 틀리니 급하지 않다"고 적어 두었습니다. 실제로 재현해 보니 반대였습니다. 막는 쪽이 아니라 **통과시키는 쪽으로** 열려 있었습니다.

## 따옴표를 추적하는 방식은 실패했다

처음 고친 판은 따옴표·히어독·주석 밖에서 "명령이 시작되는 자리"를 문자 단위로 찾는 스캐너였습니다. 리뷰에서 바로 깨졌습니다. 이 하네스가 쓰는 표준 커밋 메시지 형태가 이렇습니다.

```bash
git commit -m "$(cat <<'EOF'
Handle 5" values
(GATE_SKIP=abcd git commit is the only form)
EOF
)"
```

명령 치환 안 히어독 본문에 짝 없는 `"`가 하나 있으면, 스캐너의 따옴표 상태가 뒤집힙니다. 그러면 본문의 `(` 뒤가 명령 시작으로 읽히고, 다시 우회가 됩니다. 셸 문법을 흉내 내는 방식은 이런 갈래를 계속 남깁니다.

## 맨 앞만 본다

그래서 판정 자리를 **명령 전체의 맨 앞**으로 고정했습니다.

- 앞머리로 허용하는 것은 `cd <경로> &&` 하나, `env` 접두, 다른 환경변수 할당뿐입니다.
- 할당 목록 안에 `GATE_SKIP=`이 있어야 합니다.
- 할당 바로 뒤가 게이트가 지키는 호출 자체(`git [-C 경로] commit`)여야 합니다.

```python
import os, re
rest = os.environ["CMD"].lstrip()
m = re.match(r"cd\s+\S+\s*&&\s*", rest)          # 앞머리 cd <경로> && 하나 허용
if m: rest = rest[m.end():]
rest = re.sub(r"^env\s+", "", rest)              # env 접두 허용
VAL = r"""(?:"[^"]*"|'[^']*'|[^\s;&|()'"]*)"""
found = False
while (m := re.match(r"([A-Za-z_]\w*)=" + VAL + r"\s+", rest)):
    if m.group(1) == "GATE_SKIP": found = True
    rest = rest[m.end():]
call = re.match(r"git\s+(?:-C\s+\S+\s+)?commit(?:\s|$)", rest)
print("bypass" if found and call else "gate")
```

맨 앞만 읽으므로 뒤에 오는 메시지·히어독 본문·주석은 판정에 들어오지 않습니다. 따옴표가 짝이 맞는지 따질 필요도 없습니다.

두 판정에 같은 명령을 넣어 비교했습니다.

| 명령 | 처음 판정 | 고친 판정 |
|---|---|---|
| `GATE_SKIP="hotfix docs" git commit -m x` | 우회 | 우회 |
| `cd repo && GATE_SKIP="hotfix docs" git commit -m x` | 우회 | 우회 |
| `env GATE_SKIP="hotfix docs" git commit -m x` | 우회 | 우회 |
| `git commit -m "explain GATE_SKIP=abcd in docs"` | **우회** | 게이트 |
| `git commit -m x # GATE_SKIP=abcd` | **우회** | 게이트 |
| `GATE_SKIP=abcd echo hi; git commit -m x` | **우회** | 게이트 |
| `GATE_SKIP=abcd git status; git commit -m x` | **우회** | 게이트 |
| 히어독 본문에 `GATE_SKIP=abcd` | **우회** | 게이트 |
| 명령 치환 안 히어독, 짝 없는 `"` 포함 | **우회** | 게이트 |

위 세 줄, 정식 우회 형태는 그대로 통합니다. 나머지 여섯은 우회가 아니라 평소 판정(게이트 통과 기록 검사)으로 갑니다.

## 정리

- 훅이 명령 문자열에서 **허용** 신호를 찾을 때는, 그 신호가 셸에서 실제로 효력을 갖는 자리에서만 찾습니다. 문자열 전체를 훑으면 메시지·주석에 적힌 글자까지 허용으로 읽힙니다.
- 셸 문법을 흉내 내 "진짜 명령 자리"를 찾는 대신, 자리를 하나로 고정하고 나머지는 보지 않는 편이 덜 샙니다.
- "막는 쪽으로 틀리니 괜찮다"고 적어 둔 구멍은 실제로 어느 쪽으로 열리는지 재현해 봅니다.

예제의 두 판정은 위 표의 명령들을 넣어 직접 돌려 확인했습니다. 실제 수정은 [harness-engine #34](https://github.com/SimSimEEE/harness-engine/pull/34)에 있습니다. 명령 문자열 검사가 옵션 변형을 놓친 다른 사례는 [커밋을 막는 훅이 git -C를 놓쳤다](https://simsimeee.github.io/posts/hook-pattern-misses-git-c/)에 있습니다.

이 글은 [velog](https://velog.io/@simsime/%ED%9B%85-%EC%9A%B0%ED%9A%8C%EB%8A%94-%EB%AA%85%EB%A0%B9-%EB%A7%A8-%EC%95%9E%EC%9D%98-%EB%B3%80%EC%88%98-%ED%95%A0%EB%8B%B9%EC%97%90%EC%84%9C%EB%A7%8C-%EC%9D%B8%EC%A0%95%ED%95%9C%EB%8B%A4)에도 올렸습니다.
