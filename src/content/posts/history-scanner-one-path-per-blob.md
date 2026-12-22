---
title: "파일 내용 하나에 경로 하나: 이력 스캐너의 함정"
description: "git 이력에서 금지어가 든 파일 경로를 찾는 스캐너가, 같은 내용의 파일이 다른 경로에 있으면 그 경로를 건너뛰었다. 원인은 rev-list --objects가 내용 하나에 경로를 하나만 붙여 주는 데 있었다."
published: 2026-12-22
tags: ["git", "security", "open-source"]
---

## 문제

레포를 공개하기 전에 이력 전체에서 금지어(내부 프로젝트 이름 같은 것)를 찾는 스캐너를 돌렸습니다. 파일 내용뿐 아니라 **파일 경로**도 봅니다. 지금은 지운 파일이라도 이력에 남은 이름은 함께 공개되기 때문입니다.

스캐너는 이력의 파일 목록을 이렇게 얻었습니다.

```bash
git rev-list --objects --all
```

커밋에서 닿을 수 있는 모든 객체를 `<해시> <경로>` 형태로 내 줍니다. 스캐너는 이 목록의 경로에 금지어가 있는지 보고, 내용도 읽어 검사했습니다. 그런데 아래 레포에서 금지어 `acme`를 찾으면 0건이 나왔습니다.

```bash
git init -q
printf 'x\n' > a.txt            && git add . && git commit -qm one
printf 'x\n' > acme-widgets.txt && git add . && git commit -qm two
git rm -q acme-widgets.txt      && git commit -qm three
```

`acme-widgets.txt`는 두 번째 커밋에 분명히 있었습니다.

## 원인

git은 파일을 **내용**으로 저장합니다. 내용이 같으면 경로가 달라도 객체(blob)는 하나입니다. `a.txt`와 `acme-widgets.txt`는 둘 다 `x` 한 줄이라 같은 blob을 가리킵니다.

`rev-list --objects`는 객체를 한 번씩만 출력하고, 경로는 **처음 만난 것 하나**만 붙입니다. 위 레포에서 커밋 줄을 빼면 출력은 이것뿐입니다.

```text
6ca2b08…            ← 트리
587be6b… a.txt
9355ac6…            ← 트리
```

blob은 하나, 경로는 `a.txt` 하나입니다. `acme-widgets.txt`라는 이름은 목록 어디에도 없습니다. 스캐너가 틀리게 검사한 것이 아니라, 검사할 목록에서 그 경로를 받은 적이 없었습니다.

두 번째 파일의 내용을 `y`로 바꾸면 blob이 따로 생겨 `acme-widgets.txt`가 목록에 나옵니다. 그래서 내용이 서로 다른 파일로만 테스트하면 이 구멍은 보이지 않습니다. 실제로 걸리는 것은 빈 파일, 복사한 README, 똑같은 설정 파일처럼 **내용이 겹치기 쉬운 파일**입니다.

## 고친 방법

내용 검사와 경로 검사를 나눴습니다.

- 내용: 지금처럼 blob 목록으로 검사합니다. 같은 내용은 한 번만 읽으면 되니 이쪽에는 맞는 목록입니다.
- 경로: blob 목록에서 꺼내지 않고, **모든 커밋이 건드린 경로**를 따로 모읍니다.

```bash
git log --all --root -m --no-renames --format= --name-only -z
```

같은 레포에서 이 명령은 두 경로를 모두 냅니다.

```text
a.txt
acme-widgets.txt
```

옵션마다 막는 경우가 있습니다. 앞의 셋은 옵션을 빼고 넣어 가며 직접 확인했습니다.

| 옵션 | 없으면 놓치는 것 |
|---|---|
| `--root` | `log.showRoot=false` 설정에서 첫 커밋의 파일 |
| `-m` | 머지 커밋에서만 추가된 파일(기본값은 머지 커밋의 변경을 보여 주지 않음) |
| `-z` | 비ASCII 경로. 없으면 `"\352\270\210…"`처럼 바이트가 이스케이프돼 나와 금지어와 글자가 맞지 않음 |
| `--no-renames` | 제 재현에서는 빼도 결과가 같았습니다. 이름 바꾸기 판정에 따라 출력이 달라지지 않게 넣어 둔 것입니다 |

## 정리

- "이력의 모든 파일"을 준다는 명령이 실제로 무엇을 한 번씩 세는지 확인합니다. `rev-list --objects`는 **내용**을 한 번씩 셉니다. 경로를 한 번씩 세지 않습니다.
- 내용 검사와 경로 검사는 필요한 목록이 다릅니다. 목록 하나로 둘 다 하려다 생긴 구멍입니다.
- 스캐너 테스트에는 내용이 서로 다른 파일만 넣기 쉽습니다. 같은 내용을 다른 경로에 둔 경우를 따로 넣습니다.

위 출력은 git 2.53.0에서 직접 돌려 확인했습니다. 실제 수정과 테스트는 [mcp-safe-write-template #6](https://github.com/SimSimEEE/mcp-safe-write-template/pull/6)에 있습니다. 레포를 공개하기 전에 스캐너가 보지 않는 다른 곳은 [PR 본문의 수정 이력도 함께 공개된다](https://simsimeee.github.io/posts/pr-edit-history-is-public/)에 적었습니다.

이 글은 [velog](https://velog.io/@simsime/%ED%8C%8C%EC%9D%BC-%EB%82%B4%EC%9A%A9-%ED%95%98%EB%82%98%EC%97%90-%EA%B2%BD%EB%A1%9C-%ED%95%98%EB%82%98-%EC%9D%B4%EB%A0%A5-%EC%8A%A4%EC%BA%90%EB%84%88%EC%9D%98-%ED%95%A8%EC%A0%95)에도 올렸습니다.
