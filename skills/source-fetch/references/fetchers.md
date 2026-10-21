# fetchers — 유형별 원본 수집 상세

## GitHub repo

```bash
mkdir -p "raw/repos/{slug}"
npx -y repomix --remote "{url}" --output "raw/repos/{slug}/repomix.txt"
```

repomix 실패 시 (예: 프라이빗 repo, 토큰 이슈):

```bash
gh repo clone "{owner}/{repo}" /tmp/repo-{slug}
cd /tmp/repo-{slug} && npx -y repomix --output "$VAULT/raw/repos/{slug}/repomix.txt"
rm -rf /tmp/repo-{slug}
```

`meta.json`에 `stars`, `language`, `license` 추가 가능:
```bash
gh api "repos/{owner}/{repo}" --jq '{stars: .stargazers_count, language: .language, license: .license.spdx_id}'
```

## 웹 페이지 (일반 URL)

WebFetch 도구 사용:
```
WebFetch(url="{url}", prompt="Extract main content as plain text. Preserve headings and code blocks.")
```

결과를 `raw/articles/{slug}/source.md`에 저장. 상단에 메타 주석:
```markdown
<!-- url: {url} -->
<!-- captured_at: {ISO8601} -->

{본문}
```

## 브라우저 도구: aside 우선

SNS·랜딩페이지를 실제로 열어야 할 때는 **aside(`mcp__aside__repl`)** 를 쓴다. 사용자 로그인 세션이 붙은 브라우저라 Threads·LinkedIn·X 로그인 벽이 없다. aside가 없으면(도구 목록에 `mcp__aside__*` 없음) Chrome 자동화(`mcp__claude-in-chrome__*`)로 폴백한다.

aside에서 쓰는 기본 동작 (`repl` 호출 간 변수가 유지되므로 호출마다 변수명을 바꿀 것):

```js
const t1 = await openTab('{permalink}');            // 직접 열린다 — Chrome 때의 피드 리다이렉트 없음
await sleep(2500);
const text1 = await page.evaluate(() => document.body.innerText);   // 본문 + 답글 영역 전문
const imgs1 = await page.evaluate(() => [...document.images]
  .filter(i => i.naturalWidth >= 300).map(i => [i.naturalWidth, i.naturalHeight, i.src]));
const r1 = await fetch(imgs1[0][2]);                // 사용자 쿠키로 CDN 원본 다운로드 (200 확인됨)
await fs.writeFile(path.join(pwd, '01.jpg'), Buffer.from(await r1.arrayBuffer()));
// → pwd(aside 세션 폴더)에 저장 후 Bash로 raw/{type}/{slug}/images/ 에 cp
display(await page.screenshot());                   // 눈으로 확인할 때
```

> 2026-10-21 실측(`@_jea_hwan/post/DewSBLcEwjm`): aside는 permalink 직접 접근·`img.src` 읽기·CDN `fetch` 가 전부 됐다. Chrome 자동화에서 막히던 세 가지(피드 리다이렉트, `[BLOCKED: Cookie/query string data]`, `read_network_requests` 우회)가 필요 없다.

## SNS 게시물은 항상 브라우저로 한 번 연다

WebFetch·og 메타는 **첫 게시물 본문만** 준다. 이미지에만 있는 정보(수익 인증, 배너, 캡처)도, self-thread의 2~N번도, 작성자가 답글에 단 링크도 빠진다. 그래서 SNS 게시물(Threads/X/Facebook/Instagram/LinkedIn)과 마케팅 랜딩페이지는 **이미지 신호가 없어도** aside로 열어 `innerText` 전문을 확인한다.

> 2026-10-21 실측: og 메타로만 수집한 Threads 게시물이 실제로는 `1/2` self-thread였고, **도구 주소(`…netlify.app`)는 2/2에만 있었다.** 본문만 보고 "외부 링크 없음"으로 기록해 Phase 2.5 링크 수집이 통째로 빠졌다.

절차:

1. aside로 permalink를 열고 `innerText`를 읽는다. `N/M` 배지·답글 영역의 **작성자 본인 글**을 확인한다.
2. 이미지가 있으면 `img.src`를 `fetch`로 받아 `raw/{type}/{slug}/images/`에 저장하고, `source.md`에 경로(`![설명](images/...)`)와 이미지 안 텍스트·수치를 옮겨 적는다. og 이미지가 본문 텍스트를 그대로 렌더한 자동 카드면 첨부 이미지가 아니다.
3. **`N/M` 배지를 캐러셀로 단정하지 않는다.** 아래 "Threads self-thread" 섹션을 먼저 확인할 것. 캐러셀이 맞고 2번째 이후 접근이 안 되면 "미확보"라고 `source.md` 주석에 솔직히 기록하되, 최소 1번째 이미지는 반드시 확인한다.
4. 텍스트만으로 "콘텐츠 없음"·"링크 없음"이라 판단하지 않는다 — 브라우저 확인 전까지는 판단을 보류한다.
5. 브라우저 도구가 둘 다 없으면 `source.md` 주석에 "브라우저 미확인 — self-thread·답글·이미지 누락 가능"을 남긴다.

## Threads self-thread (`N/M` 배지)

**`1/11` 같은 배지는 이미지 캐러셀이 아닐 때가 많다.** 작성자가 연달아 올린 **N개의 독립 게시물(self-thread)** 위치 표시인 경우가 흔하다. 각 게시물은 자기 고유 shortcode를 가지므로 **스와이프·방향키·`img_index`로 넘길 대상이 존재하지 않는다** — 이걸 캐러셀로 착각하면 넘기는 방법을 찾느라 시간을 통째로 날린다.

**판별**: 게시물 API로 확인한다.

```bash
curl -s "https://www.threads.com/api/v1/media/{media_pk}/info/" \
  -H "X-IG-App-ID: 238260118697367" -H "X-ASBD-ID: 129477"
```

- `carousel_media` 있음 → 진짜 미디어 캐러셀
- `media_type: 1` + `text_post_app_info.self_thread_info.self_thread_length: N` → **self-thread**

**수집 절차 (self-thread)**:

1. aside로 permalink를 직접 연다. permalink 뷰에서는 **2~N번 게시물이 답글(reply) 영역에 전부 렌더되므로** `innerText` 한 번이면 본문 전문을 얻는다. 프로필 `/media` 탭 무한스크롤로 찾아 헤맬 필요가 없다.
2. 작성자가 본문에 붙인 접두사(`1/`, `2/` …)와 UI 배지 번호는 **하나씩 어긋날 수 있다.** 둘 다 기록할 것.
3. 인용(quote) 카드가 섞여 있으면 self-thread 구성원과 구분해 적는다.

**Chrome 폴백일 때만** (aside 없음):

- permalink로 직접 navigate하면 피드로 리다이렉트된다 → 피드에서 `document.querySelector('a[href*="/post/{shortcode}"]').click()`
- 본문은 `get_page_text`
- `javascript_tool`로 `img.src`를 읽으면 `[BLOCKED: Cookie/query string data]`로 막힌다 (우회하지 말 것). 페이지 로드 **전에** `read_network_requests`를 한 번 호출해 추적을 시작시키고, 스크롤로 이미지를 다 로드한 뒤 `read_network_requests(urlPattern: ".jpg")` → 서명된 CDN URL을 `curl -sL -A "<브라우저 UA>"`로 받는다. 스크린샷보다 해상도가 높다 (실측 1844x1022 vs 뷰포트 캡처 1093x1092)

**어느 게시물의 이미지인지 매핑**: URL의 `ig_cache_key` 파라미터가 media pk의 base64다.

```bash
python3 -c "import base64,sys; print(base64.b64decode(sys.argv[1]+'==').decode())" "Mzk4NzM2MDQxOTMyMDY4NDYyNA"
# → 3987360419320684624
```

pk는 시간순(snowflake)이라 **정렬하면 게시물 순서와 일치한다.** `video_first_frame_thumbnail` 태그가 붙은 건 영상 게시물의 썸네일이다 (영상 자체는 별도).

> 실측: 2026-09-17 `@choi.openai/post/DdV8yzpD-BQ` (self_thread_length=11). 캐러셀로 착각해 스와이프·방향키·`/embed`·`img_index`·프로필 미디어 탭 등 12가지를 시도해 전부 실패했고, 답글 영역을 여는 것으로 한 번에 해결됐다 (당시 Chrome 자동화).

## YouTube

notebooklm-py가 YouTube URL을 직접 소스로 받음. `source.md`에는 자리표시자만:
```markdown
<!-- url: {url} -->
<!-- type: youtube -->
<!-- captured_at: {ISO8601} -->

(원본은 NotebookLM이 처리. 이 파일은 포인터 역할.)
```

enrich 시 notebooklm에 URL 직접 업로드. YouTube는 enrich 임계값 무관하게 enrich 시도(자막 없으면 skip).

## PDF

```bash
curl -L -o "raw/papers/{slug}/source.pdf" "{url}"
```

크기 검증: 0바이트면 실패로 간주.

## LinkedIn / X (Twitter) / Threads / Facebook

WebFetch 후 본문 텍스트만 추출:
```
WebFetch(url="{url}", prompt="Extract the post body text and author name. No UI chrome.")
```

`source.md`에 저장 형식:
```markdown
<!-- url: {url} -->
<!-- platform: linkedin|x|threads|facebook -->
<!-- captured_at: {ISO8601} -->

**Author:** {author}

{본문}
```

WebFetch 결과는 첫 게시물뿐이다 — 위 "SNS 게시물은 항상 브라우저로 한 번 연다" 섹션대로 aside로 반드시 확인한다. **Threads에서 `N/M` 배지를 봤다면 "Threads self-thread" 섹션을 먼저 읽을 것** — 캐러셀이 아니라 독립 게시물 N개인 경우가 흔하다 — 특히 Threads/Facebook은 수익 인증 스크린샷류가 본문 텍스트 없이 이미지로만 첨부되는 경우가 흔하다.

## 이미지

로컬 복사 + Vision 설명:
```
Read(file_path="{path}")
```

설명을 텍스트로 작성하여 `source.md`에 저장. 원본 이미지도 같은 폴더에 복사.

## 로컬 파일

```bash
cp "{path}" "raw/articles/{slug}/source.{ext}"
```

확장자는 원본 유지(`.md`, `.txt`, `.pdf` 등).
