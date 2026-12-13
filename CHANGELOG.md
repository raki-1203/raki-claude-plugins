# Changelog

## [Unreleased]

### Added

- `wiki-ingest`: **`comment` 를 항상 채운다.** 사용자가 이유를 안 주면 수집 맥락에서 추정해 `(추정)` 을 붙인다. 이전 규정("없으면 생략")이 vault `CLAUDE.md`(필수)·`wiki-lint`(빈 칸=갭)와 어긋나, 2026-12-13 린트에서 소스 페이지 51건이 전부 이 이유로 비어 있었다 — 빠뜨린 게 아니라 스킬이 시킨 대로 한 결과였다.
- `wiki-ingest`: **새 소스가 기존 주장을 뒤집으면 옛 주장을 지우지 않고 "~날짜까지 X였다 → 이후 Y"로 남긴다** (Phase 2-6). 판정할 수 없으면 고르지 않고 `CONFLICT: A / B` 로 양쪽을 적어 사용자에게 알린다. 소스 페이지는 그 시점의 발언이라 고치지 않고 개념·프로젝트 페이지만 갱신한다. 2026-09-19 `concepts/jev.md` invite-only 반증을 손으로 이렇게 남긴 덕에 보류 결정을 되짚을 수 있었는데, 스킬에는 규칙이 없어 세션마다 덮어쓸지 남길지가 운이었다. Anthropic Knowledge Wiki 스키마(`valid_from/valid_to`·`CONFLICT`, kyopark2014/knowledge-wiki 재구현으로 확인)에서 이 부분만 가져왔고, 사실 줄마다 `[source | as-of]` 를 다는 규칙은 페이지당 소스가 여럿인 vault에선 비용이 커서 뺐다.
- `source-fetch`: **SNS 수집 브라우저를 aside로 전환하고, 이미지 신호가 없어도 항상 한 번 연다.** WebFetch·og 메타는 첫 게시물 본문만 줘서, 2026-10-21 `@_jea_hwan/post/DewSBLcEwjm` 을 "외부 링크 없음"으로 저장했는데 실제로는 `1/2` self-thread였고 **소개한 도구 주소는 2/2에만 있었다** — Phase 2.5 링크 수집이 통째로 빠졌다. 기존 규칙은 이미지 신호가 있을 때만 브라우저를 열게 해서 이 경우를 못 잡았다. aside(`mcp__aside__repl`)는 사용자 로그인 세션이라 permalink 직접 접근·`img.src` 읽기·쿠키 붙은 CDN `fetch` 가 전부 된다(실측) — Chrome 자동화의 피드 리다이렉트·`[BLOCKED]`·`read_network_requests` 우회 절차는 aside가 없을 때의 폴백으로 내렸다.
- `eli5` **빠짐없이 — 파일 커버리지와 레포 전체 지도.** v2 실측 지도가 scope 파일의 69% 만 덮었는데 아무도 몰랐다 — 지도가 일부만 그리면 그 사실이 화면에 나와야 한다. `validate.py` 가 graft 파일 목록에서 `meta.scope` 안 소스 파일을 세어, 잎 박스 `paths` 가장 긴 일치로 배정하고 `meta.excluded: [{path, why}]` 로 뺀 것과 나머지(폴더별 미배정)를 보고한다. `meta.coverage: "all"`(레포 전체 모드, `/rakis:eli5 --all` 또는 대상 없이)이면 미배정이 1개라도 있으면 실패한다. 화면 머리에 "파일 C/T · 제외 E" 원형 표시, 검증 리포트에 "지도에 없는 파일"(폴더별, 펼치면 파일)과 "일부러 뺀 파일"(이유). graft 가 찾았지만 그림에 없는 관계는 바닥 목록 대신 **해당 박스 카드의 "그 밖의 연결"** 에 상대 박스·방향별 건수로 나온다. 박스 배정 규칙은 `layout.leaf_for` 하나로 모아 추적 훅·누락 탐지·커버리지가 같이 쓴다(누락 탐지는 첫 일치에서 가장 긴 일치로 바뀜). 설계: spec 3, 1.7
- `eli5` **작업 진행 표시 — `/rakis:eli5 track`.** 코드를 읽지 않는 사람이 "에이전트가 지금 어디를 고치고 어디까지 됐나" 를 지도 위에서 본다. 고친 파일은 PostToolUse 훅이 세션 표식(`CLAUDE_CODE_SESSION_ID`)을 찾아 박스에 기록하므로 지시문을 잊어도 빠지지 않는다(표식 없을 때 실측 약 30ms, 테스트 기준 평균 80ms 미만 · 파일마다 따로 기록해 동시 편집도 빠지지 않고 · 화면 다시 그리기는 기다리지 않는다). 판단 상태(계획·진행·완료·막힘)는 에이전트가 deadhd 형식 진행 파일에 쓰고, 완료는 도구 결과 근거가 있어야 한다. 화면은 15초마다 새로고침 — 진행 카드(막힘→진행→완료→남음), 박스 테두리·표시, 묶음 위 집계, "지도 밖 변경", "에이전트 갱신 N분 전", 새로 완료된 박스 반짝임. 설계: spec 4.5
- `eli5` **화살표 정리 — 묻히는 화살표와 흐린 출발점.** 묶음이 위아래로 붙으면 그 사이 화살표가 18px 로 묻혀 안 보였다 — 줄 간격을 110 으로 넓히고 40px 보다 짧은 화살표는 검증기가 거부한다(archify 도 짧은 연결을 거부). 또 "대화 상태 저장" 처럼 묶음 테두리에서 나가는 화살표가 실제로는 안쪽 박스 하나(확정·승인)의 일이었다 — 묶음 끝 화살표의 근거가 안쪽 박스 하나의 경로에 있으면 "그 박스에서 잇는다" 며 거부하고, 진짜 묶음 전체의 화살표는 출발점에 점과 "○○ 전체에서" 를 표시한다. 시나리오 id 는 영문 소문자·숫자·`-` 로 제한(화면 버튼 구분자 보호)
- `eli5` **갈림길 — 어떤 상황에서 어디로.** 시나리오를 본 사용자가 "어떤 상황에서는 이렇게 가고 어떤 상황에서는 이리로 가는지를 알아야 한다" 고 해서, 조건에 따라 하나만 가는 화살표를 `kind: branch` 로 구분하고 쉬운 말 조건(`when`)과 그 조건이 적힌 코드 줄(`when_evidence`)을 단다. 검증기가 근거를 대조해 틀리면 그 조건을 "미확인" 으로 표시한다. 지도에는 ◆ 와 마름모 시작점, 시나리오·박스 카드에는 "여기서 갈라진다" 목록(이 이야기가 탄 갈래 ●, 다른 갈래를 타는 시나리오로 바로 이동, 마우스를 올리면 그 화살표 강조). 설계: spec 2.6
- `eli5` **시나리오 따라가기 — 무슨 일이 어떤 순서로.** 한 장 지도를 본 사용자가 "구조는 보이는데 무슨 일이 일어나는지는 모르겠다" 고 해서, 지도를 열면 대표 흐름이 선택된 채로 시작하게 했다. 지나는 박스에 번호, 쓰인 화살표 강조, 오른쪽 카드에 단계 설명(←/→, 주소로 같은 단계 공유). 단계는 지나온 박스 중 하나에서 나오는 실제 화살표로만 이어질 수 있고(호출의 나무 모양을 그대로), 검증기가 단계마다 쓰인 화살표와 근거 등급을 기록해 화면은 그 기록만 그린다. 설계: spec 2.5
- `eli5` **v3 — 코드를 안 읽는 사람이 읽는 지도.** v2 를 실제 업무 레포에 돌려 보니 박스마다 코드 이름이 들어가고(`parse → collect_population → …`), 답변 패널은 한 줄 질문에 `path:line` 25개짜리 코드 워크스루를 돌려줬다. 지도 범위도 scope 파일의 69% 만 덮었다. v3 는 독자를 코드를 직접 읽지 않는 사람으로 다시 잡았다: 박스는 종류 색 띠 + 쉬운 이름 + 하는 일 한 줄(`say`)만, 코드 이름·근거·인터페이스는 박스를 누르면 열리는 오른쪽 카드로. `validate.py` 가 사람이 읽는 칸에서 `snake_case`·`camelCase`·경로·파일 이름·호출·속성 접근을 찾아 거부하고(한글 조사가 바로 붙어도 잡도록 ASCII 경계를 쓴다), 대문자 약어·고유명사는 `meta.glossary` 에 풀이가 있어야 통과한다 — 코드 이름을 glossary 에 넣는 우회도 거부한다. 길이는 archify `textUnits`(한글 2칸)로 재서 박스 폭을 넘으면 자르지 않고 실패시킨다. 근거 등급은 "근거 보기" 토글 뒤로 보냈고 미확인만 항상 빨갛게 둔다. **질문 패널과 서버를 제거했다** — 지도는 HTML 파일 하나이고, `open.py` 가 Orca 안이면 Orca 탭, 아니면 브라우저로 연다(deadhd `open.sh` 방식). `render.py` 는 원자적으로 쓴다. 차용: [lcalmsky/deadhd](https://github.com/lcalmsky/deadhd)·[tt-a1i/archify](https://github.com/tt-a1i/archify) (둘 다 MIT). 설계: `docs/superpowers/specs/2026-10-02-eli5-v3-readable-map-design.md` 실측 지도를 본 사용자가 "안으로 들어가면 전체 흐름이 안 보인다" 고 해서 층(drill)을 없앴다 — 지도는 한 장이고 안쪽이 있는 박스는 묶음 테두리로 그 자리에서 펼친다. 배치는 \`layout.py\` 한 곳에서 계산해 그림과 검증이 같은 숫자를 쓰고, 화살표가 다른 박스·묶음을 지나면 검증기가 어느 박스인지 알려 주며 거부한다(archify \`segmentIntersectsRect\` 방식). (1단계 — 시나리오·커버리지·작업 진행 표시는 다음 단계)
- `eli5` **v2 — graft 로 근거를 기계 판정하는 지도 + 지도 옆 질문 패널.** v1 은 LLM 이 HTML 을 직접 쓰고 "확인" 등급도 스스로 매겼다 — 그림의 사실성이 LLM 의 성실성에 달려 있었다. v2 는 역할을 나눈다: LLM 은 지도 모델 JSON(레이어·박스·화살표·근거)만 쓰고, `validate.py` 가 근거를 판정하고, `render.py` 가 고정 템플릿으로 그린다. 등급 4종 — `graft`(`graft callers` 로 호출이 확인됨, 실선) / `code`(인용한 `path:line` ±2 줄에 quote 가 실제로 있음, 점선) / `record`(커밋·PR·문서 존재, 주황) / `unknown`(빨강). 확인되지 않은 주장은 자동 강등되고 사유가 지도 하단에 남는다. graft `wiring.json` 으로 **graft 가 아는데 그림에 없는 관계**도 보고한다. 질문 패널은 로컬 서버가 지도에 주입하고, 질문마다 read-only `claude -p --model sonnet`(Read/Grep/Glob + graft MCP 만)이 지도 모델과 graft 를 근거로 `path:line` 을 달아 답한다. `--resume` 으로 여러 턴, 서버를 재시작해도 대화가 이어진다. **좀비 방지**: 서버 수명을 세션이 아니라 페이지의 SSE 연결에 묶었다 — 마지막 탭을 닫으면 30초 뒤 스스로 종료하며 진행 중인 claude 프로세스 그룹까지 정리하고, 하드캡 24시간. 실측으로 찾은 함정 둘: `--allowedTools mcp__graft` 가 없으면 MCP 호출이 `permission_denied` 로 막혀 답이 "권한이 필요합니다" 로 끝나고, `--setting-sources "" --settings '{"disableAllHooks":true}'` 가 없으면 사용자 전역 hook(실측 SessionStart 6개)이 질문마다 돈다. 업무 레포에서도 추적 파일을 바꾸지 않는다 — `graft build` 가 만든 `.gitignore` 변경은 원복하고 생성물은 `.git/info/exclude` 로만 숨긴다. 설계: `docs/superpowers/specs/2026-10-01-eli5-graft-chat-design.md`
- `source-fetch`: **본문 속 참고 링크도 독립 소스로 수집**(Phase 2.5 신설, `references/link-follow.md`). SNS 게시물·뉴스레터는 대개 자기가 알맹이가 아니라 알맹이를 가리키는데, 기존에는 "무엇을 소개했다"는 사실만 raw에 남고 소개된 대상은 안 들어왔다 — 2026-09-23 `linkedin-soulai-awesome-jev` 실측: 게시물 4.4KB 중 실질 내용은 `github.com/AnotiaWang/awesome-jev` 한 줄이었고, 게시물이 주장한 가격("입력 100만 토큰당 4.2센트, 출력 무료")을 대조할 원본이 raw에 없었다. **링크를 따라간 뒤 확인하니 레포 90KB 전체에 그 주장의 근거가 없었다.** 가드 셋: `article` 타입만(repo·paper는 링크가 수백 개 — `awesome-jev`에 돌리면 인덱싱된 488개가 전부 대상), 깊이 1 고정(순환 탐지 불필요), 부모당 수집 8개 상한(`fanout-limit`). 분류는 "읽을거리 하나를 가리키는 링크만" — 구독처(`t.me`·채널홈·프로필)·루트 랜딩·플랫폼 내부·정적 에셋 제외하되 **애매하면 수집**한다(잘못 수집한 raw는 폴더 하나 지우면 끝이지만 잘못 제외한 링크는 아무도 눈치채지 못한다). 제외한 링크도 사유와 함께 `meta.json`의 `references`에 전부 남기고, 자식에는 `referenced_by`로 역링크. 자식은 독립 slug·독립 `meta.json`을 가지므로 `wiki-ingest` 수정 없이 전수 스캔에 그대로 잡힌다. `--no-follow` 로 기록만 하고 수집은 끌 수 있다. 함께 기록한 함정: **`lnkd.in/p/{code}` 는 `curl -I -L` 에 `Location` 이 오지만 `lnkd.in/{code}` 는 안 온다** — 인터스티셜 HTML을 GET해 대상 URL을 긁어야 하고, 모르면 링크 해석 단계에서 그냥 실패한다.
- `wiki-query`: 판정형 질문("왜 뺐어", "지금 뭐 써?", "X 도입할까?")이면 `index.md` 보다 먼저 `verdicts.md` 를 읽는다. 판정이 있으면 "이미 판정됨"에서 답변을 시작해 모르고 재검토를 시작하는 것을 막고, `기각`(안 써보고 내린 판단)과 `제거`(써보고 내린 판단)를 구분해 전한다 — 재검토 가치가 다르기 때문. 판정이 없으면 "이력 없음"을 명시하고 일반 답변형으로 계속한다.
- `wiki-wrap-up`: 도구·접근 판정을 vault 루트 `verdicts.md` 색인에 기록. 판별 3조건(이름 붙는 대상 / 채택·기각·제거로 떨어짐 / 근거 페이지 존재)을 만족할 때만 올린다. 근거 본문은 상세 페이지에 그대로 두고 색인에는 한 줄과 링크만 둔다. 근거: WikiSkill(arXiv:2608.27454) `skill-impact.md` 대조 — `docs/superpowers/specs/2026-09-09-verdict-register-design.md`
- **Threads 작업 프롬프트 자동 라우터** — `UserPromptSubmit` hook이 요청 유형을 결정론적으로 분류해 7개 원문 중 하나만 `additionalContext`에 주입한다. 모호한 요청은 기존 동작을 유지한다.
- Orca `worker-start`와 `worktree create --agent claude`에 Main 세션 model/provider 상속 bridge 추가

### Fixed

- `source-fetch`: **2MB 넘는 repo 의 NotebookLM 분할 업로드가 전부 실패하던 문제.** 분할 조각을 `/tmp` 에 두는데 macOS `/tmp`·`/var` 는 심볼릭 링크라 `notebooklm source add` 가 `Path is a symlink` 로 거부한다. 실패 JSON 의 `.source.id` 가 `null` 이라 다음 `source wait null` 이 엉뚱한 오류를 내서 원인이 가려졌다(2026-10-21 5MB~16MB repo 4건 실측). 임시 폴더를 `pwd -P` 로 실제 경로로 풀고, `source add` 실패를 바로 잡도록 했다.
- `test.sh`: index.md 일관성 검사가 **리다이렉트 stub 을 미등록으로 오탐**하던 문제. 같은 문서가 두 슬러그로 중복 수집되면 내용을 한쪽으로 병합하고 남은 쪽은 stub 으로 남긴 뒤 index.md 에서 내린다 — 파일을 지우면 `raw/` 의 `meta.json` 이 그대로라 다음 `wiki-ingest` 가 페이지를 되살리기 때문이다(불변 계층). 즉 미등록이 **의도된 상태**인데 테스트가 이를 몰라 실패시켰고, 2026-09-19 `awesome-vibe-invest` 병합 이후 **pre-push 훅이 이 레포의 모든 push 를 막고 있었다**. 본문의 폐기 마커(`> **이 페이지는 폐기됐다.`)가 있는 페이지는 검사에서 제외하고 제외 건수를 출력한다.
- `meeting-digest`: Phase 5 가 `wiki/projects/{project}.md` 의 `## Meetings` 만 갱신하고 **`wiki/projects/{project}/회의록.md` 색인 허브는 건드리지 않던 문제**. 같은 링크를 두 곳에서 유지하는 구조인데 한쪽만 자동이라 다른 쪽이 조용히 썩는다 — 국민카드 허브는 **2026-07-08 이후 갱신이 끊겨 회의록 50건 중 28건이 빠진 채 두 달 넘게 방치**됐고(데일리미팅 11건·스프린트 리뷰 5건·보안성심의·지식저장소 등), 수동으로 두 건만 들어가 있어 겉보기에는 살아 있는 색인으로 보였다. Phase 5 에 허브 갱신 단계를 신설했다 — **존재할 때만** 갱신(없으면 만들지 않음), 프로젝트 페이지와 달리 **시간순 오름차순 제자리 삽입**, frontmatter `description` 의 건수 표기도 함께 갱신. Phase 6 출력과 에러 표에도 반영. 함께 기록한 함정: **macOS 파일명은 NFD·문서 안 한글은 NFC** 라 `os.listdir` 결과와 문서에서 파싱한 링크를 그대로 비교하면 한글 항목만 불일치하고 ASCII 항목은 매칭돼 오진하기 쉽다. 대조 전 `unicodedata.normalize('NFC', …)` 필수.
- `source-fetch`: Threads의 `N/M` 배지를 이미지 캐러셀로 단정하던 문제. 실제로는 작성자가 연달아 올린 **N개의 독립 게시물(self-thread)** 인 경우가 흔해 스와이프·방향키로 넘길 대상이 아예 없고, 캐러셀 전제로 접근하면 12가지 우회를 시도해도 전부 실패한다. `references/fetchers.md` 규칙 4가 이때 "미확보" 조기 이탈을 허용해 **본문 11개 중 1개만 수집하고 종료**했다(2026-09-17 `@choi.openai/post/DdV8yzpD-BQ` 실측). 규칙 4를 판별 우선으로 바꾸고 "Threads self-thread" 섹션 신설 — API 판별(`carousel_media` vs `self_thread_info`), permalink 리다이렉트 회피(피드에서 링크 클릭), 답글 영역에 2~N번이 전부 렌더된다는 사실, CDN 원본은 `javascript_tool` 차단을 우회하지 말고 `read_network_requests`로 받을 것(추적은 첫 호출부터 시작), `ig_cache_key` base64 디코드로 이미지↔게시물 매핑.
- `wiki-lint`: `confidence` 누락을 데이터 갭으로 잡으면서 같은 파일의 v3 스키마 검사는 `confidence` 를 금지하던 자기모순 제거. 스캔 대상에 `wiki/projects/`·`wiki/meetings/` 추가(레거시 `projects/` 만 있어 현재 vault의 22개 페이지가 통째로 빠졌다). `meeting`·`deliverable` 이 정당하게 비우는 필드를 갭으로 오탐하지 않도록 타입별 예외표 추가.
- `wiki-ingest`: `description` "20자 이내" 규정 폐기. vault 실측 중앙값 65자이고 20자 이하는 5%뿐이며, 규정을 어긴 쪽이 실제로 유용했다. 색인 한 줄이 "페이지를 열지 말지"를 판단하게 해야 한다는 요구로 교체.

## [3.15.0] — 2026-08-24

### Added

- **`eli5` 스킬** — 코드·구조를 큰 그림과 적은 글의 단일 HTML 파일로 설명한다. 구현 전에 에이전트가 파악한 구조를 사람이 눈으로 검토하는 단계용.

  앤트로픽 공식 `eli5`([anthropics/claude-plugins-community](https://github.com/anthropics/claude-plugins-community/tree/main/eli5), Thariq Shihipar, MIT, 2026-08-21)를 그대로 쓰지 않은 이유: 공식판 `SKILL.md`는 **본문이 두 문장**이라 조사 지시도 검증 절차도 없다. 잘 정돈된 상자와 화살표는 정확하다는 인상을 주지만, 사실성은 무엇을 읽고 그렸는지에만 달려 있다.

  더한 것은 세 가지다.

  | 단계 | 강제하는 것 |
  |---|---|
  | Phase 0 조사 | 그림보다 먼저 코드·설정·문서·`git log`를 읽고 **"그림 요소 / 근거 / 등급" 표**를 만든다. 등급은 확인(코드에서 직접) · 해석(PR·이슈 근거 추론) · 미확인 |
  | Phase 1 생성 | 3등급을 CSS 클래스 색으로 구분(인라인 색 금지 — 테마 전환에 반응 안 함), 주장마다 `file:line`, 마지막 섹션은 "확인 못 한 것" |
  | Phase 2 검증 | **두 종류를 모두** — 구조·렌더링(브라우저로 실제 열어 잘림·겹침 확인)과 의미(조사 표와 그림 역대조). 표에 없는 상자는 지어낸 것이므로 삭제 |

  `--quick`으로 의미 검증을 건너뛸 수 있으나 출력과 HTML 양쪽에 미검증 표시를 남긴다.

  근거: [desty 블로그 60번](https://desty.github.io/blog/60-eli5-visual-explainer/)의 보강 조건 5개, [tt-a1i/archify](https://github.com/tt-a1i/archify)의 이단계 검증·CSS 클래스 색상 규칙.

## [3.14.1] — 2026-08-10

### Fixed

- **v3.14.0이 `--logprob-threshold -0.5`의 근거를 과장했다. 정정한다.** 회의 2건(2026-06-12 상담지원 워크샵 3구간 / 2026-08-07 자체 스프린트 리뷰 2구간)으로 재현 검증한 결과 **재현되지 않았다**.

  | 클립 | prod (-0.5) | 기본 (-1.0) | 우세 |
  |---|---|---|---|
  | A 600s | x55 / 100% | x55 / 100% | 무승부(둘 다 붕괴) |
  | A 2400s | x2 / 8.29% (1013자) | x2 / 8.41% (1142자) | **기본** |
  | A 4200s | x55 / 89.8% | x55 / 100% | prod |
  | B 300s | x22 / 38.6% | x22 / **34.3%** | **기본** |
  | B 1200s | x44 / 76.9% | x44 / **71.8%** | **기본** |

  5구간 중 3구간에서 기본값이 근소 우위였다. v3.14.0은 회의 **1건**에서 관찰된 것을 일반 사실처럼 적었다. 코드 동작은 그대로 두되(교체 근거도 약하다) 주석의 확신 수준을 낮췄다.

### Notes — 재현 검증 결과 (회의 3건 8구간 누적)

- **`--compression-ratio-threshold` no-op은 확정** — 8/8 구간에서 prod와 출력 바이트 동일. v3.14.0의 플래그 제거는 안전하다.
- **`--condition-on-previous-text False`는 근거가 더 강해졌다** — 8/8 구간에서 되돌리면 반복률 100%. 최악은 스프린트리뷰 5분 지점의 **최장반복 x873, 4282자 전부 환각**.
- **현행 파이프라인이 회의에 따라 크게 깨진다** — 새로 측정한 5구간 중 4구간에서 반복률 38~100%. `한국어 자막을 통해` ×44 같은 유튜브 자막 클리셰 루프가 나온다. 원본 기준 무음 비율은 0~7%라 **디지털 무음이 원인은 아니며, 검증된 설명은 아직 없다.**
- **Qwen3-ASR-1.7B 우위는 재현됐고 격차가 커졌다** — 같은 5구간에서 유효 전사량 2072 → 5043자(**+143%**). v3.14.0 시점 +31%보다 훨씬 크다.
- **v3.14.0의 "1.7B는 `--context` 유출 0건"도 틀렸다** — 한 클립만 보고 내린 결론이었다. 새 5구간 중 **2구간에서 유출**됐다(A 600s 6건, B 300s 4건). 유출은 모델 크기 문제가 아니라 어려운 구간에서 드러나는 Qwen `--context` 일반 위험이다. whisper `--initial-prompt`는 8/8 구간 유출 0건.

## [3.14.0] — 2026-08-08

### Fixed

- **`transcribe.sh`의 환각 억제 플래그 5개 중 3개가 아무 일도 안 하고 있었다.** 제거해도 출력이 바이트 단위로 동일함을 확인했다(국민카드 2026-06-17 워크샵 90분 지점 300초 클립, `diff` 완전 일치).

  | 제거한 플래그 | 이유 |
  |---|---|
  | `--no-speech-threshold 0.6` | mlx_whisper 기본값과 동일 → no-op |
  | `--compression-ratio-threshold 2.0` | 기본 2.4로 되돌려도 3구간 출력 완전 동일 → no-op |
  | `--hallucination-silence-threshold 2` | `transcribe.py`의 `if word_timestamps:` 블록 안에 있어 `--word-timestamps True` 없이는 **dead code** |

  "환각을 5중으로 막고 있다"는 착시만 걷어낸 것이고 동작 변화는 없다.

- **남은 2개는 실측으로 필수임을 확인.** `ablate_flags.sh`로 3구간(10·40·90분 지점) × 300초 × 6구성을 돌린 결과, 되돌리면 붕괴한다 — 최장 연속 반복 / 반복률:

  | 구성 | 600s | 2400s | 5400s |
  |---|---|---|---|
  | 현행 | x3 / 3.3% | x8 / 28.6% | x2 / 5.6% |
  | `--logprob-threshold`를 -1.0(기본)으로 | **x55 / 64%** | x8 / 28.6% | **x55 / 93%** |
  | `--condition-on-previous-text`를 True(기본)로 | x10 / 36% | x1 / 28.9% | **x74 / 100%** |

  5400s의 기본 구성은 반복률 100% — 2002자가 전부 환각이다. 근거를 스크립트 주석에 실측치로 박아뒀다.

### Added

- **STT 벤치·ablation 스크립트 4종** (`skills/meeting-digest/scripts/`). v3.7.0에서 제거했던 벤치를 되살리되 비교 대상을 Qwen3-ASR로 바꾸고, 품질 지표를 CER에서 **환각 루프 탐지**로 교체했다.

  - `bench_stt.sh` — mlx-whisper large-v3 vs Qwen3-ASR 1.7B/0.6B. 세 엔진 모두 production과 동일한 ffmpeg 전처리를 거친 같은 wav로 비교하고, 도메인 용어 힌트도 동등 투입(whisper `--initial-prompt` ↔ qwen `--context`). Qwen은 `/tmp/.qwen3-bench-venv`에 자동 격리 설치 — **torch/transformers를 안 끌어온다**(mlx+numpy+regex+hf-hub만)라 v3.10.0의 torch 제거 결정과 충돌하지 않는다.
  - `ablate_flags.sh` — 억제 플래그 leave-one-out 측정.
  - `bench_repeat.py` — 최장 연속 반복·반복률·고유 4-gram 비율.
  - `bench_cer.py` — 문자 불일치율 (v3.7.0 것 재사용).

### Notes

- **CER은 STT 품질 판정에 쓸 수 없다.** 이번 실측에서 CER은 Qwen3-1.7B를 기준 대비 59% "오류"로 표시했지만, 실제로는 기준인 whisper 쪽이 그 구간을 `그 다음 / 그런 / 그가 / 그의 아들이 ×3`으로 파괴한 것이었다. 서로 독립인 세 엔진(whisper 기본설정·Qwen 1.7B·Qwen 0.6B)이 같은 내용(`데이터 파이프라인이 있어야 되거든요`, `테이블에 대한 메타 정보가 쌓여야 되고`)으로 수렴해 실재 발화임이 확인됐다. `SKILL.md`에 경고를 남겼다.

- **엔진 교체는 아직 안 했다.** Qwen3-ASR-1.7B가 far-field 3구간 모두에서 유효 전사량 +31%(2794 → 3665자)에 환각 루프도 없지만 **4.6배 느리다**(147분 회의 10분 → 47분). Apache 2.0이라 라이선스 제약은 없다. 판단 보류.

- **Qwen3-ASR-0.6B는 부적합.** `--context`로 넣은 도메인 용어가 전사문에 그대로 유출된다(`그 다음에 이제 전 에이전트 아키텍처 인터페이스 파이프라인 …`). 1.7B와 whisper는 유출 0건.

## [3.13.1] — 2026-08-06

### Fixed

- **NotebookLM enrich가 항상 실패하던 경쟁 상태 수정.** `source add`는 업로드만 하고 반환하는데, 소스가 `status: preparing`인 상태에서 `generate report`를 부르면 서버가 CREATE_ARTIFACT에 null을 반환해 `Error: Report generation is unavailable`로 죽었다. enrich 절차에 `source wait` 단계가 처음부터 없었다.

  - `generate --wait`로는 해결되지 않는다 — `--wait`는 *생성* 완료를 기다리지 *소스 처리*를 기다리지 않는다.
  - 실측 A/B (동일 4.5MB PDF, 같은 노트북): `preparing`에서 ❌ / `source wait` 후 `ready`에서 ✅. 대기 비용은 **2.6초**였다.
  - 수정: `source add --json`으로 id를 수집해 생성 전에 전부 `source wait --timeout 300`. 타임아웃·실패 시 노트북을 정리하고 enrich만 건너뛴다(기존 skip 정책 유지).
  - 에러 문구가 "unavailable"이라 기능 차단·계정 게이팅으로 오해하기 쉬워, `enrich.md`에 실측 A/B 표와 함께 경고를 박아뒀다.

- **사내망(TLS 가로채기) 환경에서 enrich가 SSL 오류로 죽던 문제 대응.** KT 사내망은 TLS를 가로채며(리프 발급자 `CN=Kt Corporate Forward Trust CA ECDSA`), `curl`은 macOS 키체인 덕에 통과하지만 Python은 certifi만 봐서 실패한다. CLI는 이를 **"Cookies may be expired"로 잘못 안내**한다.

  - 원인이 두 겹이다. **CA 번들만으로는 안 고쳐진다** — 번들을 넣으면 에러가 `self-signed certificate` → `Missing Authority Key Identifier`로 바뀔 뿐이다. Python 3.13이 `VERIFY_X509_STRICT`를 기본 활성화하는데 KT CA 인증서에 RFC 5280의 SKI/AKI 확장이 없기 때문. 실측 5개 Google 호스트 × strict on/off에서 **ON 전부 실패 / OFF 전부 통과**, Python 3.12는 정상.
  - 수정 1: `enrich.md` 사전 조건에서 `~/.config/rakis/corp-ca-bundle.pem`이 있으면 **스킬 실행 중에만** `SSL_CERT_FILE`로 export(셸 전역 설정 아님). 번들 생성 절차도 문서화.
  - 수정 2: `commands/setup.md`의 notebooklm-py 설치를 **`--python 3.12`로 핀 고정**하고 제거 금지 사유를 명시.
  - 사내망 밖에서는 무해하다 — 번들은 certifi를 그대로 포함하고, 파일이 없으면 export 자체가 일어나지 않는다.
  - 참고: `uv` 자체도 같은 MITM에 막히므로(`invalid peer certificate: UnknownIssuer`) 설치 시 `--system-certs`가 필요하다.

## [3.13.0] — 2026-07-31

### Removed

- **NotebookLM enrich에서 `study-guide`·`mindmap` 생성 제거. briefing만 남긴다.** vault 실측(raw 소스 108개 / enrich 72개) 근거:

  | 산출물 | 생성 | 위키가 인용 | 판정 |
  |--------|-----:|-----------:|------|
  | briefing | 73 | 23 (32%) | 유지 |
  | study-guide | 73 | 21 (29%) | 제거 |
  | mindmap | 73 | 11 (15%) | 제거 |

  - **study-guide**: 분량의 **35.6%가 퀴즈(18.8%)와 서술형 질문(16.8%)** — 학습 장치지 위키 콘텐츠가 아니다. 26.7%는 briefing과 중복이고, 고유하게 쓸모 있는 건 용어 사전 21.2%뿐이었다.
  - **mindmap**: 어휘의 41%가 briefing에 없어 정보 자체는 중복이 아니다. 다만 인용률 15%로 워크플로에 읽는 단계가 없었다. 정보가 있어도 소비되지 않으면 비용만 남는다.
  - 참고로 **enrich 유무는 위키 페이지 품질을 가르지 못했다** (평균 3,210자 vs 3,113자, enrich 없는 `multica-ai-multica`가 상위권 / enrich 있는 `talecoco-com`이 하위권). briefing을 남긴 이유는 "품질을 올려서"가 아니라, 수백만 토큰 repomix에서 직접 읽어선 못 건질 사실(9-Wave 파이프라인·-15 LUFS·`ClipChannelGroupVectorSerializer` 등)을 뽑아주기 때문이다.
  - 부수 효과: 소스당 NotebookLM 생성 호출이 3회 → 1회로 줄어 수집 시간이 짧아진다.

### Changed

- `wiki-ingest`: 소스 페이지 작성 절차에서 study-guide 기반 "연관 질문" 섹션 제거. 과거 수집분에 남아 있는 산출물은 참고 가능하다고 명시.
- `source-fetch`: `--hint`는 이제 briefing에만 적용(mind-map `--append` 미지원 관련 주석 삭제). Mock 모드도 briefing 스텁만 생성.

## [3.12.0] — 2026-07-31

### Removed

- **graphify 의존성 전면 제거.** 실측 결과 위키 질의에서 index.md 폴백보다 나빴다.
  - 검증 방법: vault 전체(231 파일 / 162,677 단어)를 풀 리빌드해 1,430 노드·2,464 엣지·85 커뮤니티의 최신 그래프를 만든 뒤 동일 질의로 비교했다. "그래프가 오래돼서 그렇다"는 가설을 먼저 배제했다.
  - **실패 원인 ①** 시작 노드 선택이 라벨 부분문자열 매칭이라, 한국어 일반명사(`자동화`, `파이프라인`)가 무관 도메인의 긴 서술형 노드에 먼저 걸린다. "쿠팡파트너스 쇼츠 파이프라인" 질의가 `shopping-shorts` 페이지를 두고 국민카드 회의록만 반환했다.
  - **실패 원인 ②** BFS depth-3이 50~100 노드로 퍼진 뒤 같은 naive 점수로 정렬돼, 실제 관련 노드가 고차수 허브에 밀린다. 시작 노드가 정확했던 질의("Nextcloud 동기화 데이터 손실")조차 상위 출력에 해당 페이지가 하나도 없었다.
  - 노드가 늘수록 ①의 오탐 표면이 넓어지므로, **그래프를 최신화할수록 결과가 나빠지는** 구조였다.
  - 부수 효과: vault에서 빌드 산출물 500개(7.2MB)가 사라져 Nextcloud 동기화 대상이 줄었다.
- **`/rakis:wc-cp-graph`** — 워크트리 간 graphify 산출물 복사 전용 커맨드. 대상이 사라져 삭제.

### Fixed

- **`/rakis:setup`이 설치된 도구를 절대 업그레이드하지 않던 문제.** 문서는 "재실행하면 `--upgrade`로 최신화된다"고 했지만, 로직은 "모든 항목 ✓이면 단계 3을 건너뛰고 단계 6으로"였다. `command -v`가 통과하는 한 설치 명령이 한 번도 실행되지 않는다.
  - 실제 피해: `notebooklm-py` 0.3.4가 4개 마이너 버전 뒤처진 채 방치됐고, 그 사이 Google이 NotebookLM 도메인을 옮기면서 인증이 조용히 깨졌다. 0.3.4는 `notebooklm.google.com`을 호출하고 `notebook.google.com` 쿠키를 필터에서 제외해, 리다이렉트 후 OSID가 없어 로그인 페이지로 튕긴다. 재로그인·프로필 초기화로는 절대 해결되지 않는다.
  - 조치: **단계 2.5 신설** — 빠진 게 없어도 `uv tool upgrade --all`을 항상 실행. brew 패키지는 매번 돌리면 setup이 몇 분씩 걸려 제외(누락 시에만 설치). 단계 2에서 현재 버전을 기록해 단계 9 요약에 `0.3.4 → 0.7.3` 형태로 표기.
- **`test.sh`가 노트북을 고아로 남기던 문제.** UUID 추출 `grep -oE`에 `head -1`이 없어, notebooklm-py 0.7.3이 `create` 출력에 추가한 `Tip: ... run 'notebooklm use <id>'` 줄까지 잡아 `NB_ID`에 개행이 섞였다. 그 값으로 `notebooklm use`를 부르면 실패 → `set -e`가 스크립트를 죽여 정리 단계가 실행되지 않는다. 2026-04-21자 잔해까지 확인됨.

### Changed

- `wiki-query`: 폴백이던 index.md 경로를 기본 경로로 승격. 탐색형(1-A-2)은 프로젝트 컨텍스트와 index.md `description`을 대조해 직접/간접/잠재 3분류하고, `related:`를 **한 단계만** 따라간다(허브 경유 오염 방지). 관계성 질문은 양쪽 `related:`의 교집합을 쓰고, 교집합이 비면 연결을 지어내지 말고 "위키상 직접 연결 없음"으로 답한다. 보완 수단은 본문 grep.
- `wiki-ingest`·`wiki-wrap-up`·`wiki-lint`·`wiki-init`: 각 스킬 말미의 그래프 빌드/업데이트 안내 단계 삭제.
- `migrate-v3`: v3 풀 빌드 단계 삭제. 레거시 `graphify-out/` 정리 안내만 남김.
- `/rakis:setup`: 의존성 목록에서 graphify 제거.
- `test.sh`: `test_graphify()` 및 `./test.sh graphify` 타깃 삭제.

## [3.11.0] — 2026-07-21

### Changed

- **`source-fetch`가 SNS·랜딩페이지 첨부 이미지를 확인하도록 함**. WebFetch는 텍스트만 추출해 수익 인증 스크린샷·헤드라인 배너·계정 캡처 등 이미지 전용 정보(수치, 증거와 주장의 모순)를 놓치는 문제가 있었다.
  - `references/fetchers.md`: "첨부 이미지 확인(SNS·랜딩페이지 필수)" 섹션 추가 — 이미지 존재 신호 확인 → Chrome 브라우저 자동화로 스크린샷 → `raw/{slug}/images/`에 저장 → `source.md`에 반영하는 절차 명시. 텍스트만으로 "콘텐츠 없음" 판단 금지.
  - "LinkedIn / X (Twitter)" 섹션을 "LinkedIn / X (Twitter) / Threads / Facebook"으로 확장, `platform` 메타에 `threads`·`facebook` 추가.
  - `SKILL.md` Phase 2 요약에 이미지 확인 필수 문구 추가.

## [3.10.0] — 2026-07-13

### Changed

- **`meeting-digest` 화자 분리 엔진을 pyannote.audio(PyTorch) → senko(Apple 네이티브 CoreML)로 교체**. HF 토큰·gated 모델 약관 동의가 사라져 활성화 장벽 제거, torch(~2GB) 대신 CoreML로 경량화, M3 기준 1시간 오디오 ~7.7초로 대폭 빠름.
  - `scripts/diarize.py`: `senko.Diarizer(device='auto')` 사용으로 재작성. merge 로직(`assign_speakers`/`relabel`/`to_speaker_text`)은 그대로 유지 — senko `merged_segments`(`SPEAKER_01` 문자열)를 시간 겹침으로 `transcript.json` 세그먼트에 배정. ffmpeg는 16kHz mono **16-bit** wav로 변환(senko 입력 규격). torch/soundfile 의존성 제거. HF 토큰 로직(exit 5)·`--num-speakers`·`--hf-token` 인자 제거(senko는 화자 수 자동 추정).
  - `scripts/diarize.sh`: `PYTORCH_ENABLE_MPS_FALLBACK` 제거(torch 미사용).
  - `SKILL.md`(1.3.0 → 1.4.0): Phase 3.5 실행 조건에서 HF 토큰 요건 삭제(venv 존재만 확인). `--speakers` 옵션 제거. exit 5 처리 삭제.
  - `/rakis:setup` 단계 6.5: `uv venv --python 3.13` + `uv pip install senko`로 변경, HF 토큰/gated 약관 안내 삭제.

## [3.9.0] — 2026-07-13

### Added

- **`meeting-digest` 화자 분리(diarization) 추가** — 회의록에 "누가 말했는지" 실제 화자 라벨을 붙임 (기존엔 문맥 추측만 가능).
  - `scripts/diarize.py`: pyannote.audio 4.x(`pyannote/speaker-diarization-community-1`)로 화자 구간 추출 → `transcript.json` 세그먼트와 시간 겹침으로 라벨 배정 → `transcript.speakers.{txt,json}` 생성. `--self-check`로 배정 로직 단위검증.
  - `scripts/diarize.sh`: 격리 venv(`~/.local/share/rakis/diarize-venv`) 호출 wrapper. venv 없음 → exit 2, 토큰 없음 → exit 5.
  - 격리 venv(Python 3.12)에 pyannote 설치 — 시스템 mlx_whisper(3.14) 환경과 분리. torchcodec/ffmpeg 버전 불일치는 ffmpeg CLI→soundfile waveform 직접 로드로 우회(pyannote 공식 권장 경로).
  - `SKILL.md`(1.2.0 → 1.3.0): Phase 3.5 화자 분리 단계. venv+HF 토큰 있으면 **자동 실행**, 없으면 조용히 건너뜀(회의록은 정상 생성). `--speakers N`(화자 수 힌트)·`--no-diarize` 옵션. Phase 4는 `transcript.speakers.txt` 우선 사용.
  - `/rakis:setup` 단계 6.5: 화자 분리 venv 설정(선택, opt-in) + HF 토큰/gated 모델 약관 동의 안내.

## [3.7.0] — 2026-06-09

### Changed

- **`meeting-digest` 전사 엔진을 `faster-whisper`(whisper-ctranslate2) → `mlx-whisper`(Apple MLX)로 교체**. M4 Pro 실측에서 동일 large-v3 가중치 기준 ~11.5배 빠름(180s 클립: 177.5s → 15.5s, RTF 0.99 → 0.086), RAM도 더 적고 품질 동급.
  - `transcribe.sh`: `mlx_whisper` 호출로 재작성. short name(large-v3, medium…) → `mlx-community` HF repo 자동 매핑. `--output-name transcript`로 `transcript.{txt,json,srt}` 직접 생성. `--compute-type` 인자는 하위호환용으로 받되 무시.
- **`/rakis:setup` 의존성 `whisper-ctranslate2` → `mlx-whisper`** (`command -v mlx_whisper`, `uv tool install --upgrade mlx-whisper`).
- **`/rakis:help`, `SKILL.md` 문구를 mlx-whisper 기준으로 갱신** (SKILL version 1.0.0 → 1.1.0).
- **회의록 frontmatter에 `title`/`type: meeting` 추가** (Phase 4 형식 + 작성 규칙). vault frontmatter 검증(title/type 필수) 통과.

## [3.6.0] — 2026-05-12

### Added

- **`meeting-digest` 스킬 추가**: 회의 녹음 파일을 받아 faster-whisper(`whisper-ctranslate2`)로 한국어 전사 후 LLM이 구조화된 회의록(안건/주요 논의/결정사항/액션 아이템/미해결 이슈)으로 정리해 Obsidian vault에 저장.
  - 호출: `/rakis:meeting-digest <audio> --project <name> [--title ...] [--date ...] [--model large-v3|medium] [--attendees ...]`
  - 저장 구조 (프로젝트별):
    - `raw/meetings/{project}/{date}-{slug}/audio.{ext}` (원본 immutable)
    - `raw/meetings/{project}/{date}-{slug}/transcript.{txt,json,srt}` (전사)
    - `wiki/meetings/{project}/{date}-{slug}.md` (구조화 회의록)
  - `wiki/projects/{project}.md` 가 있으면 "## Meetings" 섹션에 회의록 링크 자동 추가
  - `transcribe.sh` 래퍼 스크립트로 whisper-ctranslate2 호출 (compute_type=int8, Apple Silicon 친화)
- **`/rakis:setup` 의존성에 `whisper-ctranslate2`, `ffmpeg` 추가**. 첫 실행 시 large-v3 모델 ~3GB 다운로드됨을 안내.
- **`/rakis:help` 에 meeting-digest 상세 블록 추가**.

## [3.5.2] — 2026-05-06

### Fixed

- `source-fetch` enrich 단계에서 대용량 repo(repomix.txt > 1.9MB)의 NotebookLM 업로드가 자동 분할되지 않던 문제 수정.
  - 기존: `enrich.md` "실행 순서"는 단일 업로드만 시도. "대용량 소스 분할" 섹션은 별도 문서로 존재했지만 자동 분기 없음 → 2MB 초과 시 400 Bad Request.
  - 수정: `repo` 분기에서 `stat`으로 사이즈 확인 → 1.9MB 초과 시 `split -b 1800k`로 자동 분할 + `.txt` 확장자 부여(NotebookLM "Unknown" 타입 회피) 후 순차 업로드.
  - macOS/Linux 양쪽에서 동작하도록 `stat -f%z` / `stat -c%s` fallback.

## [3.5.1] — 2026-04-30

### Changed

- `wc-cp-graph` 커맨드 정리: tracked 파일(`CLAUDE.md`, `.claude/settings.json`) 복사 단계 제거.
  - **이유**: 두 파일은 git에 tracked되어 있어 worktree 생성 시 브랜치에서 자동으로 함께 복사된다. 메인에서 덮어쓰면 브랜치별 차이가 사라지는 부작용이 있었음.
  - 대신 `graphify` PreToolUse 훅이 들어있는 **gitignored** 파일 `.claude/settings.local.json` 복사 단계 추가.
- 결과: worktree 생성 후 `/rakis:wc-cp-graph` 한 번이면 graphify 자동 사용 환경(`graphify-out/` + PreToolUse 훅)이 셋업됨.

## [3.5.0] — 2026-04-24

### Changed (⚠️ BREAKING)

- **Vault 경로 탐지 로직에서 iCloud default fallback 제거.** `OBSIDIAN_VAULT_PATH` 환경변수가 **필수**가 됐다. 미설정 시 모든 위키 스킬(`wiki-query`, `wiki-lint`, `wiki-ingest`, `wiki-wrap-up`, `source-fetch`)이 에러 메시지 출력 후 중단한다.
  - **이유**: 기존에는 env 누락 시 하드코딩된 iCloud 경로로 silent fallback 되어, vault 위치를 옮긴 사용자(iCloud → Nextcloud/Dropbox/로컬) 가 알아차리지 못한 채 구경로에 쓰는 사고 가능성이 있었음. "fail fast, fail loud" 원칙으로 전환.
  - **마이그레이션**: `~/.zshrc` 또는 `~/.bashrc` 에 `export OBSIDIAN_VAULT_PATH="$HOME/your/vault/path"` 추가 후 `source ~/.zshrc`. 대부분 사용자는 이미 설정돼 있어 영향 없음.
- `wiki-init` 스킬의 인터뷰 질문에서 "기본값 (iCloud Obsidian)" 문구 제거. 빈 입력 시 기본값으로 진행하지 않고 재질문.
- `README.md` setup 섹션 수정: env 필수임을 명시.
- `test.sh` 에서 `VAULT="${OBSIDIAN_VAULT_PATH:-...}"` 패턴 제거하고 env unset 시 명시적 실패.

## [3.4.1] — 2026-04-23

### Changed

- `weekly-report` 출력 포맷 개선 (v1.1.0):
  - 이번주 성과는 주제 단위로 묶어 bullet 1개 + PR 번호 나열로 압축 (20개 PR도 5~8 bullet로 수렴).
  - `다음주 계획 후보` → 세 개 섹션으로 분리:
    - `진행중 항목`: open PR/이슈 자동 + `— 목표: ____` 빈칸
    - `다음주 계획`: 빈 체크박스 3개 (수동 작성)
    - `이번주 일정`: 출장·외근·회의 등 수동 작성 안내

## [3.4.0] — 2026-04-23

### Added

- `weekly-report` 스킬 추가. `/rakis:weekly-report [--since YYYY-MM-DD] [--until YYYY-MM-DD] [--force]`로 CWD 아래 git 레포를 순회해 지난 7일간 본인 커밋/PR/이슈를 수집·요약하고, `~/workspace/weekly-reports/YYYY-W##.md`에 저장.
- `skills/weekly-report/scripts/collect_weekly.sh`: 데이터 수집 스크립트. 다중 GitHub 계정(`hr-son_ktopen`/`raki-1203`)을 owner 기반 `GH_TOKEN` 우선순위 + fallback으로 자동 처리.
- `/rakis:setup` 의존성 체크에 `jq`, `yq` 추가.

## [3.3.0] — 2026-04-21

### Added

- `source-fetch` 스킬에 `--hint "<한 줄>"` 플래그 추가. NotebookLM `generate report` 호출 시 `--append`로 주입되어 briefing/study-guide가 해당 관점에 맞춰 생성된다.
- `meta.json` 스키마에 `domain_hint` 필드 추가 (선택, 재수집 이력 보존).

### Changed

- enrich 단계의 briefing/study-guide 생성 명령이 `DOMAIN_HINT` 환경변수 유무에 따라 `--append`를 조건부로 붙이도록 수정. mind-map은 해당 옵션 미지원이므로 힌트 무관.

## [3.0.0] — 2026-04-17

### BREAKING CHANGES

- `/rakis:source-analyze` 스킬 제거. `/rakis:source-fetch` + `/rakis:wiki-ingest` 2단계로 분리.
- Vault 구조 변경: `raw/`는 이제 LLM 분석 산출물을 저장하지 않음. 모든 enrich 결과는 `raw/{type}/{slug}/notebooklm/` 하위로 격리.
- frontmatter `confidence` 필드 제거.
- frontmatter `type` 필드가 enum으로 고정: `source-summary | project | concept | entity | comparison | index`.
- `Home.md` → `wiki/overview.md` 리네이밍.
- `outputs/` 디렉토리 추가 (lint 리포트 · archive-v2 · graph-report 시점 스냅샷).

### Added

- `source-fetch` 스킬: 외부 소스를 raw/에 저장. 임계값 기반 자동 NotebookLM enrich (briefing + study-guide + mindmap).
- `migrate-v3` 스킬: v2 → v3 1회성 자동 마이그레이션 (dry-run 지원).
- `wiki-init` 스킬 v3 스키마 반영 (overview.md · outputs/ · CLAUDE.md 스키마 자동 생성).
- `wiki-query --scope project` 플래그: 현재 프로젝트 범위로 탐색 한정.
- `wiki-lint` outputs/ 저장 + overview.md 통계 섹션 자동 갱신.
- 테스트 계층: 유닛 (slug, frontmatter) + golden (마이그레이션) + smoke E2E.

### Changed

- `wiki-ingest`: raw 전수 스캔 + 증분, index.md 기반 연결. `--full` 플래그로 전체 재컴파일 가능.
- `wiki-query`: overview.md를 index.md 이전에 먼저 참조 (답변형 분기).
- graphify 호출 target: `<vault>` → `<vault>/wiki` (코드 덤프 노이즈 제거).

### Migration

기존 v2.x 사용자는 **반드시** 다음 순서로 업그레이드:

```
/rakis:setup                  # v2 감지 시 자동으로 다음 단계 안내
/rakis:migrate-v3 --dry-run   # 영향 범위 확인
/rakis:migrate-v3             # 실제 실행
rm -rf "<vault>/graphify-out/"
cd "<vault>" && /graphify wiki  # v3 풀 빌드
```

## [2.5.2] — 2026-04-14

(이전 버전은 git history 참조)
