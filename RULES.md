# CPR 아젠다 대시보드 — 운영 규칙 (RULES.md)

> 이 문서는 **어떤 AI(Pickle, Muse, Claude, ChatGPT 등)**든 이 저장소만 읽고 동일한 방식으로 대시보드를 갱신할 수 있게 쓰인 운영 매뉴얼이다.
> 사람은 “RULES.md대로 오늘 갱신해줘”라고만 말하면 된다.

- 저장소: `github.com/dlsxjzm-ship-it/cpr-agenda` (public, GitHub Pages)
- 라이브: `https://dlsxjzm-ship-it.github.io/cpr-agenda/`
- 갱신 주기: **매일 09:00·15:00 KST** (신규 변동이 있을 때만 커밋)
- 데이터 기준: 국회·정부·기업 공식 채널의 **공개 1차 원문**과 주요 언론 보도

---

## 0. 파일 구성

| 파일 | 역할 |
|---|---|
| `index.html` | 대시보드 화면(정적 HTML 1개, 외부 CDN 없음). `./data/policy.json`, `./data/security.json`을 `?t=` 캐시버스터로 불러옴 |
| `data/policy.json` | 정책·국회 PR 데이터 (`meta`, `agenda_groups`, `agendas`, `updates`, `sources`, `discovered_sources`) |
| `data/security.json` | 보안 쇄신 이행 PR 데이터 (`meta`, `five_stages`, `companies`, `notable_pr_highlights`, `upcoming_forums`, `sources`) |
| `data/sources.md` | 검증된 1차 소스 목록과 점검 상태(사람이 읽는 원본) |
| `RULES.md` | 이 문서 — 갱신·사실검증·이관 규칙 |
| `README.md` | 개요와 다른 AI로 넘길 때 붙여넣는 프롬프트 |
| `.nojekyll` | GitHub Pages에서 Jekyll 처리 없이 정적 파일 그대로 서빙 |

---

## 1. 공개 경계 (최우선 · 위반 시 커밋 금지)

이 저장소는 **public**이다. 아래는 **절대 넣지 않는다.**

- 회사 내부 회의 내용·회의록·내부 수치(예: 내부 이행률, 내부 인력 계획, 내부 회의 일자 기준 수치)
- 내부 조직명, 팀원·동료 실명, 내부 보고용 문서명·전략안·기안 문구
- 개인/회사 이메일 주소, 사내 메신저(Slack 등) 내용, 사내 계정·드라이브 링크
- 비공개 유료 DB·사내망에서만 보이는 자료

**넣어도 되는 것**: 국회 의안·회의 일정·회의록, 부처 보도자료·브리핑, 기업 공식 뉴스룸·블로그·백서·공시, 공개된 법원·규제기관 발표, 주요 언론 보도(제목·날짜·링크), 공개된 행사 일정.

- 티빙 관련 서술은 다른 추적 기업과 동일하게 **공개된 발표·보도 사실만** 사용한다. 예: 공개된 사고 일자·신고 시각·공개 설명회 일자·공개 기사에 나온 수치. 내부 기준 수치는 쓰지 않는다.
- 이 대시보드는 공개 주소이므로, 어떤 기업(티빙 포함)도 '자사·우리·당사'로 표기하지 않는다. 티빙을 포함한 모든 추적 기업은 동일한 제3자 중립 표현으로 쓴다.
- 해석·판단 문구는 반드시 `ott_view`(정책) 또는 `why`(보안 하이라이트) 필드에만 쓰고, 본문에 “해석”임을 밝힌다.
- 커밋 전 아래 **프라이버시 체크**를 통과해야 한다(§7).

---

## 2. 사실 규칙 (할루시네이션 금지)

1. **날짜·수치·의안번호·금액·이름을 지어내지 않는다.** 확인되지 않으면 쓰지 않거나 `공개 확인 안 됨`이라고 명시한다.
2. **“없음/미확인”을 단정하지 않는다.** 검색 범위 안에서 확인되지 않았으면 `신규 보도 없음(확인 범위: …)`처럼 범위를 밝힌다. 예: “플랫폼 직접투자 인정·공제 확대 관련 신규 보도는 확인되지 않음”.
3. **모든 항목에 URL을 인라인으로 단다.** URL은 실제로 열어 제목·발행일을 확인한 것만 사용한다(상태 200 확인, `curl -L -I` 또는 `web_fetch`).
4. **출처 등급을 구분한다.**
   - `공식` = 정부 보도자료·브리핑, 기업 공식 뉴스룸·블로그·백서·공시, 국회·법원·규제기관 원문
   - `보도` = 주요 언론 매체 기사(제목·발행일·매체명 기재)
   - `해석` = 작성자 판단(`ott_view`, `why` 필드)
5. **원문 표현을 인용할 때는 따옴표와 화자를 정확히 적는다.** 창작한 인용문 금지.
6. **기사 제목은 원문 그대로 쓴다.** 임의로 부제를 합치거나 요약한 제목을 제목 칸에 쓰지 않는다(해설은 `signal_reason`에).
7. **과거 기사를 “오늘의 변동”으로 올리지 않는다.** 신규 변동은 새 날짜의 발표·보도만 `updates`와 `recent_issues`에 추가한다. 과거 이력은 `agendas[].articles`, `companies[].timeline`에만 누적한다.
8. **정치적·법적 평가는 사실과 분리한다.** “위법 확정”, “무죄” 같은 단정은 법원·기관의 확정 표현이 있을 때만 인용한다. 소송 중 사건은 “제기/계류/선고 예정”으로 쓴다.

---

## 3. `data/policy.json` 스키마

```jsonc
{
  "meta": {
    "schema_version": "1.0",
    "title": "…",
    "as_of": "YYYY-MM-DD",              // 데이터 기준일 (갱신 시 오늘 날짜)
    "last_updated": "YYYY-MM-DDTHH:mm:ss+09:00",  // 실제 갱신 시각(KST)
    "data_through": "YYYY-MM-DD",       // 수록 보도 기준일
    "timezone": "Asia/Seoul",
    "update_cadence": "매일 09:00·15:00 KST …",
    "scope": "…", "rules_doc": "RULES.md", "sources_doc": "data/sources.md",
    "signal_tag_vocab": ["스테이지 변화", "신규 법안", …]
  },
  "agenda_groups": [ {"id":"core","label":"핵심 4대 아젠다"}, {"id":"additional","label":"추가 추적"} ],
  "agendas": [ /* 아래 Agenda */ ],
  "updates": [ /* 아래 Update */ ],
  "sources": [ /* 아래 Source */ ],
  "discovered_sources": [ /* 아래 DiscoveredSource */ ]
}
```

### Agenda (정책 아젠다)

| 필드 | 필수 | 설명 |
|---|---|---|
| `id` | ✔ | 영문 kebab-case 고유 ID (예: `integrated-media`, `fund`, `holdback`, `kott-global`). **바꾸지 않는다.** |
| `name` | ✔ | 탭에 보이는 짧은 이름 (예: 통합미디어법 / 방발기금 / 홀드백 / K-OTT·글로벌 지원) |
| `full_name` | ✔ | 정식 명칭·법안명 |
| `group` | ✔ | `core`(핵심 4대) 또는 `additional`(추가 추적) |
| `status_badge` | ✔ | 현재 상태 한 줄 배지 (예: `계류 · 사회적 협의체 논의 예정`) |
| `stage` | ✔ | **현재 스테이지**(예: `국회 계류(발의) → 방미통위 사회적 협의체`). 정기국회/임시국회·과방위 심사·법사위·본회의·행정예고 등 실제 단계 용어를 쓴다. |
| `stage_detail` | ✔ | 단계 판단 근거(날짜·의안번호·보도 기준일 명시) |
| `latest_change` | ✔ | `{date, text}` — 가장 최근 변동 1건 |
| `what_changes` | ✔ | 배열 — **통과/시행 시 바뀌는 점** 요약(발의안 기준·시행령 기준 구분) |
| `maker_logic` | ✔ | **발의자·부처 논리** (누가 무엇을 근거로 주장하는지, 출처 표현) |
| `ott_view` | ✔ | **SO/PP가 아닌 국내 OTT 관점 해석** — 반드시 해석임을 밝힘 |
| `next_checkpoints` | ✔ | `[{when, what}]` |
| `key_links` | ✔ | `[{label, url}]` |
| `articles` | ✔ | 아래 Article 배열. **최신순 정렬**(배열 맨 앞이 최신) |

### Agenda.articles[] — 누적 핵심 기사 히스토리

```jsonc
{
  "date": "YYYY-MM-DD",          // 발행·발표일 (KST 기준)
  "title": "원문 제목 그대로",
  "source": "매체·기관명",
  "type": "보도" | "공식" | "보도(해외)",
  "url": "https://…",
  "signal_reason": "왜 이 기사를 남기는가 (1~2문장, 태그와 별개로 사람이 읽는 설명)",
  "signal_tags": ["스테이지 변화", "부처 발표"]
}
```

- **고신호 기사만** 누적한다. 단순 단신·라운드업·기념일성 기사·사설/기고·중복 보도자료는 넣지 않는다.
- 같은 사안이 여러 매체에 실리면 **대표 1건**(원문 보도자료가 있으면 정책브리핑 등 공식 링크 우선)만 넣는다.
- 새 기사는 배열 **맨 앞**에 추가한다.
- `signal_tags`는 `meta.signal_tag_vocab`의 값을 우선 사용한다. 필요한 새 태그는 어휘에 먼저 추가한다.
- **필터링 기준 다듬기 루프**: 사용자가 “이런 기사는 빼줘 / 이런 건 꼭 남겨줘”라고 하면 ① 해당 `signal_reason`·`signal_tags`를 수정하고 ② 규칙을 이 문서의 §5 표에 한 줄로 추가한다.

### Update (오늘의 변동 피드)

```jsonc
{
  "date": "YYYY-MM-DD",
  "tab": "policy" | "security",
  "title": "한 줄 제목",
  "summary": "2~3문장 요약(사실 + 확인 범위)",
  "agenda_ids": ["integrated-media"],   // policy일 때
  "company_ids": [],                    // security일 때 (companies[].id)
  "links": [{"label": "…", "url": "https://…"}],
  "tags": ["부처 발표"]
}
```

- 최신 변동을 **배열 맨 앞**에 추가한다.
- 보안 변동은 되도록 `companies[].timeline`·`recent_issues`에도 같은 내용을 넣어 기업 카드에서 보이게 한다(피드는 `policy.updates` + 최근 60일 `companies[].timeline`을 합쳐 화면에 표시).

### Source / DiscoveredSource

```jsonc
// sources[]
{"id":"likms","name":"국회 의안정보시스템","org":"대한민국 국회","category":"국회",
 "url":"https://likms.assembly.go.kr/","role":"1차 원문","note":"…",
 "status":"HTTP 200 확인","last_checked":"YYYY-MM-DD"}

// discovered_sources[]
{"name":"국회입법조사처(NARS)","url":"https://www.nars.go.kr/","category":"연구·분석",
 "why":"추천 이유","how_to_use":"활용법","status":"HTTP 200 확인","last_checked":"YYYY-MM-DD"}
```

### 새 아젠다 추가 방법 (확장)

1. `agendas` 배열에 위 Agenda 스키마로 항목 하나 추가(`group`은 `additional`로 시작).
2. `sources`·`discovered_sources`에 관련 1차 소스를 추가.
3. `index.html`은 수정 불필요 — 하위 탭·피드 칩·KPI가 자동 반영된다.

---

## 4. `data/security.json` 스키마

```jsonc
{
  "meta": {
    "schema_version":"1.0", "title":"…", "as_of":"YYYY-MM-DD", "last_updated":"…+09:00",
    "data_through":"YYYY-MM-DD", "timezone":"Asia/Seoul", "update_cadence":"…", "scope":"…",
    "rules_doc":"RULES.md", "sources_doc":"data/sources.md",
    "joint_team_status_vocab":[{"value":"합조단 출범","meaning":"…"}, …],
    "highlight_tag_vocab":["귀감","이례","주의"]
  },
  "five_stages": [ {"id":"stage1","order":1,"label":"① 사과·즉시조치","summary":"…"}, … ],
  "companies": [ /* Company */ ],
  "notable_pr_highlights": [ /* Highlight */ ],
  "upcoming_forums": [ /* Forum */ ],
  "sources": [ {"id","name","org","category","url","note","status","last_checked"} ]
}
```

### Company (기업/합조단 케이스)

| 필드 | 필수 | 설명 |
|---|---|---|
| `id` | ✔ | 고유 ID (변경 금지). 예: `skt`, `kt`, `lguplus`, `lottecard`, `coupang`, `tving`, `lg-group`, `douzone`, `gs`, `nhn-payco` |
| `name` | ✔ | 표시 이름 |
| `role` | ✔ | `선행 4사` / `선행 4사(통신 3사)` / `OTT·플랫폼 사례` / `2026 신규 합조단` / `인접 대형 건` |
| `in_matrix` | ✔ | `true`면 5단계 매트릭스·5단계 이력 카드에 표시, `false`면 추적 슬롯 표에 표시 |
| `joint_team_status` | ✔ | **`합조단 출범` / `조사 중` / `발표 완료` / `과징금·이행 중` / `인접 대형 건`** 중 하나 |
| `joint_team_note` | ✔ | 상태 판단 근거 1~2문장(날짜 포함) |
| `status_detail` | ✔ | 현재 상태 상세(처분·소송·일정 포함) |
| `incident` | ✔ | `{anchor_date, anchor_label, summary, links:[{label,url}]}` |
| `stages` | 조건부 | `in_matrix=true`일 때 `{stage1..stage5: {summary, items:[timeline 인덱스]}}`. `items`는 `timeline[].stage`와 일치하게 생성 스크립트/수작업으로 맞춘다(화면은 stage별 summary를 우선 표시). |
| `stage_note` | 조건부 | 신규 슬롯처럼 5단계 기록이 없을 때 사유 |
| `recent_issues` | ✔ | **새로 나온 최신 이슈**(최신순 2~4건): `{date,title,detail,type,url,url_label}` |
| `timeline` | ✔ | **지금까지 해온 전체 이력 타임라인**(누적, 날짜 오름차순으로 저장; 화면은 최신순 정렬). 각 항목: `{date,stage,type,actor,title,detail,url,url_label,highlight}` |

- `timeline[].stage` 값: `incident` | `stage1`~`stage5` | `regulator`
- `timeline[].type` 값 예: `사고`, `공식 발표`, `공식`, `정부·규제`, `인터뷰·기고`, `무대 발표`, `보도`
- **최신 이슈는 `recent_issues` 맨 앞에 추가**하고 **같은 내용을 `timeline` 맨 뒤에 추가**한다(둘 다 유지).
- `joint_team_status`가 바뀌면 `status_detail`·`joint_team_note`를 갱신한다.

### 새 합조단·대형 건 추가 방법 (확장)

1. `companies` 배열 끝에 Company 항목 하나 추가:
   ```jsonc
   {
     "id": "new-case", "name": "회사명", "role": "2026 신규 합조단", "in_matrix": false,
     "joint_team_status": "합조단 출범",
     "joint_team_note": "과기정통부 민관합동조사단 구성(YYYY-MM-DD).",
     "status_detail": "…",
     "incident": {"anchor_date":"YYYY-MM-DD","anchor_label":"신고일","summary":"…","links":[…]},
     "stages": {}, "stage_note": "신규 합조단 — 5단계 기록 축적 전(추적 슬롯).",
     "recent_issues": [{…}],
     "timeline": [{…}]
   }
   ```
2. `updates`(policy.json) 또는 화면 피드는 `companies[].timeline` 최근 60일을 자동 반영하므로 별도 등록 불필요(정책 update에 묶을 때만 `company_ids` 사용).
3. 5단계가 채워질 정도로 이력이 쌓이면 `in_matrix: true`로 바꾸고 `stages`를 채운다.

### Highlight — `notable_pr_highlights[]` (★ 틀을 깬 이례적·귀감 PR)

```jsonc
{
  "id": "고유-id", "company_id": "kt", "company_name": "KT", "date": "YYYY-MM-DD",
  "tag": "귀감" | "이례" | "주의",
  "title": "한 줄 제목",
  "what": "확인된 사실(날짜·발언·매체)",
  "why": "해석 — 왜 귀감/이례/주의인지",
  "url": "https://…", "url_label": "매체명",
  "stage": "① 사과·즉시조치" | … | "정부·규제"
}
```

- `귀감` = 표준 5단계를 넘어 모범이 되는 행동(비용 선제 부담, 제도 개선 제언, 장기 일관성 등)
- `이례` = 틀을 벗어난 방식(발표 전 인터뷰, 자문단 추천사, 위원장 정책 대리 발화, 책임자 교체, 소송 등)
- `주의` = 반면교사·중립성 리스크(뒤늦은 자문위, 이동하는 자문 인물, 자기 잔치 추천사 등)

### Forum — `upcoming_forums[]`

```jsonc
{"date":"2027-08-25","date_label":"8/25(수)~26(목)","name":"제21회 ISEC 2027","host":"…","venue":"…","scale":"…",
 "status":"확정" | "정례·미공고" | "동시개최 예정·세부 일 미공고" | "법정 기념일 확정·기념식 미공고" | "개최 도시 확정·날짜 미공고",
 "url":"https://…","why":"…","stage":"3분기"}
```

- **날짜가 공식 공지로 확정된 것만 `확정`**으로 표기한다. 정례 행사는 2026년 개최일을 근거로 “정례·미공고”라고 쓰고, 예상 날짜를 확정처럼 쓰지 않는다.

---

## 5. 5단계 루브릭 · 이례적 PR 판정

| 단계 | 이름 | 정의 |
|---|---|---|
| `stage1` | ① 사과·즉시조치 | 사고 공개·사과, 고객 통지, 보상·요금 혜택, 신고·차단 조치 |
| `stage2` | ② 자문단·거버넌스 | 외부 자문위원회, CISO 직속·이사회 보고 체계, 사외이사·CPO 분리 |
| `stage3` | ③ 투자·과제 숫자 | 5년 투자 규모·과제 수·목표를 숫자로 공표 |
| `stage4` | ④ 이행률·백서 | 이행률·정보보호백서·자율공시로 진행 상황 공개 |
| `stage5` | ⑤ 포럼·CISO | 보안 포럼·컨퍼런스 발표, CISO·자문위원장 인터뷰·기고 |

**이례적 PR 판정 체크리스트**(하나라도 해당하면 `notable_pr_highlights` 후보):

- 발표·처분·국감 **전후 시점**에 맞춰 제3자(자문위원·사외이사·법조계·학계) 발언이 나갔는가
- 표준 5단계에 없는 **새 형식**(자체 설문 공개, 제도 개선 제언, 책임자 교체, 법적 대응, 연례 백서 3년 연속 등)인가
- **역할·이해충돌**이 보이는가(같은 인물이 다른 사고 기업 자문위로 이동, 자문위가 백서 추천사 작성 등)
- **반면교사**가 되는가(뒤늦은 자문위, 결과 비공개 등)

**기사 선별 기준(정책 `articles`)**

| 남긴다 | 뺀다 |
|---|---|
| 발의·심사·처분·발표 등 **스테이지 변화** | 단순 단신·라운드업·기념일 기사 |
| 정부·기업 **공식 원문**(보도자료·브리핑·백서) | 개인 블로그·커뮤니티·비주류 매체 |
| 수치·일정·대상 범위가 새로 확인된 보도 | 같은 보도자료를 받은 중복 기사(대표 1건만) |
| 국내 OTT 관점에 직접 영향(요금·기금·세제·규제·의무) | 사설·기고·칼럼(단, 제3자 평가로 의미가 크면 하이라이트에만 기록) |
| 해외 비교 기준이 되는 공식 발표·주요 매체 | 결말·스포일러 등 비정책 콘텐츠 |

---

## 6. 매일 09:00·15:00 KST 갱신 절차

**공동 작업 규칙 (Muse · Pickle · ChatGPT 공통)**

- 한국 시간 매일 09시와 15시에 점검한다. 오전은 전일 오후 이후 변동을, 오후는 오전 이후 추가 발표·정정·일정 변경을 중점 확인한다. 누락 방지를 위해 마지막 실제 반영 시점부터 다시 살핀다.
- ChatGPT에 두 회차를 예약한다. 다른 도구에서는 별도 중복 예약을 만들지 않는다. 같은 날 오전 갱신 이력이 있어도 오후 점검을 건너뛰지 않는다.
- 원문 URL·대상·사건·발표 시각을 대조한다. 날짜가 같은 후속 발표는 기존 이력과 구분한다. 푸시 직전에 main을 다시 확인하고 바뀌었으면 최신본에 미반영분만 합친다. 강제 푸시는 하지 않는다.
- 두 JSON의 update_cadence와 화면의 점검 시간은 동일하게 유지한다. 변동 없는 점검과 실제 데이터 갱신 시각은 구별한다.

0. 저장소 최신 상태 확인(`git pull`), `data/policy.json`·`data/security.json`의 `meta.as_of` 확인.
1. `data/sources.md`의 순서대로 조회:
   - **국회**: 의안 2219343(통합미디어법)·2218959(방발기금)·2212929/2214148(홀드백) 상태, 본회의·과방위·문체위 일정·의결.
   - **정부**: 정책브리핑·과기정통부·문체부·방미통위·개보위 새 보도자료, 방송통계포털 새 보고서, 입법예고.
   - **기업 공식**: SKT 뉴스룸·KT 블로그·LG유플러스 뉴스룸·쿠팡 뉴스룸·쿠팡 보안 페이지·티빙 공지.
   - **보안 행사·규제**: 과기정통부 합동조사단·직권조사, 개보위 전체회의, 금융위·금감원, 행사 공식·보안 전문지.
   - **주요 언론**: 위에서 확인된 새 사실을 교차 확인·시점 기록용으로만.
2. **신규 변동만** 반영:
   - 정책: `agendas[].articles` 맨 앞 추가, `latest_change`·`stage`·`stage_detail`·`what_changes` 갱신, `policy.updates` 맨 앞 추가.
   - 보안: `companies[].recent_issues` 맨 앞 추가(최근 4건 유지) + `timeline` 끝에 추가, `joint_team_status`·`status_detail` 갱신, `notable_pr_highlights` 후보 검토.
   - 새 합조단·새 아젠다·새 소스는 §3·§4 확장 절차로 추가.
3. `meta.as_of` = 오늘 날짜(YYYY-MM-DD), `meta.last_updated` = 지금 시각(+09:00), `meta.data_through` = 이번에 확인한 마지막 보도일.
4. 검증(§7) → 커밋 → 푸시. Pages 반영 후 라이브 URL에서 HTTP 200 확인.

**변동이 없을 때**: `meta.last_updated`만 바꾸는 빈 커밋은 하지 않는다(단, 사용자가 요청하면 `chore(data): daily check YYYY-MM-DD (no change)`로 남겨도 된다).

**커밋 메시지 규칙**

- `chore(data): daily update YYYY-MM-DD` — 일일 데이터 갱신
- `feat(data): add agenda <id>` / `feat(data): add joint-team case <id>` — 새 아젠다·합조단 슬롯 추가
- `fix(data): correct <내용> YYYY-MM-DD` — 팩트 정정
- `feat(ui): …` / `docs(rules): …` — 화면·규칙 변경

---

## 7. 검증 체크리스트 (커밋 전)

```bash
# 1) JSON 문법
python3 -m json.tool data/policy.json > /dev/null && echo policy OK
python3 -m json.tool data/security.json > /dev/null && echo security OK

# 2) JS 문법 (node가 있으면)
#    index.html의 <script> 내용을 추출해 node --check 로 확인
python3 - <<'EOF'
import re
s=open('index.html',encoding='utf-8').read()
open('/tmp/dashboard.js','w',encoding='utf-8').write(re.search(r'<script>(.*)</script>',s,re.S).group(1))
EOF
node --check /tmp/dashboard.js && echo JS OK

# 3) 프라이버시 grep — 아래 단어가 하나라도 나오면 커밋 중단
grep -rniE "내부 회의|회의록|mj\.lee68|dlsxjzm@|drive\.google|docs\.google|slack|okta|0831 전략|내부 이행률" . --exclude-dir=.git
#    추가로 조직명·팀원 실명·내부 수치(내부 회의록에만 있는 숫자)를 사람이 한 번 더 검토한다.

# 4) 링크 상태(신규 URL만)
curl -sS -L -o /dev/null -m 15 -A "Mozilla/5.0" -w "%{http_code} %{url_effective}\n" "<URL>"
```

- GitHub Pages 반영(보통 1~2분) 후 `https://dlsxjzm-ship-it.github.io/cpr-agenda/` 와 `./data/policy.json`, `./data/security.json`이 HTTP 200인지 확인한다.
- `curl`이 SSL 인증서 체인 문제로 실패하는 한국 사이트(ISEC·SECON·PIS FAIR·CISO KOREA 등)는 `web_fetch`로 내용을 확인하고 `status`에 그렇게 적는다.

---

## 8. 다른 AI로 이관할 때 (복붙 프롬프트)

> 아래 프롬프트를 새 AI에게 그대로 붙여넣으면 된다.

```
너는 공개 저장소 github.com/dlsxjzm-ship-it/cpr-agenda 의 CPR 아젠다 대시보드를 갱신하는 담당자다.
1) RULES.md → data/policy.json → data/security.json → data/sources.md 순서로 읽어 규칙과 스키마를 파악해라.
2) 오늘 날짜(Asia/Seoul) 기준으로 data/sources.md의 1차 소스(국회 의안정보시스템·정부 부처 보도자료·기업 공식 뉴스룸·보안 행사·규제기관)를 확인하고, 신규 변동만 RULES.md §6 절차대로 반영해라.
3) 공개 저장소다. 회사 내부 정보·회의록·조직명·팀원 실명·이메일·내부 문서 링크는 절대 넣지 마라(§1). 날짜·수치·‘없음/미확인’을 지어내지 말고, 모든 항목에 실제로 확인한 URL을 인라인으로 달아라(§2). 해석은 ott_view 또는 why 필드에만 써라.
4) 반영 후 §7 검증(JSON·JS 문법, 프라이버시 grep)을 통과시켜라.
5) 커밋 메시지는 chore(data): daily update YYYY-MM-DD 형식으로 하고 푸시한 뒤 GitHub Pages 라이브 URL에서 200 응답을 확인해라.
6) 마지막으로 오늘 새로 확인된 변동(아젠다/기업별), 바뀐 스테이지·합조단 상태, 새 하이라이트 후보, 확인하지 못한 항목을 짧게 보고해라.
```

---

## 9. 변경 이력

- 2026-12-28 — 공개 표기 중립화: 티빙의 `role` 라벨을 중립 표현(`OTT·플랫폼 사례`)으로 바꾸고, 공개 주소에는 어떤 기업(티빙 포함)도 운영자 소속을 드러내는 표현을 쓰지 않는다는 규칙을 §1에 추가.
- 2026-12-27 — v1 초기 구축. 정책 아젠다 6개(핵심 4: 통합미디어법·방발기금·홀드백·K-OTT·글로벌 지원 / 추가 2: 방미통위 해외 OTT 실태조사·국회 일정), 보안 기업 10개(매트릭스 6 + 추적 슬롯 4), 하이라이트 19건, 2027 포럼 16건, 1차 소스 33개(정책 15 + 보안 18), 발굴 추천 소스 6개.
