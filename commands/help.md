---
description: rakis 플러그인의 사용법을 안내합니다 (/rakis:help 또는 /rakis:help <스킬명>)
---

# /rakis:help

당신은 rakis 플러그인의 사용법 안내를 담당합니다. 인자 유무에 따라 다르게 응답.

## 인자 파싱

`$ARGUMENTS`를 확인:
- **비어있음** → 전체 개요 출력 (단계 A)
- **스킬명 1개** → 해당 스킬 상세 출력 (단계 B)
- **알 수 없는 이름** → "알 수 없는 스킬" + 사용 가능한 스킬 목록 제시

인식하는 스킬명:
- `wiki-query`, `wiki-ingest`, `source-fetch`, `migrate-v3`, `wiki-wrap-up`, `wiki-lint`, `wiki-init`, `weekly-report`, `meeting-digest`, `eli5`
- `setup`, `help` (커맨드)

## 단계 A: 전체 개요 출력 (인자 없을 때)

아래 내용을 그대로 출력:

```
# rakis — Obsidian LLM Wiki 관리 플러그인

Karpathy의 LLM Knowledge Base 방법론(3-Layer)으로 Obsidian vault에 지식을 축적·질의하는 플러그인.

## 빠른 시작

1. 의존성 설치 (머신당 1회):
   /rakis:setup

2. vault 세팅 (vault당 1회):
   /wiki-init

3. 평소 사용:
   - "~ 정리된 거 있어?"           → wiki-query (답변형)
   - "이 프로젝트 관련 뭐 있어?"    → wiki-query (탐색형)
   - "~ 분석해줘"                   → source-fetch
   - "이거 저장해줘"                → wiki-ingest
   - /wiki-wrap-up                  → 세션 끝에 학습 저장
   - "그림으로 설명해줘"           → eli5 (구현 전 구조 검토)

4. 주 1회: /wiki-lint
   (건강 점검 + 그래프 리빌드)

## 전체 스킬/커맨드

스킬:
  wiki-query      — 위키 질의 (답변형/탐색형 자동 분기)
  wiki-ingest     — 자료 저장 (코멘트 강제)
  source-fetch    — 소스 수집 (NotebookLM + 코멘트 강제)
  migrate-v3      — v2 → v3 vault 마이그레이션
  wiki-wrap-up    — 세션 학습 저장 (코멘트 자동 생성)
  wiki-lint       — 건강 점검 + 풀 그래프 리빌드
  wiki-init       — vault 초기화 (프로젝트 폴더에서 실행)
  weekly-report   — 주간 업무 보고서 초안 생성 (git/gh 기반)
  meeting-digest  — 회의 녹음 → 전사 → 구조화된 회의록 (mlx-whisper)
  eli5            — 코드·구조를 HTML 그림으로 설명 (구현 전 검토)

커맨드:
  /rakis:setup        — 의존성 설치 + 글로벌 CLAUDE.md 매핑
  /rakis:help         — 이 안내 (/rakis:help <스킬명>으로 상세)

## 자세히 보기

/rakis:help <이름>     예: /rakis:help wiki-query
```

## 단계 B: 스킬별 상세 출력 (인자 1개)

### wiki-query

```
# wiki-query — 위키 질의

## 용도
vault에 축적된 지식으로 질문에 답변하거나, 프로젝트 관련 위키 탐색.

## 동작 분기
- 답변형: "X가 뭐야?", "X 쓰는 법?"
  → index.md + 관련 페이지 → 답변 (인용 포함)
- 탐색형: "이 프로젝트 관련 뭐 있어?", "둘러보고 싶어"
  → 프로젝트 컨텍스트 수집(≤50줄) → index.md 대조 → 관련 페이지 목록

## 사용 예시
"openclaw에 대해 정리된 거 있어?"
"riverpod 어떻게 쓰는 거였지?"
"이 프로젝트 관련해서 뭐 있어?"  (프로젝트 폴더에서)

## 트리거
"~ 정리된 거 있어?", "~ 뭐였지?", "~ 찾아봐"
```

### wiki-ingest

```
# wiki-ingest — 자료 저장

## 용도
URL/파일/텍스트를 Obsidian 3-Layer vault에 저장.
raw/에 원본 보존 + wiki/에 요약 페이지 생성 + 관련 페이지 업데이트.

## 사용법
/wiki-ingest <자료> "왜 저장하는지"

인자 없이 호출하면 코멘트를 질문으로 받음.

## 동작
1. 코멘트 수집 (필수)
2. raw/에 원본 저장 (immutable)
3. wiki/sources/에 요약 페이지 + comment frontmatter
4. 관련 페이지 업데이트 + index.md 갱신
5. log.md 기록

## 트리거
"저장해줘", "위키에 넣어줘", "정리해줘"
```

### source-fetch

```
# source-fetch — 소스 수집

## 용도
GitHub repo, 블로그, 논문 PDF, YouTube, LinkedIn 등을 NotebookLM으로 심층 분석하고 Obsidian에 축적.

## 사용법
/source-fetch <URL 또는 파일> "왜 분석하는지"

여러 소스 비교:
/source-fetch URL1 URL2 "왜 비교하는지"

## 동작
Phase 0: 코멘트 수집 + 유형 감지
Phase 1: 중복 체크 (캐시 재사용)
Phase 2~4: NotebookLM 병렬 분석
Phase 5: 결과 통합
Phase 6: raw/ + wiki/ 저장 (comment frontmatter 포함)

## 확장 분석
"더 깊이", "팟캐스트로", "슬라이드로", "퀴즈" 등 후속 요청 가능.

## 트리거
"분석해줘", "파악", "정리", "비교해줘", "vs"
```

### migrate-v3

```
# migrate-v3 — v2 → v3 vault 마이그레이션

## 용도
v2 구조(graph-report.md, analysis.md 등 legacy 파일)를 v3 Karpathy 3-Layer 구조로 변환.

## 사용법
/rakis:migrate-v3 --dry-run   # 영향 확인 (실제 변경 없음)
/rakis:migrate-v3             # 실제 실행

## 동작
1. v2 legacy 파일 탐지
2. dry-run 모드: 영향받는 파일 목록 + 변경 사항 미리보기
3. 실행 모드: raw/ 재구성 + wiki/ 메타데이터 마이그레이션
4. .rakis-v3-migrated 마커 생성

## 트리거
"/rakis:migrate-v3" 명시 실행, "v3 마이그레이션"
```

### wiki-wrap-up

```
# wiki-wrap-up — 세션 마무리 → 위키 저장

## 용도
세션 종료 전 이 세션의 학습/결정/트러블슈팅을 자동 추출해서 vault에 기록.

## 사용법
/wiki-wrap-up

## 동작
1. 세션 회고 (대화 자동 분석)
   - 새 개념, 해결한 문제, 결정, 패턴
   - 각 항목의 "왜"(comment) 자동 추출
2. 사용자 확인 (전체/선택/코멘트 수정/취소)
3. 승인된 항목 wiki/에 저장 (comment 포함)
4. log.md 기록

## 트리거
"/wiki-wrap-up" 명시 실행 권장
```

### wiki-lint

```
# wiki-lint — 위키 건강 점검

## 용도
vault 품질 정기 점검. 주 1회 권장.

## 사용법
/wiki-lint

## 점검 항목
A. 모순 — 다른 페이지가 같은 사실 다르게 기술
B. 오래된 정보 — updated: 30일 이상 (빠르게 변하는 주제)
C. 고아 페이지 — 아무 곳에서도 링크 안 됨
D. 누락 페이지 — [[link]] 있지만 파일 없음
E. 데이터 갭 — frontmatter 누락 (description, sources, related, confidence, comment)

## 동작
1. 전체 스캔
2. 5가지 점검
3. 카테고리별 리포트
4. 사용자 승인 후 수정 실행

## 트리거
"위키 점검해줘", "위키 정리해줘", "린트해줘"
```

### wiki-init

```
# wiki-init — vault 초기화

## 용도
Obsidian vault에 Karpathy 3-Layer 구조를 자동 생성.
프로젝트 폴더에서 실행 (vault는 외부 경로).

## 사용법
/wiki-init

## 동작
1. 기존 상태 체크 (멱등성)
   - 없음/부분/CLAUDE존재/완료 5분기
2. 인터뷰 (6개 질문)
   - vault 경로, 역할, 목적, 자료 형태, 관심 분야, 아웃풋
3. 구조 생성 (raw/ 5 + wiki/ 5 + index.md + log.md)
4. vault CLAUDE.md 생성 (사용자 프로필 + 규칙)
5. 완료 리포트

## 트리거
"/wiki-init" 명시 실행, "위키 초기화"
```

### weekly-report

```
# weekly-report — 주간 업무 보고서

## 용도
매주 목요일 회의 전, 지난 7일 작업 내역을 자동 수집해서 정리된 보고서 초안 생성.

## 사용법
/rakis:weekly-report
/rakis:weekly-report --since 2026-04-15 --until 2026-04-22

## 동작
1. 현재 디렉토리 아래 git 레포들을 순회
2. 각 레포에서 본인 커밋/PR/이슈 수집 (기본 7일, --since/--until 옵션으로 조정 가능)
3. 의미 단위로 묶어서 "이번주 성과" + "다음주 계획 후보" bullet 생성
4. 터미널 출력 + `~/workspace/weekly-reports/YYYY-W##.md` 저장

## 요구사항
`git`, `gh`, `jq`, `yq` (없으면 `/rakis:setup` 실행)

## 트리거
"/rakis:weekly-report" 명시 실행, "주간 보고서", "이번주 정리"
```

### meeting-digest

```
# meeting-digest — 회의록 정리

## 용도
회의 녹음 파일(mp3/m4a/wav/mp4 등)을 받아 mlx-whisper로 한국어 전사한 뒤
LLM이 안건/논의/결정/액션/이슈로 구조화된 회의록을 생성, 프로젝트별로 vault에 저장.

## 사용법
/rakis:meeting-digest <audio-path> [옵션]

옵션 (생략 시 인터랙티브 질문/자동 추정):
  --project <name>           프로젝트명 (생략 시 기존 프로젝트 목록에서 선택)
  --title "회의명"           회의 제목 (생략 시 파일명 기반 추정, 의미없으면 질문)
  --date YYYY-MM-DD          회의 날짜 (기본: 파일 mtime 또는 오늘)
  --model large-v3           Whisper 모델 (기본: large-v3)
  --attendees "이름1,이름2"  참석자 frontmatter

## 동작
1. OBSIDIAN_VAULT_PATH + 의존성 검증 (mlx-whisper, ffmpeg)
2. 원본 오디오를 raw/meetings/{project}/{date}-{slug}/audio.{ext}에 복사
3. mlx-whisper로 전사 → transcript.txt/.json/.srt
4. LLM이 구조화 회의록(안건/논의/결정/액션/이슈) 작성
5. wiki/meetings/{project}/{date}-{slug}.md에 저장
6. wiki/projects/{project}.md 가 있으면 "## Meetings" 섹션에 링크 추가
7. log.md 한 줄 기록

## 요구사항
`mlx-whisper`, `ffmpeg` (없으면 `/rakis:setup` 실행)
첫 실행 시 large-v3 모델 ~3GB 다운로드.

## 트리거
"/rakis:meeting-digest <파일> --project <name>" 명시 실행
"회의 녹음 정리해줘", "회의록 만들어줘"
```

### eli5

```
# eli5 — 코드를 안 읽는 사람이 읽는 지도

## 용도
코드베이스·시스템 구조를 한 장 HTML 지도로 그린다. 안쪽이 있는 박스는 묶음 테두리로 펼쳐 모든 흐름을 한 화면에. 박스는 쉬운 이름 한 줄,
코드 이름·근거는 박스를 누르면 펼쳐지는 오른쪽 카드에. 구현 전에 에이전트가
파악한 구조가 맞는지 사람이 눈으로 확인하는 단계.

## 사용법
/rakis:eli5 <설명할 대상> [--out <dir>] [--quick] [--no-open]
/rakis:eli5 [--all]                 레포 전체 지도 (범위 안 파일이 모두 박스에 들거나 이유와 함께 빠져야 통과)
/rakis:eli5 open [<model.json>]     기존 지도 다시 열기 (낡았으면 다시 만들지 묻는다)
/rakis:eli5 track [<model.json>]    이 세션의 작업 진행을 지도에 (고친 파일 자동 표시, track off 로 끝)

## 동작
조사(graft) → 지도 모델 JSON → validate.py(근거 판정 + 쉬운 말·길이 검사)
→ 문체 재검토 → render.py(고정 템플릿) → open.py(Orca 탭 또는 브라우저)

## 화면
- 처음 열면 대표 흐름(시나리오)이 선택돼 있다: 지나는 박스에 ①②③, 오른쪽 카드에 단계 설명, ←/→ 로 넘김, "구조만 보기" 로 끔
- 박스: 종류 색 띠 + 쉬운 이름 + 하는 일 한 줄
- "근거 보기" 토글: graft 증명(실선)·코드 읽음(점선)·기록 해석(주황). 미확인(빨강)은 항상 표시
- 용어 점선 밑줄 = 풀이, 오른쪽 카드 = 설명·연결·들어 있는 코드·인터페이스

## 트리거
"그림으로 설명해줘", "구조 좀 그려줘", "고치기 전에 어떻게 도는지 보여줘"
```

### setup

```
# /rakis:setup — 의존성 설치

## 용도
rakis 플러그인이 필요로 하는 외부 도구를 설치하고, 글로벌 CLAUDE.md에 스킬 매핑을 추가.

## 설치 대상
- uv (Python 도구 매니저, 전제조건)
- notebooklm-py (NotebookLM CLI)
- node, gh
- mlx-whisper (Apple MLX Whisper CLI — meeting-digest용)
- ffmpeg (오디오/비디오 변환)

## 사용법
/rakis:setup

## 동작
1~2. 전제조건 + 의존성 점검
3~4. 사용자 선택 후 설치 실행
5. notebooklm 인증 안내 (첫 설치 시)
6. 글로벌 ~/.claude/CLAUDE.md에 rakis 스킬 매핑 추가 (동의 시)
7~8. 마커 생성 + 결과 요약

## 멱등성
재실행 안전. 이미 설치된 도구는 --upgrade 실행.
```

### help

```
# /rakis:help — 사용법 안내

## 용도
rakis 전체 또는 특정 스킬/커맨드의 사용법 출력.

## 사용법
/rakis:help            — 전체 개요
/rakis:help <이름>     — 특정 스킬/커맨드 상세
```

## 알 수 없는 이름일 때

```
알 수 없는 이름: <입력>

사용 가능한 스킬:
  wiki-query, wiki-ingest, source-fetch, migrate-v3, wiki-wrap-up, wiki-lint, wiki-init, weekly-report, meeting-digest

사용 가능한 커맨드:
  setup, help

/rakis:help <이름> 형식으로 호출하세요.
```

## 주의사항

- 각 스킬 상세는 하드코딩된 블록을 그대로 출력 (동적 생성 금지 — 일관성 유지)
- 스킬 파일이 수정되면 이 help도 같이 갱신해야 함
