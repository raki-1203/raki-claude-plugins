---
name: wiki-ingest
description: Use when raw sources have been fetched (via /rakis:source-fetch or manual drop) and need to be compiled into wiki/ pages. Scans raw/ incrementally (only unprocessed sources), creates wiki/sources/{slug}.md, updates affected concept/project pages, and bumps index.md + log.md. Does NOT fetch — upstream work belongs to source-fetch.
---

# wiki-ingest — raw → wiki 컴파일

raw에 수집된 소스 중 아직 위키에 반영되지 않은 것을 찾아 `wiki/sources/{slug}.md`를 만들고, 영향받는 기존 위키 페이지를 업데이트한다.

## Vault 경로 탐지

source-fetch와 동일 — `OBSIDIAN_VAULT_PATH` 환경변수 필수. 없으면 에러 메시지 출력 후 중단.

## 인자

```
/rakis:wiki-ingest [--full]
```

- 기본: 증분 (미처리 소스만)
- `--full`: 전체 재컴파일 (마이그레이션·대규모 재구조화 용)

## Phase 0: 미처리 소스 탐지

```bash
# 1. 전수 스캔 (meetings 제외 — raw/meetings/는 meeting-digest가 wiki/meetings/로 처리)
find "$VAULT/raw" -name "meta.json" -type f -not -path "*/meetings/*"

# 2. 각 meta.json마다 slug 추출 → wiki/sources/{slug}.md 존재 확인
# 존재하지 않으면 "미처리"로 분류
```

> `raw/meetings/**`는 wiki-ingest 대상이 아니다. 회의록은 `/rakis:meeting-digest`가 `wiki/meetings/{org}/{slug}.md`로 컴파일하므로, 여기서 스캔하면 `wiki/sources/`에 없어 매번 미처리로 오탐된다.

`--full` 플래그 있으면 기존 `wiki/sources/*` 페이지를 삭제하고 전체를 미처리로 취급(단, `index.md`·`overview.md`·`log.md`·`projects/`·`concepts/`·`entities/`는 보존).

미처리 0건이면 "변경 없음" 출력 후 종료.

## Phase 1: 소스 페이지 생성

각 미처리 소스마다:

1. `raw/{type}/{slug}/source.md|source.pdf|repomix.txt` 읽기
2. `raw/{type}/{slug}/notebooklm/briefing.md` 존재 시 핵심 요약 근거로 활용
3. `wiki/sources/{slug}.md` 생성

> 과거 수집분에는 `study-guide.md`·`mindmap.json`이 남아 있을 수 있다. 참고해도 되지만 **신규 수집에서는 더 이상 생성하지 않는다** (2026-07-31, source-fetch v3.13.0).

Frontmatter (필수):

```yaml
---
title: "{meta.title or slug}"
type: source-summary
sources: ["[[raw/{type}/{slug}]]"]
related: []
created: {meta.captured_at date}
updated: {today}
description: "{한 줄 — 무엇·왜·결론이 다 들어가게}"
comment: "{왜 저장했는지 — 필수. 아래 규칙}"
---
```

> **`description` 은 짧게가 아니라 판단 가능하게 쓴다.** 이 한 줄이 그대로 `index.md` 항목이 되고, 읽는 쪽은 **항목만 보고 페이지를 열지 말지 정한다.** 그래서 주제 이름이 아니라 결론까지 담아야 한다 — 무엇에 대한 것인지, 왜 저장했는지, 무엇이 결론인지. 길이 상한은 두지 않는다(실측 중앙값 65자). 분류 라벨로 끝나면 실패다.
>
> - ✅ `"Karpathy 3-Layer를 스킬 진화에 적용해 SOTA 상회 — 스킬은 롤백, 위키는 영속"`
> - ❌ `"에이전트 스킬 진화 논문"` — 열어봐야 아는 라벨

> **`comment` 는 생략하지 않는다.** vault `CLAUDE.md` 가 모든 페이지에 필수로 정한 필드이고, `wiki-lint` 는 빈 칸을 갭으로 잡는다. 예전 이 스킬은 "사용자가 제공했으면 기록, 없으면 생략"이라 2026-08-28 ~ 12-13 사이 소스 페이지 51건이 비어 린트에 쌓였다.
>
> - 사용자가 이유를 말했으면 그 말을 그대로 옮긴다
> - 안 했으면 **수집 맥락에서 추정해 쓰고 `(추정)` 을 앞에 붙인다** — 대화 흐름, 연결된 프로젝트, 직전 작업에서 근거를 찾는다. 예: `"(추정) shopping-shorts 상품 선정 기준 보강용"`
> - `description` 이 "무엇·결론"이라면 `comment` 는 "왜 이 vault 에 들였나"다. 둘을 같은 문장으로 채우지 않는다 — 역검색("그때 뭐 때문에 저장했더라")이 이 필드의 용도다

본문 구조 (섹션):
- **요약**: 3-5줄
- **핵심 개념**: 순차 bullet
- **주요 인용/발췌**: briefing.md 기반 (있을 때)
- **원본**: `[[raw/.../source...]]`

## Phase 2: 기존 페이지 업데이트 (index.md 기반 연결)

1. `$VAULT/index.md` 읽기
2. 새 소스의 핵심 키워드(`description`, 상위 개념)로 index 섹션 매칭
3. 매칭된 기존 wiki 페이지에 대해:
   - 해당 페이지 frontmatter `related:`에 `[[sources/{slug}]]` 추가 (중복 방지)
   - 해당 페이지 본문에 "관련 소스" 섹션이 있으면 한 줄 append, 없으면 섹션 생성
4. 매칭되는 프로젝트 있으면 `wiki/projects/{name}.md`의 섹션(Decisions/Patterns/Gotchas 중 적합한 곳)에 한 줄 추가
5. 새 개념이 등장했는데 `wiki/concepts/*`에 없으면 사용자 승인 후 신규 페이지 생성
6. **새 소스가 기존 페이지의 주장을 뒤집으면 옛 주장을 지우지 않는다.** 고쳐 쓰는 대신 바뀐 사실로 남긴다:

   ```markdown
   ~2026-09-19 까지 위키는 "invite-only 라 API 키를 못 만든다"고 기록했다 ([[sources/old-slug]]).
   → [[sources/new-slug]] 이후: Vercel AI Gateway 경유로 호출 가능.
   ```

   - **판단 근거였던 주장이면 특히 남긴다.** 옛 주장을 근거로 보류·채택한 결정이 있으면 그 결정도 다시 볼 대상이라고 한 줄 적는다
   - **어느 쪽이 맞는지 판정할 수 없으면 고르지 않는다.** `CONFLICT: A ([[sources/a]]) / B ([[sources/b]])` 로 양쪽을 모두 적고, 출력에서 사용자에게 알린다
   - 옛 주장을 담은 소스 페이지(`wiki/sources/old-slug.md`)는 고치지 않는다 — 그 시점에 그 소스가 한 말이라 사실로서 여전히 맞다. 갱신 대상은 개념·프로젝트 페이지다
   - `log.md` 항목에 무엇이 뒤집혔는지 적는다

   > 근거: 2026-09-19 `concepts/jev.md` 의 invite-only 반증은 손으로 이렇게 남겨 이후 판단을 되짚을 수 있었다. 규칙이 없으면 같은 상황에서 옛 줄을 조용히 덮어쓰고, 무엇이 바뀌었는지·왜 이전 결정이 그랬는지가 사라진다. Anthropic Knowledge Wiki 스키마의 `valid_from/valid_to`·`CONFLICT` 규칙([[sources/kyopark2014-knowledge-wiki]])에서 사실 줄 단위 출처는 빼고 이 부분만 가져왔다.

## Phase 3: index.md · log.md 갱신

- `index.md`:
  - `sources/` 섹션에 `- [[sources/{slug}]] — {description}` 추가 (알파벳 정렬)
  - 새로 생성한 `concepts/`·`projects/` 페이지가 있으면 해당 섹션에도 추가
- `log.md`:
  - 위쪽에 `## [{YYYY-MM-DD}] {slug} | ingest — {description}` 한 줄 삽입

## Phase 4: 출력

출력:
```
✓ N개 소스 반영
  - sources/{slug1}.md (신규)
  - sources/{slug2}.md (신규)
  - concepts/{name}.md (업데이트)
  - projects/{name}.md (업데이트)
  ⚠ 뒤집힌 주장 N건 — concepts/{name}.md: "{옛 주장}" → "{새 사실}"   (Phase 2-6, 없으면 생략)
  ⚠ CONFLICT N건 — {페이지}: 판정 불가, 사용자 확인 필요
```

## 에러 처리

| 상황 | 대응 |
|------|------|
| raw meta.json 파싱 실패 | 해당 소스 건너뛰고 경고 출력, 계속 진행 |
| 대상 wiki 페이지 쓰기 실패 | 트랜잭션처럼 롤백 어려움 — 실패 지점까지 보고 후 종료 |
| `--full` 실행 중 중단 | 기존 sources/ 디렉터리는 이미 삭제됐으므로 다시 `--full` 재실행 권장 안내 |

## frontmatter 검증

모든 신규·업데이트 페이지는 쓰기 직후 검증:

```bash
uv run python3 "$PLUGIN_ROOT/scripts/frontmatter.py" validate "{path}"
```

실패 시 해당 파일을 `.broken.md`로 이름 변경하고 경고 출력.
