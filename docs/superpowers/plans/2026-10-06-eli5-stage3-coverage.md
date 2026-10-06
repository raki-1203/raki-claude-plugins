# eli5 3단계 — 빠짐없이 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 지도가 레포의 일부만 조용히 그리는 일을 없앤다 — 범위 안 소스 파일이 모두 박스에 배정되거나 이유와 함께 제외됐는지 검증기가 세고, 그림에 없는 관계는 박스 카드에서 보인다. 레포 전체 지도를 만들 수 있게 한다.

**Architecture:** 잎 박스 배정(가장 긴 경로 일치)을 `layout.leaf_for` 하나로 모아 검증기·추적 훅이 같이 쓴다. `validate.py` 가 graft `wiring.json` 의 파일 목록으로 `validation.coverage` 를 내고, `meta.coverage: "all"` 이면 미배정을 무결성 오류로 본다. `map.html` 은 머리에 커버리지, 박스 카드에 "그 밖의 연결", 검증 리포트에 "지도에 없는 파일" 을 그린다.

**Tech Stack:** Python 3 표준 라이브러리(3.9 파싱), 바닐라 JS/SVG, bash 테스트.

**Spec:** `docs/superpowers/specs/2026-10-02-eli5-v3-readable-map-design.md` 3.1~3.4, 1.7 의 "3단계 대체"

## Global Constraints

- 브랜치 `feat/eli5-coverage`. push·merge 범위 밖
- 기준 파일 목록 = `graft/.graph/wiring.json` 의 `kind == "file"` 중 `meta.scope` 접두사 안. wiring 이 없으면 커버리지는 "건너뜀"
- 배정 = 잎 박스 `paths` 가장 긴 일치. 제외 = `meta.excluded: [{path, why}]`, `why` 필수
- `meta.coverage` ∈ {`target`(기본), `all`}. `all` 이면 미배정 ≥ 1 은 exit 1, 아니면 리포트만
- 커밋 conventional + `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`

---

### Task 1: 배정 함수 하나로 — `layout.leaf_for`

- `layout.leaf_for(path, view) -> id | None` (track.py 의 `box_for` 를 옮김), track.py 는 `layout.leaf_for` 를 쓴다
- 테스트: layout 테스트에 "가장 긴 일치", "묶음은 배정 대상 아님", "없으면 None". track 테스트는 그대로 통과

### Task 2: 커버리지 검증

- `validate.py`: `coverage_report(model, root) -> {total, covered, excluded, uncovered: [{dir, count, files}], skipped}` (dir = 파일의 부모 폴더, 많은 순), `coverage_errors(model, cov) -> list[str]` (excluded 의 why 누락, coverage 값 검사, `all` 이면 폴더별 미배정 오류 — `<dir>/ 미배정 N개 — 박스 paths 에 넣거나 meta.excluded 에 이유와 함께`)
- main: 무결성 오류 목록에 `coverage_errors` 추가, 리포트에 `coverage`
- fixture 테스트: wiring 을 만들어 total·covered·uncovered 확인, `all` 이면 exit 1 + 폴더 메시지, excluded(why 있음) 로 통과, why 없음 오류, wiring 없으면 skipped

### Task 3: 화면

- 머리 칩에 원형 그래프 + "파일 C/T · 제외 E" (skipped 면 생략)
- 박스·묶음 카드에 "그 밖의 연결 (graft 가 찾음, 그림에 없음)" — `validation.missing_edges` 에서 이 박스(묶음이면 안쪽 박스 포함)가 끝인 것을 상대 박스별로 묶어 `→ 상대 · N건` + 예시 칩
- 검증 리포트: "그림에 없는 관계" 목록을 빼고 "지도에 없는 파일" (폴더별 개수, 펼치면 파일)
- 테스트: grep 계약 + 브라우저 확인

### Task 4: 문서·레포 전체 모드

- SKILL.md: Phase 2 에 `meta.scope`·`meta.excluded`·`meta.coverage`, Phase 3 에 커버리지 리포트 읽는 법, `## 레포 전체 지도` 절(`/rakis:eli5 --all` 또는 대상 없이: `graft map` 클러스터로 L0, 큰 박스는 묶음, 테스트·스크립트 등은 excluded 에 이유와 함께, `coverage: "all"`, 시나리오는 주요 입구 흐름)
- help·CHANGELOG

### Task 5: 실측

- 지금 업무 지도(대상 모드)의 커버리지 리포트 확인
- 업무 레포 전체 지도를 레포 전체 모드로 만들어 미배정 0·관통 0·validate 실행 횟수 기록, 사용자 판정
