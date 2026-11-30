# [개발자 -> 깃 & 배포 관리자 전달]

**작성일:** 2026-11-30
**작성자:** 쮸티12-6호 (ClaudeCode Web)
**레포:** `sirjuseyo-web` (`https://github.com/sirjuseyo/sirjuseyo-web.git`)
**단계:** **1차 — DEV 반영(`feature -> dev` 머지) + DEV preview 배포(`main` 선별 반영)**

---

`sirjuseyoWeb` **T-204~T-211, T-216, T-217 12월 merry X-mas 대출 전환** 작업 완료했습니다.

`feature/T-211-dec-images` 원격 푸시 완료했고 PR은 `#38`(`feature/T-211-dec-images` → `dev`)입니다.

## 작업 내용

12월 merry X-mas 대출 전환 9개 T-ID, 댄디어빠쮸너야님 DEV 테스트 완료(2026-11-30).

- **T-204** 12월 월별 대출 기획서 작성(`PLAN_2026-12_크리스마스_기획서.md` v0.12, 전체 15회차)
- **T-205** `monthly-loan/2026-12/` 월별 대출 페이지 신규 생성(DEV/PRD, 2회차 — 생성/DEV 교정 2건)
- **T-206** 홈 화면 "이달의 대출" 카드 12월 전환(라이브뱃지·카드타이틀·gift-box 경로·신청버튼)
- **T-207** 검사기 `month-config.js` `'2026-12'` 객체 신규 추가
- **T-208** `menu.js`/`menu-dev.js` `CURRENT_MONTH` → `'2026-12'`
- **T-209** 신청 폼(`apply.html`/`apply-dev.html`) `data-back`/`data-breadcrumb` 잔존 11월 경로 2곳 수정(리다이렉트 로직 자체는 불변)
- **T-210** Phase 8~11 일괄 점검(워딩 전수조사·popup.js 포인트 로직·죽은코드·CTA 연결) — 코드 변경 없음, 검증만
- **T-211** 이미지 에셋 4종 실제 제작·배치·재인코딩(`formatOptions 65`)
- **T-216** 앱(Android/iOS) 팀 12월 콘텐츠 인수인계 문서 작성(`project-docs/130_handover/`, CTA 구현 디테일 제외)
- **T-217** Notion 첨부용 단독(standalone) HTML 4종 제작(`project-docs/120_plan/`, 라이브 배포 대상 아님)

## ⚠️ DEV preview 선별 반영 요청 파일 (`main`)

이 파일들이 `main`에 올라가야 `https://www.sirjuseyo.com/index-dev.html` 등이 실제로 바뀝니다.

**DEV 전용 파일**
- `index-dev.html`
- `monthly-loan/2026-12/index-dev.html` (신규)
- `monthly-loan/apply/apply-dev.html`
- `js/menu-dev.js`

**DEV/PRD 공유 파일** (DEV 페이지도 참조하므로 DEV preview에 필수)
- `tip/loan-checker/month-config.js` — `'2026-12'` 객체 추가분. 없으면 검사기 DEV가 11월로 폴백됩니다. (검사기 `index-dev.html`/`app.js`/`popup.js` 자체는 이번 회차 변경 없음)

**이미지 자산 4개** (DEV/PRD 동일 경로 참조 + 앱 팀이 GitHub Raw로 가져갑니다)
- `monthly-loan/2026-12/assets/Market-Lights_Dec-Loan-001.jpg` (히어로, 480,643B)
- `monthly-loan/2026-12/assets/Gift-Wrap_Dec-Loan-001.jpg` (하단 이벤트, 264,255B)
- `monthly-loan/2026-12/assets/Ornament-Gift_Dec-Loan.png` (홈 gift-box, **투명 PNG 2.5MB — 압축 금지**)
- `monthly-loan/2026-12/assets/banner_xmas-dec-001_gitlab.jpg` (앱 배너, 358,835B — 텍스트 베이크인 정상, GitLab 담당자 별도 업로드 예정)

- 원본 PNG 백업 3개(`Market-Lights_Dec-Loan-001.png`, `Gift-Wrap_Dec-Loan-001.png`, `banner_xmas-dec-001_gitlab.png`)는 레포 보관용이며 라이브 페이지가 참조하지 않아 `main` 반영 불필요합니다.

## 🚫 주의 — PRD 운영 파일은 이번에 반영하지 말아 주십시오

아래 4개는 **2차(PRD 운영 배포) 요청서**에서 별도로 요청드립니다.
댄디어빠쮸너야님이 라이브 DEV URL에서 실기기 테스트를 마치신 **후에만** 나갑니다.

- `index.html`
- `monthly-loan/2026-12/index.html`
- `monthly-loan/apply/apply.html`
- `js/menu.js`

## DEV preview 확인 URL

- `https://www.sirjuseyo.com/index-dev.html`
- `https://www.sirjuseyo.com/monthly-loan/2026-12/index-dev.html`
- `https://www.sirjuseyo.com/monthly-loan/apply/apply-dev.html` (리다이렉트 동작 확인)
- `https://www.sirjuseyo.com/tip/loan-checker/index-dev.html` (`month-config.js` 반영 후 12월 정보 노출 확인)
- 이미지 자산 4개 200 확인

## ⚠️ 브랜치 정합 상태 (반영 전 확인 필요)

```
origin/main ↔ origin/dev :  main only 66 / dev only 527  → diverged
```

- **전체 `dev -> main` 병합 금지.** 위 선별 반영 파일만 `main`에 올려 주십시오.
- 11월(T-182~T-200) 때(main only 62 / dev only 429)보다 격차가 더 커진 상태입니다. PRD 선별 반영(2차) 때도 전체 병합 대신 대상 커밋만 cherry-pick 또는 GitHub API 방식으로 반영 부탁드립니다.
- PR #38은 `dev` 기준 `MERGEABLE`/`CLEAN` 확인했습니다(충돌 없음).

## 검증 (로컬)

- 전환 대상 파일 전수 grep — 11월 워딩(`든든한 월동준비`/`김장🥬대출`/`monthly-loan/2026-11`) 잔존 0건(라이브 파일 기준, 과거 아카이브·STANDALONE은 보존 대상이라 정상)
- `node --check` 통과 — `month-config.js` / `menu.js` / `menu-dev.js`
- `month-config.js` — `'2026-12'` activePeriod(11/26~12/25)가 오늘 날짜를 포함해 자동 선택 확인
- `apply.html`/`apply-dev.html` — T-189(11월) 리다이렉트 스크립트(`location.replace`)·noscript 불변 확인, `data-back`/`data-breadcrumb` 2곳만 2026-12 교체
- 이미지 4종 규격·투명도 실측(`PIL` 알파 히스토그램), `file` 명령으로 진짜 JPEG 확인(`sips -s formatOptions 65` 재인코딩)
- CSS 레드&그린 테마("크리스마스 스웨터") 전체 반영 확인, 브랜드 고정색(홈카드 퍼플/오렌지 등)은 미변경 코드 확인
- 댄디어빠쮸너야님 **DEV 테스트 완료**(2026-11-30)

## 커밋 (코드)

- `f6e9e3f` `feat(monthly-loan): T-205 12월 merry X-mas 대출 페이지 신규 생성(DEV/PRD)`
- `116ea3a` `fix(monthly-loan): T-205 2차 — 사장님 DEV 테스트 교정 2건 반영`
- `4c510b5` `feat(home): T-206 홈 화면 "이달의 대출" 카드 12월 전환`
- `93d4162` `feat(loan-checker): T-207 month-config.js 12월 블록 추가`
- `eae28d1` `feat(menu): T-208 menu.js/menu-dev.js CURRENT_MONTH 2026-12 갱신`
- `550f466` `fix(apply): T-209 apply.html/apply-dev.html 잔존 11월 경로 수정`
- `ac9f399` `feat(monthly-loan): T-211 12월 이미지 에셋 4종 배치 및 재인코딩`

## 문서

- `project-docs` (같은 레포·같은 브랜치에 포함)
- 브랜치: `feature/T-211-dec-images` (코드와 동일 브랜치), PR `#38`
- 기획서: `project-docs/120_plan/monthly-loan/2026-12/PLAN_2026-12_크리스마스_기획서.md` (v0.12)
- 개발팀 전달용 완성본: `project-docs/120_plan/monthly-loan/2026-12/COMPLETE_2026-12_크리스마스_기획서_개발팀전달용.md`
- 앱 팀 인수인계: `project-docs/130_handover/HANDOVER_12월_merryXmas대출_sirjuseyoWeb_Android&iOS_20261129.md`(CTA 구현 디테일 제외)
- Notion 첨부용 단독 HTML 4종: `project-docs/120_plan/monthly-loan/2026-12/STANDALONE_2026-12_크리스마스_*.html`(라이브 배포 대상 아님, `main` 반영 불필요)
- 디자인 탐색 목업: `mockup-W204-xmas-redgreen-tone.html`(참고자료, 라이브 배포 대상 아님)
- 작업지침서 §4 개정: `project-docs/00_core_ops/WORK_INSTRUCTION(작업지침서)_Web_클로드코드_쮸티12-X호.md`(커밋/푸시 타이밍 규칙 명확화)
- 2대 문서: `project-docs/00_core_ops/TODO_BOARD_클로드코드_쮸티12-6호_20261112.md`, `WORK_THROUGH_클로드코드_쮸티12-6호_20261112.md`
- ⚠️ `project-docs`는 **`main` 선별 반영 대상이 아닙니다.** `dev` 머지까지만 반영해 주십시오.

## 한 줄 버전

`sirjuseyo-web T-204~T-211/216/217 12월 merry X-mas 대출 전환 완료, feature/T-211-dec-images 푸시 및 PR #38 생성 완료(MERGEABLE/CLEAN), 11월 워딩 잔존 0건·node --check 전 통과·이미지 4종 규격/투명도 실측 검증했습니다. 깃 & 배포 관리자님 feature -> dev 머지 + DEV preview 파일 main 선별 반영 부탁드립니다. main↔dev는 main only 66 / dev only 527로 diverged 상태이니 전체 dev->main 병합은 피해 주시고, PRD 운영 파일 4개는 대표님 라이브 DEV 테스트 완료 후 2차 요청서로 별도 요청드리겠습니다.`
