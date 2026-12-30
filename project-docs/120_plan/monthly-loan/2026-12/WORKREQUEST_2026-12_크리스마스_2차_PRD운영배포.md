# [개발자 -> 깃 & 배포 관리자 전달]

**작성일:** 2026-11-30
**작성자:** 쮸티12-6호 (ClaudeCode Web)
**레포:** `sirjuseyo-web`
**단계:** **2차 — PRD 운영 배포 (`main` 선별 반영)**

---

`sirjuseyo-web` **T-204~T-211, T-216, T-217 12월 merry X-mas 대출** PRD 운영 배포 요청드립니다.

**댄디어빠쮸너야님 라이브 DEV 테스트 완료했습니다 (2026-11-30, 모바일 포함).**
1차 요청서(DEV 머지 + DEV preview)는 PR #38 / PR #39로 반영 완료 확인했습니다(Ser7-6호 완료보고, WT-211 5차 접수).

## 선행 완료 상태

- DEV merge commit: `6534b4d` (PR #38 `feature/T-211-dec-images -> dev`)
- DEV preview main merge commit: `64e55f8` (PR #39, 선별 9개 파일)
- 라이브 DEV URL 테스트 완료 — 홈/12월 소개/신청 폼(모바일)/검사기(CTA 앱링크, 모바일) 전부 정상 확인

## ⚠️ PRD 운영 배포 요청 파일 — 5개

```
index.html
monthly-loan/2026-12/index.html
monthly-loan/apply/apply.html
js/menu.js
tip/loan-checker/month-config.js
```

| 파일 | 관련 T-ID | 관련 커밋 |
|---|---|---|
| `index.html` | T-206 | `4c510b5` |
| `monthly-loan/2026-12/index.html` | T-205 | `f6e9e3f`, `116ea3a` |
| `monthly-loan/apply/apply.html` | T-209 | `550f466` |
| `js/menu.js` | T-208 | `eae28d1` |
| `tip/loan-checker/month-config.js` | T-207 | `93d4162` |

### ⚠️ `month-config.js` 반영 필수 사유(11월 WT-201/202와 동일 패턴 재확인)

1차 DEV preview(PR #39)에서 `tip/loan-checker/month-config.js`를 **그대로 `main`에 올리지 않고** `month-config-dev.js`로 포크해 DEV 전용으로만 분리하셨습니다(관리자 완료보고서에서 직접 확인). 그 결과 **이 파일의 12월 변경분(`'2026-12'` 객체)이 아직 `main`에 전혀 반영되지 않은 상태**임을 `origin/main` 직접 grep으로 재확인했습니다.

```
origin/main:tip/loan-checker/month-config.js → '2026-12': 객체 키 0건
                                                 (reviewPeriod 날짜값 '2026-12-01'은 11월 블록 소속, 별건)
origin/main:index.html                        → 12월/merry X-mas 문구 0건(11월 그대로)
origin/main:monthly-loan/2026-12/index.html   → 경로 자체 없음(404, 예상대로)
origin/main:monthly-loan/apply/apply.html     → data-breadcrumb 등 '2026-11' 그대로
origin/main:js/menu.js                        → CURRENT_MONTH = '2026-11' 그대로
```

PRD HTML(`index.html`, `tip/loan-checker/index.html`)은 `-dev` 접미사 없는 원본 경로(`month-config.js`)를 그대로 참조하고 있어, 이번에 원본 파일을 `main`에 반영하면 **DEV용 `month-config-dev.js`는 건드리지 않고도** PRD에 바로 적용됩니다.

## ✅ 이미 `main`에 반영된 것 — 재반영 불필요

1차 DEV preview(PR #39)에서 이미 올라갔습니다. **확인만** 해주시면 됩니다.

- `monthly-loan/2026-12/assets/*` 이미지 4개(T-211)

## 🚫 반영하지 말아 주십시오

- `project-docs/**` — `dev`까지만. `main` 반영 대상 아님
- DEV 전용 파일(`index-dev.html`, `monthly-loan/2026-12/index-dev.html`, `apply-dev.html`, `menu-dev.js`, `month-config-dev.js`) — 이미 1차에서 반영 완료, 추가 작업 없음

## ⚠️ 브랜치 정합 상태

```
origin/main ↔ origin/dev :  main only 68 / dev only 588  → diverged
origin/main 최신 : 64e55f8 (PR #39 DEV preview merge)
origin/dev  최신 : 6534b4d (PR #38)
```

- **전체 `dev -> main` 병합 금지.** 위 5개 파일만 선별 반영해 주십시오.
- 1차 때(main only 66 / dev only 527)보다 격차가 더 커진 상태입니다.

## PRD 운영 확인 URL

- `https://www.sirjuseyo.com/`
- `https://www.sirjuseyo.com/monthly-loan/2026-12/`
- `https://www.sirjuseyo.com/monthly-loan/apply/apply.html` (리다이렉트 동작 확인)
- `https://www.sirjuseyo.com/tip/loan-checker/` (12월 정보 노출 확인)
- `https://www.sirjuseyo.com/js/menu.js` → `CURRENT_MONTH = '2026-12'`

## 반영 후 확인 요청 항목

- 홈 라이브뱃지 `12월 대출`, 이달의 대출 카드 `1️⃣2️⃣🈷️ merry 🎄X-mas`, 링크 `/monthly-loan/2026-12/`
- 홈 gift-box 이미지 `Ornament-Gift_Dec-Loan.png` 표시(투명 PNG)
- 12월 페이지 h1·슬로건("캐럴이 흐르는 계절, 연말 준비에 온기를 더해요")
- 12월 페이지 이벤트명 `산타🎅대출`, 운영 `11/26~12/25`, 접수상태 분리 문구(§7-X) 정상 노출
- 신청 폼 접속 시 앱링크 리다이렉트 정상
- 검사기 접속 시 12월 콘텐츠 정상 노출(`month-config.js` 반영 확인)
- `menu.js` `CURRENT_MONTH = '2026-12'`
- 과거 11월 워딩 잔존 0건

## 검증 (개발자 측 완료분)

- 전환 대상 파일 전수 grep — 과거 11월 워딩 잔존 **0건**(라이브 파일 기준)
- `node --check` 통과 — `menu.js` / `month-config.js`
- `origin/main` 실측 확인 — 5개 파일 전부 12월 변경분 **미반영 상태임을 직접 grep으로 확인**(위 표 참조), PRD 요청 누락 없음
- 댄디어빠쮸너야님 **로컬 테스트 + 라이브 DEV 테스트 전 항목 완료**(2026-11-30)

## 커밋

- `4c510b5` `feat(home): T-206 홈 화면 "이달의 대출" 카드 12월 전환`
- `f6e9e3f` `feat(monthly-loan): T-205 12월 merry X-mas 대출 페이지 신규 생성(DEV/PRD)`
- `116ea3a` `fix(monthly-loan): T-205 2차 — 사장님 DEV 테스트 교정 2건 반영`
- `550f466` `fix(apply): T-209 apply.html/apply-dev.html 잔존 11월 경로 수정`
- `eae28d1` `feat(menu): T-208 menu.js/menu-dev.js CURRENT_MONTH 2026-12 갱신`
- `93d4162` `feat(loan-checker): T-207 month-config.js 12월 블록 추가`

> 전체 9개 T-ID는 1차 요청서 및 PR #38 참조. 위는 PRD 대상 5개 파일에 해당하는 커밋만 발췌했습니다.

## 문서

- `project-docs` — 코드와 같은 레포·같은 브랜치(`feature/T-211-dec-images`), PR #38에 포함되어 `dev` 반영 완료
- ⚠️ `main` 선별 반영 대상 **아님**
- 1차 요청서: `project-docs/120_plan/monthly-loan/2026-12/WORKREQUEST_2026-12_크리스마스_1차_DEV머지_DEVpreview.md`
- 1차 완료보고(원문): `project-docs/00_core_ops/WORK_THROUGH_클로드코드_쮸티12-6호_20261112.md` WT-211 5차 하단

## 한 줄 버전

`sirjuseyo-web T-204~T-211/216/217 12월 merry X-mas 대출, 대표님 로컬+라이브 DEV 테스트 완료했습니다. PRD 운영 파일 5개(index.html, monthly-loan/2026-12/index.html, apply.html, js/menu.js, month-config.js)를 main에 선별 반영 부탁드립니다. 1차에서 month-config.js가 month-config-dev.js로 포크되고 원본은 반영 안 된 상태라 origin/main 실측으로 재확인했습니다. 이미지 4개는 PR #39에서 이미 main 반영됐으니 확인만 해주시면 되고, main/dev가 diverged(main 68 / dev 588)이므로 전체 dev -> main 병합은 금지입니다.`
