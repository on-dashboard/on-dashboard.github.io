# ON DASHBOARD 자료 반영 가이드 (Claude용)

https://on-dashboard.github.io/ 는 이 저장소(`on-dashboard/on-dashboard.github.io`, 브랜치 `main`)로 공개되는 DC Cabinet 납기·PO 대시보드입니다.

## 파일 구조 (2026-11 개편)

| 파일 | 역할 | Claude가 수정? |
|---|---|---|
| `index.html` | **첫 화면 · 종합 현황** (2026-12-28 개편). 왼쪽 메뉴로 `dashboard.html`(탭별) · `invoice.html` · `cashflow.html`을 안에서 엽니다. 회수 · 순현금 · 이슈 숫자는 각 보드의 `INVPO` `INVMS` `INVLOG` · `CF` · `ISS`를 자동으로 읽습니다. 직접 고칠 값은 아래 "종합 현황 갱신" 참고. `#edit=` 링크는 `board.html`로 넘깁니다. | 예 (`OV` · `V` · `S`) |
| `board.html` | 웹 편집 껍데기 (2026-11-12에 `index.html`에서 이름 변경). `dashboard.html`을 불러와 보여 주고, 편집 버튼·편집자 관리·저장을 담당합니다. | 아니요 |
| `dashboard.html` | **납기·PO 보드 본체.** Claude가 만드는 단일 HTML 그대로입니다. | **예** |
| `invoice.html` | **INVOICE TRACKER.** `<script>` 맨 위 `INVPO` · `INVMS` · `INVLOG` · `INVCO` · `INVCOMM` 배열이 데이터입니다. 새 Invoice Tracker 엑셀을 받으면 이 배열만 갱신합니다. | 예 (데이터 배열) |
| `cashflow.html` | **CASH FLOW.** `<script>` 맨 위 `CFSET`(기준일·환율)과 `CF`(원장: 수금·지급 이벤트) 배열이 데이터입니다. 새 Cash Flow Tracker를 받으면 원장 시트로 `CF`를 다시 만듭니다. 월별 합계·KPI는 자동 계산. | 예 (데이터 배열) |
| `editors.json`, `fonts/` | 편집 권한, 글꼴 | 아니요 |
| `invoice-edit.json` | INVOICE TRACKER 웹 편집 비밀번호(암호화된 토큰). invoice.html 편집 버튼이 사용 | 아니요 |

사용자의 PC에는 자동 업로드가 설치돼 있어, Claude가 만든 대시보드 HTML을 **다운로드하면 그대로 `dashboard.html`로 올라갑니다.** 따라서 평소처럼 완성된 단일 HTML 파일을 만들어 주면 됩니다.

## 꼭 지킬 것

0. `invoice.html`도 웹에서 비밀번호로 편집됩니다(커밋 메시지 `웹 수정 · INVOICE TRACKER · …`). 데이터 배열(`INVPO` `INVMS` `INVLOG` `INVCO` `INVCOMM`)은 **JSON 형식(큰따옴표, 끝 쉼표 없음)**을 지켜야 웹 저장이 됩니다. 고치기 전에 반드시 최신본을 받으세요.

1. **작업을 시작하기 전에 최신본을 기준으로 삼으세요.** 웹에서 다른 사람이 고친 내용이 들어 있을 수 있습니다.
   최신본: https://raw.githubusercontent.com/on-dashboard/on-dashboard.github.io/main/dashboard.html
   (가져올 수 없으면 사용자에게 이 파일을 달라고 하세요. 예전 대화의 버전을 그대로 고치면 웹 수정이 사라집니다.)
2. 결과물은 **완성된 단일 HTML 파일 하나**입니다 (`fonts/` 상대 경로 유지, 외부 라이브러리 없이).
3. 아래 "웹 편집 호환 규칙"을 지켜야 웹에서 계속 고칠 수 있습니다. 규칙을 벗어난 부분은 웹 편집 패널에서 "찾지 못함"으로 빠질 뿐 화면은 정상입니다.
4. GitHub 도구(커넥터, Claude Code)로 직접 올릴 수 있으면 `dashboard.html`에 커밋하고, 커밋 메시지는 `클로드 버전 · <반영 자료> · Claude`로 하세요. `board.html`은 절대 덮어쓰지 마세요.
5. 끝나면 바뀐 내용을 한국어로 짧게 정리해 주세요 (항목별 이전 → 새 값).

## 웹 편집 호환 규칙 (형식만 유지, 내용은 자유)

- 데이터 배열은 `<script>` 안에서 **리터럴 배열**로 둡니다:
  `var ITEMS=[…];` (일정·이슈), `var SH=[…];` (항차), `var INV=[…];` (청구·입금), 생산·품질 탭의 `var PR=[…];` (공정 진척).
  배열 안에서 쓰는 상수는 `var A9_10=["A9","A10"];`처럼 문자열 배열로만 정의하세요.
- ITEMS 항목 형식: `{t:[표시탭…],a:"영역",o:"담당",d:"YYYY-MM-DD 또는 \"\"",x:"내용",s:"open|prog|risk|done",p:[프로젝트…],k:1(핵심일 때)}`
  - t: sch 일정, ms 마일스톤, cost 비용, prod 생산·품질, logi 물류·PO, risk 이슈 / a: sch, ms, cost, q(품질), l(물류), risk / o: "ACE" | "대홍" | "On Energy" / p: A9 A10 C1 W1 CF GE EG
- 상단 배너: `<span class="lead">오늘 쟁점</span>` 바로 다음 `<span>…</span>`에 문구 (굵게는 `<b>`만), 그 뒤 `<span class="dd" id="bnDd">`.
- 기준 문서: `<span class="asof">기준 <span id="today"></span> · …</span>` / 출처: `<span>출처: …</span>`
- KPI: `var kp='<div class="kpis">'` 아래 한 줄에 카드 하나씩
  `+'<div class="kpi"><span class="l">제목</span><span class="v">값<small>단위</small></span><span class="s">설명</span></div>'` (빨간 카드는 `class="kpi k-bad"`). 계산식(`'+ddTxt(…)+'`)이 든 칸은 웹에서 잠깁니다.
- 생산품질일보: `var daily=panel("q","생산품질일보 MM/DD","NN주차",'<div class="stats"><div class="stat"><div class="l">…</div><div class="v">값<small>단위</small></div><div class="s">…</div></div>…</div>'+tbl(["첫 열 제목","일정","내용"],[[…],[…]],{}),5);`
- 검사·서류: `var ins=panel(…,tbl([헤더],[["구분","일정",stDot("good|mid|bad|off","상태"),"비고"],…],{}),…);`
- 공정 진척 표 설명: `var prog=panel("q","항차별 공정 진척","설명",…)`

## 자주 하는 반영

- **새 일보**: 일보 패널(제목·주차·숫자 카드·표), PR 진척 %, 관련 KPI, 완료된 ITEMS의 `s`를 `done`, 배너, `asof`의 일보 날짜.
- **입금 확인**: `INV[].paid`에 날짜, 입금 KPI 카드, 관련 ITEMS를 `done`.
- **일정 변경**: `SH[]`의 날짜와 표시용 문자열(`win`, `fat`), 관련 ITEMS.
- **종합 현황 갱신 (`index.html`)**: 자료를 반영할 때마다 `OV`의 `asof`(기준일) · `shipped`(누적 출고) · `ship`(항차 진행) · `sales`(월별 매출 인식) · `todo`(주요 일정) · `upd`(최근 업데이트, 5건 유지)를 고칩니다. 선박 일정은 `V`(출항 · 경유 · 도착 일시, 실린 배치 · 수량), 미국 도착지는 `S`입니다. 배열 이름이나 형식을 바꾸면 자동 연결이 끊기니 주의하세요. 공개 사이트이므로 도착지는 도시 · 우편번호까지만 적습니다.
- **월별 매출 인식 입체 막대**: `OV.sales`의 월별 [프로젝트, 면수, 단가]만 고치면 막대 · 합계 · 정보창이 함께 바뀝니다. `dashboard.html` 매출 탭(출고 + 60일)의 면수와 맞춥니다. 대홍 발주가 나면 미발주 표시(1)를 0으로 바꿉니다.
- **종합 현황 한 화면 배치**: 너비 1180px 이상이면 `html.fit`이 붙어 스크롤 없이 창 높이에 맞춥니다(`fitUp`, 배율 `--z` .85~1.45). `todo` · `upd`는 각 5건, 문구는 한 줄(약 25자)로 유지합니다. 빽빽하지 않게: 보조 설명은 첫 화면에 넣지 않고 상세 화면에 둡니다.
- **종합 현황 연도별 현황**: 출고 수량은 `OV.ship26`(확정) · `ship27`(계획)을 직접 고치고, 수주 · 입금 · 포캐스트는 `INVPO` · `INVMS` · `CF` · `FC`에서 자동 계산합니다(환율 `CFSET.fx`).
- **종합 현황 겹친 카드**: `.stk` 안에 `.cd` 두 장이 한 묶음입니다. 오른쪽 띠를 누르면 앞 카드가 넘어가고, 카드를 누르면 `data-go` 화면으로 이동합니다(`data-jump`는 이동 후 찾아갈 제목). 긴급 이슈는 오른쪽 가장자리 탭이며 `dashboard.html`의 `ISS` 중 `lv:3`을 자동으로 보여 줍니다.
- **항차 출고 완료 시**: 배가 정해지기 전에도 `dashboard.html`의 `WAIT`(출고 완료 · 선적 대기)와 `index.html`의 `V`에 반드시 추가합니다. 선박이 확정되면 `WAIT`에서 `VOY`로 옮깁니다(출항 전이면 화면이 자동으로 "출항 예정"으로 표시).
- **문구 기준**: 질문형 · 구어체 금지("돈은 얼마나 받았나요?" ✕ → "현 기준 회수 금액" ○). 명사형 · 개조식으로 짧게, 단 처음 보는 사람도 이해할 쉬운 단어를 씁니다. 색은 에이스 청록(#319f9c) · 진회색(#404040), 빨강은 긴급에만. 글꼴은 Spoqa Han Sans Neo.
- **액션 보드 (`ACT`)**: 자료를 반영할 때마다 함께 갱신. `now`(현재) `fix`(해결) `st`(risk 위험·prog 진행·wait 회신 대기·plan 예정) `d`(기한) `steps`([할 일, 완료 1/0, 담당, 날짜, 제안이면 1]). 끝난 카드는 빼고 새 목표를 추가.
- **이슈 탭 (`ISS` · `IDONE` · `IPIPE` · `IGLO`)**: 처음 보는 사람도 이해할 쉬운 단어로, 개조식으로 씁니다. `ISS`는 `what` 현황 · `why` 영향 · `how` 대응 방안 · `st`(0 발견 1 원인 파악 2 해결 중 3 고객 확인 4 완료) · `lv`(3 긴급 2 주의 1 관리). 해결되면 `ISS`에서 빼고 `IDONE` 맨 앞에 추가. 항차가 이동하면 `IPIPE`, 새 용어를 쓰면 `IGLO`도 갱신. 실무 원본은 계속 ITEMS에 남깁니다.
- **새 이슈**: ITEMS에 추가 (중요하면 `k:1`, 위험이면 `s:"risk"`).


---

# Outlook 메일 트래킹 (Microsoft 365 커넥터)

사용자(김민구, ACE)가 "메일 트래킹 해 줘", "오늘 메일 정리", "회신 대기 확인" 등을 요청하면 Microsoft 365 커넥터로 Outlook을 검색해 아래 3가지를 합니다. 메일을 **보내거나 삭제·이동하지 마세요.** 회신 독촉 메일은 초안만 만들어 사용자에게 보여 줍니다.

## 대상 메일

- 기간: 요청에 기간이 없으면 **최근 7일** (회신 대기는 최근 30일).
- 프로젝트 관련으로 보는 기준 (하나라도 해당):
  - 상대 도메인/회사: On Energy, 대홍전기, Crusoe, KOMERI, KTR, AkzoNobel, 물류 업체
  - 키워드: DC Cabinet, Abilene, Childress, Warrenton, Coffee, GoldenEye, Eagle, PO-0001, 503-, FAT, Audit, UL, IP55, EPB, MCB, SPD, 항차, 출고, 일보, 인보이스, Invoice, Delivery, Release
- 광고·뉴스레터·시스템 알림은 제외.

## 1) 회신 대기 추적

- **내가 보낸 메일** 중 질문·요청·승인 요청이 있고, 같은 대화(Conversation)에 상대 회신이 없는 것.
- **내가 받은 메일** 중 나에게 질문·요청했는데 내가 아직 답하지 않은 것도 따로 표시.
- 표로 정리: `보낸 날 | 상대(사람·회사) | 제목 | 요청 내용 한 줄 | 경과 영업일 | 권장 조치`
- 경과 5영업일 이상은 **위험**, 3영업일 이상은 **주의**. 위험 건은 정중한 리마인드 초안(영어/한국어는 원 메일 언어)을 같이 제시.

## 2) 프로젝트 메일 요약

- 주제별로 묶기: 일정·출고 / FAT·검사·UL / 품질·자재 / 비용·인보이스·입금 / PO·계약 / 물류
- 각 항목: 날짜, 보낸 사람, 핵심 1~2줄, 결정 사항, 내가 해야 할 일(기한)
- 마지막에 "대시보드 반영 제안" 목록 (아래 3번에 넣을 것)

## 3) 대시보드 반영

- 위 규칙(웹 편집 호환 규칙)대로 최신 `dashboard.html`을 가져와 수정합니다.
- 메일에서 나온 일정·이슈는 `ITEMS`에 추가/갱신합니다:
  - 회신 대기: `x:"[회신 대기] 상대 · 제목 요지 (보낸 날 MM/DD)"`, `a:"risk"`, `t:["risk"]`, `o`는 **회신해야 하는 쪽**(On Energy·대홍·ACE), `d`는 보낸 날 + 5영업일, `s`는 경과 5영업일 이상이면 `"risk"` 아니면 `"open"`, 중요하면 `k:1`.
  - 회신이 오면 해당 항목을 `s:"done"`으로 바꾸고 `x` 끝에 `· MM/DD 회신`을 붙입니다.
  - 일정 변경·입금·검사 결과 등은 기존 항목을 찾아 갱신하고, 없으면 새로 추가합니다.
- 반영 전에 **바꿀 목록(이전 → 새 값)을 먼저 보여 주고** 사용자가 확인하면 반영합니다. (사용자가 "바로 반영"이라고 하면 확인 없이 진행)
- 반영 방법: GitHub 도구가 있으면 `dashboard.html`에 직접 커밋(`메일 반영 · MM/DD · Claude`). 없으면 완성된 HTML 파일로 주면 사용자 PC의 자동 업로드가 올립니다.
