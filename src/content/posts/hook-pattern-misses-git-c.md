---
title: "커밋을 막는 훅이 git -C를 놓쳤다"
description: "명령 문자열로 git commit을 잡는 훅은 옵션이 끼거나 git을 다르게 부르면 빠져나간다. 빠져나가는 변형을 직접 넣어 보고, 문자열로 못 막는 것은 git의 pre-commit 훅에 맡긴 기록."
published: 2026-12-03
tags: ["claude-code", "hooks", "git"]
---

## 문제

Claude Code의 `PreToolUse` 훅으로 "게이트 기록이 없으면 커밋 금지"를 걸었습니다. 훅은 Bash 명령 문자열에서 `git commit`을 찾아 막습니다. 처음 쓴 패턴은 이랬습니다.

```bash
grep -qE '(^|[;&|[:space:]])git[[:space:]]+commit([[:space:]]|$)'
```

`git commit -m x`는 막았습니다. 그런데 `git -C . commit -m x`는 그냥 통과했습니다.

## 원인

패턴이 `git` 바로 뒤에 `commit`이 오는 경우만 봤습니다. git은 `commit` 앞에 전역 옵션을 받습니다. `-C <경로>`, `-c 키=값`, `--no-pager`가 끼면 둘 사이가 벌어져 패턴이 맞지 않습니다.

옵션 자리를 허용하도록 고쳤습니다.

```bash
grep -qE '(^|[;&|[:space:]])git([[:space:]]+[^;&|]*)?[[:space:]]commit([[:space:]]|$)'
```

## 고친 패턴도 빠져나간다

변형을 더 넣어 보니, 고친 패턴도 `git`을 다르게 부르면 놓쳤습니다.

| 명령 | 처음 패턴 | 고친 패턴 |
|---|---|---|
| `git commit -m x` | 막음 | 막음 |
| `git -C . commit -m x` | **통과** | 막음 |
| `git -c user.name=x commit -m x` | **통과** | 막음 |
| `git --no-pager commit -m x` | **통과** | 막음 |
| `/usr/bin/git commit -m x` | **통과** | **통과** |
| `"git" commit -m x` | **통과** | **통과** |
| `git ci -m x` (alias) | **통과** | **통과** |
| `g=git; $g commit -m x` | **통과** | **통과** |

절대경로와 따옴표는 패턴의 앞자리에 `/`, `\`, 따옴표를 더하면 잡힙니다. alias와 변수는 문자열만 봐서는 잡을 수 없습니다. 실행 전에는 `ci`가 무엇인지, `$g`에 무엇이 들어 있는지 알 수 없기 때문입니다.

## 문자열로 못 막는 건 git에 맡긴다

같은 검사를 git의 `pre-commit` 훅에도 넣었습니다. git 훅은 명령을 어떻게 입력했는지와 상관없이, 커밋이 실제로 만들어지기 직전에 돕니다.

| 명령 | `pre-commit` 훅 |
|---|---|
| `/usr/bin/git commit -m x` | 막음 |
| `git ci -m x` | 막음 |
| `g=git; $g commit -m x` | 막음 |
| `git commit --no-verify -m x` | **통과** |

`--no-verify`는 git 훅을 건너뜁니다. 하지만 이 명령은 문자열이 그대로 `git commit`이라 Claude Code 훅의 패턴에 걸립니다. 두 훅이 서로 못 잡는 부분을 나눠 맡는 셈입니다.

정리하면 이렇습니다.

- 명령 문자열을 검사하는 훅을 만들면, 빠져나갈 수 있는 변형(옵션, 경로, 따옴표, alias, 변수)을 직접 넣어 봅니다.
- 문자열로 닫을 수 없는 변형이 남으면, 실행 시점에 도는 장치(git 훅, CI)를 함께 둡니다.

예제 스크립트는 빈 저장소에서 직접 돌려 확인했습니다. 훅으로 규칙을 강제하는 전체 과정은 [CLAUDE.md에 적은 규칙은 왜 안 지켜질까: 훅으로 강제하는 법](https://simsimeee.github.io/posts/claude-code-hooks-enforce-rules/)에 있습니다.

이 글은 [velog](https://velog.io/@simsime/%EC%BB%A4%EB%B0%8B%EC%9D%84-%EB%A7%89%EB%8A%94-%ED%9B%85%EC%9D%B4-git-C%EB%A5%BC-%EB%86%93%EC%B3%A4%EB%8B%A4)에도 올렸습니다.
