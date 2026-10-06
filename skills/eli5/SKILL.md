---
name: eli5
description: "코드베이스·시스템 구조를 코드를 읽지 않는 사람도 한눈에 이해하는 한 장 HTML 지도(안쪽이 있는 박스는 묶음으로 펼침)로 만든다. 박스는 쉬운 이름 한 줄, 코드 이름·근거는 박스를 누르면 펼쳐지는 카드에. 화살표마다 graft 호출 그래프·소스 인용·기록으로 근거를 기계 판정하고(토글로 표시), 박스·화살표 글에 코드 이름이 섞이거나 풀이 없는 용어가 있으면 검증기가 거부한다. '그림으로 설명해줘', '구조 좀 그려줘', '이 코드 어떻게 도는지 보여줘', '아키텍처 지도', 대표 흐름(시나리오)을 번호로 따라가는 화면이 먼저 열린다. '/rakis:eli5 <대상>' 일 때 사용 — 대상 없이(--all) 부르면 레포 전체를 빠짐없이(파일 커버리지 검증) 그린다. 낯선 모듈 파악·설계 검토·장애 경로 추적·구현 전 정렬 확인."
version: 3.0.0
license: MIT
---

# eli5 — 코드를 안 읽는 사람이 읽는 지도

이 지도의 1차 독자는 **코드를 직접 읽지 않는 사람**이다. 박스에는 하는 일을 쉬운 말로 쓰고, 코드 이름과 근거는 박스를 누르면 펼쳐지는 카드에 둔다.

정돈된 상자와 화살표는 정확하다는 인상을 준다. 그래서 **LLM 은 내용만 쓰고, 판정과 그리기는 스크립트가 한다.**

- 화살표의 진위는 `validate.py` 가 graft 호출 그래프·파일·git 으로 판정한다. 확인되지 않은 주장은 자동 강등된다
- 박스·화살표 글의 쉬운 말과 길이도 `validate.py` 가 검사한다. 코드 이름이 섞이거나 풀이 없는 용어가 있으면 거부한다
- HTML 은 `render.py` 가 고정 템플릿으로 만든다. LLM 은 HTML 을 쓰지 않는다

쓰임은 **구현 전에 사람과 에이전트가 같은 시스템을 보고 있는지 확인하는 것**이다. 지도를 보다 생긴 질문은 이 세션에서 바로 묻는다 — 조사 맥락이 여기 남아 있다.

## 인자

```
/rakis:eli5 <설명할 대상> [--out <dir>] [--quick] [--no-open]
/rakis:eli5 [--all] [--out <dir>] ...  대상 없이(또는 --all) — 레포 전체 지도
/rakis:eli5 open [<model.json>]      기존 지도를 다시 연다
/rakis:eli5 track [<model.json>]     이 세션의 작업 진행을 지도에 띄운다 (끝낼 때 track off)
```

- `--out` — 출력 폴더. 기본 `<레포>/.eli5/` (`.git/info/exclude` 로 숨긴다)
- `--quick` — 인용 줄 대조(quote)와 Phase 5 렌더링 확인을 생략한다. 지도에 "미검증" 배지가 붙고, **구현·리뷰의 근거로 쓰지 않는다.** 무결성·쉬운 말 검사와 graft 판정은 생략하지 않는다
- `--no-open` — 지도만 만들고 열지 않는다
- `--all` 또는 대상 없음 — 레포 전체를 빠짐없이 그린다. 아래 "레포 전체 지도" 를 따른다

## 경로 약속

- `$SKILL` = 이 스킬의 base directory (호출 시 "Base directory for this skill" 로 주어진다). 스크립트는 `$SKILL/bin/`
- `$ROOT` = 대상 git 레포 루트. `$OUT` = `--out` 또는 `$ROOT/.eli5`
- slug = 대상을 영문 kebab-case 3~5 단어로 축약
- `$MODEL` = `$OUT/<slug>.model.json` → 지도 `$OUT/<slug>.html`, 사이드카 `$OUT/<slug>.eli5.json`

## 원칙

- 코드 실행 순서가 아니라 **사람과 시스템이 주고받는 일의 순서**로 그린다
- **모르는 것은 그리지 않는다.** 그려야 한다면 `unknown` 등급으로 그리고 `unknowns` 에 남긴다
- 박스에는 하는 일. 코드 이름은 `code[]`, 긴 설명은 `detail`, 호출 시그니처는 인터페이스 카드
- 대상 레포의 추적 파일을 바꾸지 않는다

## 문체 규칙

- `${XDG_CONFIG_HOME:-~/.config}/rakis/eli5-writing-rules.md` 가 있으면 그것을 따른다
- 없으면: 하는 일을 쓴다 · 코드 이름을 쓰지 않는다 · 시스템을 의인화하지 않는다 · 박스 이름은 명사구 · 사용자의 언어로

## Phase 0: graft 준비

```bash
git -C "$ROOT" status --short    # 출력을 기억해 둔다 — Phase 6 에서 대조
python3 "$SKILL/bin/graft_prep.py" --root "$ROOT" --out-dir "<$OUT 의 $ROOT 상대경로>"
```

출력의 `graft` 값(`ok`·`index-built`·`absent`)을 기억해 Phase 3 에 넘긴다. `absent` 면 "graft 가 없어 실선(증명) 화살표를 만들 수 없다" 고 한 줄 알리고 계속한다. `error` 면 내용을 보여주고 멈춘다.

## Phase 1: 조사 — 그림보다 먼저

읽지 않은 것은 그리지 않는다. 추적 순서: 진입점 → 호출 경로 → 데이터 저장소 → 오류·롤백 경로.

1. `graft map` — 디렉터리 클러스터·허브로 레이어 후보를 잡는다
2. `graft ask "<대상>" --source` — 흐름의 핵심 심볼과 `file:line`
3. 박스 간 관계 후보마다 `graft callers <심볼> --json` (`--direction out` 으로 callee) — **여기서 본 노드 id(`path#symbol`)를 그대로 메모한다.** 이것이 graft 등급의 증거다
4. graft 가 못 보는 관계 — HTTP·큐·subprocess·설정 기반 연결 — 는 소스를 직접 읽는다. 호출하는 줄의 `path:line` 과 그 줄의 짧은 문자열(quote)을 메모한다
5. 코드로 "왜" 가 확정되지 않으면 ADR·`docs/`·이슈·PR 본문·`git log -p --follow <file>` 을 읽는다

대상이 코드가 아니면(개념·프로토콜·외부 서비스) 조사 대상을 문서로 바꾸되 근거는 똑같이 남긴다.

## Phase 2: 모델 작성

`$MODEL` 을 쓴다.

```json
{
  "meta": {"version": 3, "target": "<대상>",
           "summary": "<이 시스템이 무엇을 하는지 1~2문장, 쉬운 말>",
           "glossary": {"PostgreSQL": "<한 문장 풀이>"},
           "scope": ["src/"], "graft_version": "<Phase 0 version>",
           "coverage": "target", "excluded": [{"path": "src/legacy/", "why": "<왜 지도에서 빼는지>"}]},
  "views": {
    "L0": {
      "title": "<지도 이름>", "hint": "<지도를 한 문장으로>", "parent": null,
      "rules": [{"text": "<설계 규칙>", "grade": "code|record|unknown", "evidence": {}}],
      "nodes": [{"id": "api", "kind": "service", "title": "요청 받는 곳", "say": "<묶음 머리 한 줄>"},
                {"id": "route", "group": "api", "kind": "module", "title": "요청 입구", "say": "<박스에 그리는 한 줄>",
                 "detail": "<카드에만 — 2~3문장>", "code": ["src/api/routes.py", "handle"],
                 "row": 0, "col": 1, "span": 1, "paths": ["src/api/routes.py"]},
                {"id": "auth", "group": "api", "kind": "module", "title": "사용자 확인", "say": "<묶음 안쪽은 2개 이상>",
                 "row": 1, "col": 1, "paths": ["src/api/auth.py"]}],
      "edges": [{"from": "api", "to": "core", "label": "<쉬운 말>", "iface": "<iface id>",
                 "grade": "graft|code|record|unknown", "evidence": {}}],
      "ifaces": [{"id": "...", "title": "...", "from": "api", "to": "core", "transport": "python call|http|queue|subprocess|file",
                  "items": [{"sig": "<시그니처 — 코드 이름은 여기>", "desc": "<한 줄>", "ref": "path:line"}]}]
    }
  },
  "unknowns": [{"text": "...", "why": "..."}]
}
```

**사람이 읽는 칸** — 검증기가 쉬운 말·길이를 검사한다:

| 칸 | 규칙 |
|---|---|
| `meta.summary` | 필수. 이 시스템이 무엇을 하는지 |
| view `title`·`hint` | 쉬운 말 |
| node `title` | 쉬운 이름, 24칸 이하 (한글 2칸·영숫자 1칸) |
| node `say` | 필수. 하는 일 한 줄, 30칸 이하 |
| edge `label` | 쉬운 말, 14칸 이하 |
| node `kind` | 필수. `person`(사람) · `external`(외부 시스템) · `service`(서비스) · `module`(내부 모듈) · `store`(저장소) · `job`(작업). 박스 색과 범례가 된다 |
| `meta.glossary` | 글에 나오는 제품·기술 용어(`PostgreSQL`, `LangGraph`, `API`, `SSE`)마다 한 문장 풀이. 화면에서 점선 밑줄 + 풀이 |

검사에 걸리는 것: `snake_case`, `camelCase`, 경로(`src/api`, `/run`), 파일 이름(`turn.py`), 함수 호출(`handle(`), 속성 접근(`graph.astream`), 심볼(`#Parser`), glossary 에 없는 대문자 약어·대소문자 섞인 이름. `detail`·`code[]`·`rules`·`ifaces` 는 검사하지 않는다 — 카드에서 펼쳐 보는 2단계 정보다.

**빠짐없이** — `meta.scope` 안의 소스 파일(graft 파일 목록 기준)은 잎 박스 `paths` 에 들어가거나(가장 길게 일치하는 박스가 맡는다) `meta.excluded` 에 이유와 함께 빠져야 한다.

| 칸 | 규칙 |
|---|---|
| `meta.scope` | 지도가 다루는 폴더 접두사. 비우면 레포 전체 |
| `meta.coverage` | `target`(기본) — 미배정은 리포트만. `all` — 미배정이 1개라도 있으면 검증 실패 |
| `meta.excluded` | `[{path, why}]` — 파일 또는 폴더. `why` 필수 (예: "테스트 — 동작이 아니라 검사", "빌드 산출물"). 박스 `paths` 와 겹치는 파일은 박스가 맡는다 |

경로는 모두 레포 상대(`src/api/`, 앞에 `/`·`./` 없이). scope·excluded 항목이 범위 안 파일과 하나도 안 맞으면 오타로 보고 검증이 실패한다 — 0개를 세고 조용히 통과하지 않게.

**등급과 evidence** — 검증기가 이 형식으로만 판정한다:

| 등급 | 언제 | evidence |
|---|---|---|
| `graft` | Phase 1-3 에서 `graft callers` 로 직접 본 호출 | `{"from_sym": "src/api/server.py#handle", "to_sym": "src/core/engine.py#run_job"}` — 노드 id 를 **복사**. 지어내면 검증기가 강등한다. 같은 관계를 코드로도 읽었다면 `ref`·`quote` 를 함께 넣는다 (graft 판정 실패 시 code 로 강등되는 안전망) |
| `code` | 소스에서 직접 읽은 관계 (HTTP·큐·subprocess 등) | `{"ref": "src/core/engine.py:5", "quote": "requests.post"}` — quote 는 그 줄(±2)에 실제로 있는 10~40자 (8자 미만은 검증기가 거부한다) |
| `record` | ADR·PR·커밋 메시지 기반 해석 | `{"ref": "<커밋 해시 | PR#123 | docs/adr-1.md>"}` |
| `unknown` | 근거 없음 | `{}` |

작성 규칙:

- **지도는 한 장이다.** `views` 에는 view 하나, `parent` 는 `null`, `drill` 은 쓰지 않는다. 바깥에서 본 단위(프로세스·저장소·외부 시스템)를 박스로 두고, 안쪽을 보여 줄 박스는 **묶음**으로 펼친다 — 안쪽 박스에 `"group": "<바깥 박스 id>"` 를 단다
- 묶음은 자기 `row`·`col`·`paths` 를 쓰지 않는다 (안쪽 박스로 계산). 안쪽 박스 2개 이상, 묶음 안의 묶음 금지. 바깥 박스를 가리키려고 안쪽에 대역 박스를 다시 그리지 않는다 — 화살표를 진짜 박스로 잇는다
- 열은 0~4 (한 화면 폭). 흐름 순서대로 왼→오, 위→아래. 같은 칸 금지
- **화살표는 직선이고, 다른 박스·묶음을 지나면 검증기가 거부한다.** 오류가 "어느 박스를 지나는지" 말해 준다. 멀리 되돌아가는 화살표(보고·콜백)는 가장자리 열이나 빈 행으로 길을 비운다. 묶음 밖 박스를 묶음 테두리 안에 두지 않는다. 보이는 길이가 40px 보다 짧은 화살표도 거부한다 — 테두리·라벨에 묻혀 안 보이므로 두 박스(묶음) 사이를 한 칸 띄운다
- **묶음 끝 화살표는 근거가 있는 박스에서 잇는다.** 묶음(테두리)에서 나가거나 들어오는 화살표의 근거 코드(graft 심볼·인용 줄·기록 경로)가 안쪽 박스 하나의 `paths` 에 들어가면 검증기가 거부한다 — 그 박스에서 잇는다. 묶음 전체가 하는 일(예: 단계마다 상태 저장)만 묶음에서 잇고, 근거도 그걸 보여 주는 줄로 단다. 이 규칙이 동작하려면 안쪽 박스 `paths` 를 폴더보다 파일 단위로 좁게 잡는다. 화면에서는 묶음에서 나가는 화살표 출발점에 점이 찍힌다
- 모든 박스(묶음 제외)에 `paths[]` — 그 박스가 담당하는 경로 접두사. 외부 시스템은 `[]`. graft 판정은 증거 심볼이 이 경로 안에 있는지까지 본다
- `rules[]` 는 "A 는 B 를 import 하지 않는다" 같은 설계 규칙. **`graft` 등급 금지** (부재는 callers 로 증명할 수 없다)
- 격자: 흐름 방향대로 왼→오, 위→아래. 같은 칸 금지. 화살표는 직선이므로 사이에 다른 박스가 끼지 않게 배치한다
- 모든 iface 는 최소 한 edge 가 참조해야 한다
- **갈림길**: 조건에 따라 하나만 가는 화살표는 `"kind": "branch"`, `"when": "<어떤 상황이면, 쉬운 말 30칸>"`, `"when_evidence": {"ref": "path:line", "quote": "<조건이 적힌 줄>"}`. 차례로 다 부르는 화살표는 `kind` 를 쓰지 않는다. 한 박스의 갈래 화살표는 **코드가 조건을 보는 순서대로** `edges` 에 적는다 — 카드가 "위에서부터 차례로 본다" 고 보여 준다. 조건은 지어내지 않는다 — 근거가 틀리면 지도에 "미확인" 으로 나온다. 갈림길 박스를 지나는 시나리오를 갈래마다 하나씩 두면 "이 길 따라가기" 로 이어진다

### 시나리오 — 무슨 일이 어떤 순서로

지도를 읽는 사람이 가장 먼저 궁금한 것은 "무슨 일이 어떤 순서로 일어나는가" 다. 지도를 열면 첫 시나리오가 선택된 채로 열린다.

```json
"scenarios": [{"id": "form-input", "title": "화면에서 조건을 입력하면",
  "summary": "<1~2문장 — 무슨 일이 일어나는지>",
  "steps": [{"box": "bff", "title": "화면이 요청을 보냄", "body": "한 턴을 {{route}} 로 넘긴다."},
            {"box": "route", "title": "요청 접수", "body": "...", "substeps": [{"label": "신원 확인"}]},
            {"box": "stream", "title": "한 턴 진행", "body": "같은 대화를 잠그고 {{graph}} 를 돌린다."},
            {"box": "orch", "title": "갈래 고르기", "body": "...", "evidence": [{"ref": "path:line", "quote": "..."}]}]}]
```

- 시나리오 1~4개, 단계 2~7개. `id` 는 영문 소문자·숫자·`-` (주소와 버튼에 그대로 쓰인다). 첫 시나리오는 `<대상>` 흐름 그 자체. 단계는 함수가 아니라 비개발자가 이해할 단위
- **각 단계 박스로 가는 화살표가 지금까지 지나온 박스 중 하나에서 나와야 한다** (호출은 갔다 돌아오는 나무 모양이라 바로 앞 단계가 아니어도 된다). 화살표 끝이 묶음이면 그 안쪽 박스에도 통한다. 없으면 검증기가 알려 준다 — 지도에 화살표를 근거와 함께 그리거나 단계를 고친다. 화살표 없이 건너뛰는 이야기를 쓰지 않는다
- 근거는 화살표 것을 물려받는다. 화살표에 없는 사실을 말하는 단계만 `evidence` (code 등급 형식)를 단다 — 틀리면 그 단계가 "미확인" 으로 표시된다
- 본문의 `{{박스id}}` 는 박스 이름 버튼이 된다. `title` 24칸, 하위 단계 14칸, 쉬운 말 검사는 박스와 같다


## Phase 3: 검증

```bash
python3 "$SKILL/bin/validate.py" "$MODEL" --root "$ROOT" --graft-status <Phase 0 값> [--quick]
```

- **exit 1** — `integrity_errors` 의 각 줄 `— ` 뒤에 고칠 방법이 있다. 그대로 고치고 다시 실행한다. 3 회 연속 실패하면 멈추고 오류 목록을 보고한다
  - 쉬운 말 오류는 **글을 다시 쓴다.** 코드 이름을 `glossary` 에 넣어 통과시키지 않는다 (검증기가 코드 이름 키를 거부한다)
  - 길이 오류는 줄이거나 `detail` 로 옮긴다
  - 관통·테두리 오류는 박스 칸(row·col)을 옮긴다. 화살표를 지워서 피하지 않는다 — 지운 관계는 "그림에 없는 관계" 로 다시 나온다
- **exit 0** — 리포트를 읽는다
  - `downgrades`: **받아들인다.** 강등을 피하려고 근거를 바꾸지 않는다. 예외는 하나 — 사유가 "paths 밖" 이고 박스 `paths[]` 를 실제로 잘못 잡은 경우에만 paths 를 고쳐 재검증한다
  - `missing_edges`: graft 가 찾았는데 그림에 없는 관계. 의미 있는 관계면 graft 등급 edge 로 추가하고 재검증한다. 의도적으로 뺐다면 그대로 둔다 (해당 박스 카드의 "그 밖의 연결" 에 남는다)
  - `coverage`: 범위 안 파일 `total` 중 박스에 든 `covered`, 뺀 `excluded`, 폴더별 `uncovered`. 대상 모드에선 대상 밖 폴더가 미배정인 게 정상이다 — 대상 안 폴더가 미배정이면 박스 `paths` 를 고친다. `skipped` 가 있으면 graft 파일 목록이 없어 세지 못한 것이다

## Phase 3.5: 문체 재검토

검증을 통과한 모델의 사람이 읽는 칸(summary·hint·title·say·label·detail)을 문체 규칙에 비춰 **한 번** 다시 읽고 고친다. 스크립트가 못 잡는 것 — 의인화("엔진이 판단한다"), 번역투, 같은 말 반복, 박스끼리 이름이 헷갈리는 것. 고쳤으면 Phase 3 를 다시 돈다.

## Phase 4: 렌더

```bash
python3 "$SKILL/bin/render.py" "$MODEL" --root "$ROOT"
```

HTML 을 직접 쓰거나 고치지 않는다. 모양을 바꾸려면 모델을 고쳐 Phase 3 부터 다시.

## Phase 5: 렌더링 확인

`--quick` 이면 생략하고 출력에 "렌더링 미확인" 을 남긴다.

- Chrome 자동화(`mcp__claude-in-chrome__*`)가 있으면 `$OUT` 을 `python3 -m http.server --bind 127.0.0.1` 로 띄워(확장은 `file://` 을 못 연다) view 마다(`#view=<id>`) 스크린샷을 찍어 박스 겹침·라벨 충돌·박스를 관통하는 화살표·잘린 글자를 확인한다. 문제는 모델의 격자를 고쳐 Phase 3~4 를 다시 돈다. 끝나면 서버를 끈다
- 없으면 Phase 6 으로 연 뒤 사용자에게 확인을 요청한다. "열릴 것이다" 로 넘어가지 않는다

## Phase 6: 열기

`--no-open` 이 아니면:

```bash
python3 "$SKILL/bin/open.py" open "$OUT/<slug>.html"
```

출력 `opened: orca-tab|browser|none <path>`. `none` 이면 경로를 사용자에게 준다. 그다음 `git -C "$ROOT" status --short` 가 Phase 0 기록과 같은지 대조한다. 다르면 무엇이 생겼는지 보고한다.

## Phase 7: 출력

```
✓ <slug>.html   (<opened 결과>)
  근거: graft a · 코드 b · 기록 c · 미확인 d   (검증 강등 n건)
  그림에 없는 관계: m건 (박스 카드의 "그 밖의 연결")
  파일: covered/total · 제외 excluded   (미배정 폴더 상위 3개)
  시나리오: <개수>개 — <제목들>
  확인 못 한 것:
    - <unknowns 항목>
```

마지막 줄로 안내한다:

> 이 지도는 코드를 대신하지 않는다. 어디부터 어떤 관점으로 읽을지 정해주는 첫 지도다. 궁금한 건 이 세션에서 바로 물어보세요.

## 레포 전체 지도

`--all` 이거나 대상이 없을 때. 한 흐름이 아니라 **레포가 무엇으로 이루어졌는지**를 빠짐없이 그린다. Phase 0~7 은 같고 다음이 다르다.

1. Phase 1 은 `graft map` 의 디렉터리 클러스터에서 시작한다. 클러스터 하나가 박스 하나 후보, 안쪽 클러스터가 여럿이면 묶음 후보다. 박스는 15~25개가 읽히는 한계다 — 넘으면 비슷한 일을 하는 클러스터를 합친다
2. `meta.scope` 는 비우고(레포 전체) `meta.coverage: "all"` 로 둔다
3. 동작이 아닌 파일 — 테스트·설정·마이그레이션·스크립트·빌드 산출물·문서 — 은 `meta.excluded` 에 **폴더 단위로** 이유와 함께 뺀다. 동작 코드를 excluded 로 숨기지 않는다 — 넣을 박스가 없으면 박스를 만든다
4. 화살표는 박스 사이 주요 관계만 — graft `missing_edges` 가 많은 박스 쌍부터 그린다. 나머지는 카드의 "그 밖의 연결" 에 남는다
5. 시나리오는 사용자·외부가 시스템에 들어오는 주요 입구마다 하나 (최대 4개)
6. 검증이 `미배정 N개` 로 실패하면 그 폴더를 박스 `paths` 에 넣거나 excluded 에 이유와 함께 넣는다. 3 회 연속 실패 규칙은 같다

## open

모델 경로가 없으면 `$ROOT/.eli5/*.model.json` 중 가장 최근 것. 먼저 `python3 "$SKILL/bin/open.py" status --model "$MODEL"` 로 상태를 본다.

- `stale` — "지도가 코드보다 낡았다 — 다시 만들까요, 그대로 열까요?" 를 묻는다 (기본 그대로 열기). 다시 만들기는 기존 모델을 출발점으로 Phase 1 부터
- `missing` — 렌더된 지도가 없다. Phase 3 부터
- 그 외 — `python3 "$SKILL/bin/open.py" open "<html>"`

v2 모델(`meta.version` 없음)은 `render.py` 가 거부한다. "예전 형식 지도라 다시 만든다" 고 알리고 Phase 1 부터.
층이 여러 개인 v3 초기 지도(views 2개 이상·drill)도 검증기가 거부한다 — 안쪽 층을 묶음으로 옮겨 다시 만든다.

## track — 작업 진행을 지도에

코드를 읽지 않는 사람이 "에이전트가 지금 어디를 고치고 있고 어디까지 됐나" 를 지도 위에서 본다. 구현을 시작할 때 켠다.

```bash
python3 "$SKILL/bin/track.py" start --model "$MODEL"     # 표식 + 추적 화면 <slug>.track.<세션>.html
python3 "$SKILL/bin/open.py" open "<출력의 html 경로>"
```

- **고친 파일은 저절로 표시된다.** rakis 플러그인의 PostToolUse 훅이 Edit·Write 마다 그 파일을 박스에 매핑해 기록하고 화면을 다시 그린다 (박스에 "● N파일"). 지시문을 잊어도 빠지지 않는다. 어느 박스에도 안 맞는 파일은 "지도 밖 변경" 으로 보인다 — 지도가 낡기 시작했다는 신호다
- **판단 상태는 에이전트가 쓴다.** 항목 상태가 바뀔 때마다 모델 옆 `<slug>.progress.<세션>.json` 을 고치고 `python3 "$SKILL/bin/render.py" "$MODEL" --root "$ROOT" --track "$CLAUDE_CODE_SESSION_ID"` 를 부른다:

  ```json
  {"task": {"title": "<과제, 명사구>", "goal": "<왜·끝나면 무엇이 바뀌나>", "doneWhen": "<완료 조건 한 문장>"},
   "updated": "2026-10-03 22:40 KST",
   "items": [{"id": "a", "title": "<쉬운 말>", "body": "<한두 문장>", "state": "plan|now|done|blocked",
              "boxes": ["<지도 박스 id>"], "evidence": [{"text": "pytest 12 passed", "href": "<있으면 http(s)>"}]}],
   "footer": "<컨텍스트가 압축됐으면 그렇다고>"}
  ```

  - `done` 은 이 세션의 도구 결과(통과한 테스트·쓴 파일·머지된 PR)로 입증된 것만, `evidence` 필수. 시도했지만 확인 못 한 일은 `now` 나 `blocked`
  - `now` 는 최대 1개. 항목은 5~9개, 함수 하나가 한 항목이 되지 않게
  - 규칙을 어기면 화면 머리에 오류가 나오고 진행 표시는 빠진다 (고친 파일 표시는 남는다)
  - 갱신은 일의 일부다 — 채팅에 보고하지 않는다
- 화면은 15초마다 다시 읽는다. 새로 완료된 박스는 한 번 반짝인다. 머리의 "에이전트 갱신 N분 전" 이 오래되면 판단 상태가 낡은 것이다
- **끝낼 때**: `python3 "$SKILL/bin/track.py" stop --model "$MODEL"` — 표식을 지우고 자동 새로고침을 끈 마지막 화면을 남긴다

## 하지 않는 것

- 보안 검토·장애 원인 보고서를 대체하지 않는다
- 그림이 틀렸다는 지적을 받기 전에 구현으로 넘어가지 않는다 — 이 스킬의 존재 이유가 그 확인 단계다
- 조사 없이 그림부터 그리지 않는다
- graft 등급을 graft 로 보지 않고 주장하지 않는다

## 출처

- 공식 `eli5` 스킬 — [anthropics/claude-plugins-community](https://github.com/anthropics/claude-plugins-community/tree/main/eli5) (Thariq Shihipar, MIT)
- 보강 조건 — [앤트로픽의 ELI5 스킬 (desty, 2026-08-23)](https://desty.github.io/blog/60-eli5-visual-explainer/)
- 그림 글과 카드 글 분리·문체 규칙 파일·Orca 탭 열기·원자적 쓰기 — [lcalmsky/deadhd](https://github.com/lcalmsky/deadhd) (MIT, Copyright (c) 2026 lcalmsky)
- 쉬운 이름과 의미 분류·글자 칸 수(`textUnits`)·고칠 방법을 담은 오류 — [tt-a1i/archify](https://github.com/tt-a1i/archify) (MIT, Copyright (c) 2026 tt-a1i, 2025 Cocoon AI)
- 인터페이스 카드 구조 (v2 의 레이어 드릴다운은 v3 에서 묶음 펼침으로 바꿨다) — [robintech-seoul/agent-toolkit](https://github.com/robintech-seoul/agent-toolkit) `arch-explorer` (설계만 참고, 코드 미사용 — 라이선스 없음)
- 호출 그래프 — [graft](https://github.com/trailhq/Graft) (MIT)
- 설계 문서 — `docs/superpowers/specs/2026-10-02-eli5-v3-readable-map-design.md` (v2: `2026-10-01-eli5-graft-chat-design.md`)
