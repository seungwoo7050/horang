<p align="center">
  <h1 align="center">Horang</h1>
  <p align="center">한국 방문 외국인을 위한 7개 언어 오프라인 여행 안내 웹 앱</p>
  <p align="center"><strong>한국어</strong> | <a href="README.en.md">English</a> | <a href="https://horang.seungwoo7050.workers.dev">horang.seungwoo7050.workers.dev</a></p>
  <p align="center">Next.js 16 (Static Export) | React 19 | TypeScript | Zod | date-fns | nuqs | es-toolkit | Service Worker | Cloudflare Workers | Playwright</p>
</p>

## 미리보기

<p align="center"><img src="assets/screenshots/screens-dark.png" alt="야간 도착 다크 모드의 8개 안내 홈, 서울역 4호선 층별 경로, 시내버스 안내, 직원 제시 한국어 카드" width="880"></p>

<details>
<summary>라이트 모드 미리보기 펼치기</summary>
<p align="center"><img src="assets/screenshots/screens-light.png" alt="라이트 모드의 8개 안내 홈, 서울역 4호선 층별 경로, 시내버스 안내, 직원 제시 한국어 카드" width="880"></p>
</details>

## 한눈에 보기

인천공항에 내려 공항철도(AREX)를 타고 서울역에 도착하는 첫 한 시간부터, 홍대입구, 명동, 강남, 성수 시내 이동, 시내버스와 택시 탑승, 식당 키오스크 결제와 알레르기 및 비건 카드, 약국과 분실물 대처, 출국길 도심공항터미널 및 택스리펀드까지 한 단계씩 안내합니다. 7개 언어(`English`, `日本語`, `简体中文`, `繁體中文`, `Français`, `Español`, `Română`)를 지원합니다.

> 비공식 여행 도우미입니다. 철도 운영사(공항철도, 코레일, 서울교통공사)나 인천국제공항공사가 운영하지 않으며 제휴 관계도 없습니다.

## 주요 기능

| 화면 | 돕는 일 |
| --- | --- |
| **개찰구에서 막혔어요** | 원인(잔액 부족, 오류음, 반대 방향, 직통열차 승차권)을 고르고 해결 방법을 따라가거나 역무원에게 보여 줄 한국어 문장을 엽니다 |
| **어떤 카드?** | 현재 위치와 탑승 횟수에 따라 1회용 교통카드, 티머니, 기후동행카드 중 알맞은 카드를 고릅니다 |
| **공항철도: 직통 or 일반?** | 소요 시간과 요금을 나란히 비교하고 공식 시간표 기준 다음 열차 시각과 출국일 모드를 제공합니다 |
| **서울역 및 주요 역: 출구와 환승** | 서울역, 홍대입구, 명동, 강남, 성수역에서 무거운 짐이나 유모차를 끌고 이동할 엘리베이터 경로를 층별로 그려 줍니다 |
| **시내버스 및 택시 가이드** | 버스 앞문 승차와 뒷문 하차 태그 규칙, 30분 환승 할인, 현금 없는 버스 안내 및 택시 기사님 소통 카드를 제공합니다 |
| **식당, 키오스크, 식이제한 카드** | 키오스크 `010` 번호 입력 우회법, 해외 카드 IC 칩 결제 팁, 알레르기와 할랄 및 비건(육수, 젓갈 포함) 한국어 카드를 제공합니다 |
| **약국, 분실물, 출국 준비** | 약국 증상별 한국어 카드, 119 통역과 경찰민원24(`minwon24.police.go.kr`) 분실물 조회, T-Locker/T-Luggage, 서울역 도심공항터미널 및 택스리펀드를 안내합니다 |
| **직원에게 보여 주기** | 큰 글씨의 짧은 한국어 문장, 전체 화면 "크게 보기" 카드, 1330 관광통역안내전화 연결을 지원합니다 |

- 처음 방문한 뒤에는 **오프라인에서도 그대로 동작**합니다(서비스 워커 368개 자산 사전 캐시). 시간표와 층별 경로 지도도 모두 포함됩니다.
- 회원가입, 계정, 백엔드 서버, 사용자 추적 없이 순수 정적 사이트로 동작합니다.
- 모든 사실에 출처(A: 현장 실사, B: 공식 출처, C: 여행자 보고)와 마지막 확인 날짜를 함께 기록합니다.
- 라이트 및 다크 모드, 동작 줄이기(Reduced Motion), 강제 색상 모드, 스크린 리더 환경을 모두 검증합니다.

## 아키텍처

```mermaid
flowchart LR
    Content["콘텐츠 및 도메인 데이터<br/>claims(58), phrases(34), timetables(26x2)<br/>links(7), 5개 거점역 그래프, 7개 언어"] --> Guard["정적/테스트 검증<br/>Zod prebuild (Claim.superRefine)<br/>Vitest validateStation, TS AST i18n"]
    Guard --> Build["정적 빌드 및 후처리<br/>Next.js Static Export (out/)<br/>layoutRoute SVG 사전 배치<br/>368개 SW 프리캐시 + 67개 SHA-256 CSP"]
    Build --> Deploy["CI 검증 및 불변 배포<br/>serve-out.mjs 오프라인 E2E 통과<br/>out/ 재빌드 없이 Cloudflare Workers 배포"]
    Deploy --> Runtime["오프라인 런타임<br/>Browser <-> sw.js (canonicalPath)<br/><-> Cache Storage (horang-hash)"]
    Audit["주간 출처 감시<br/>sources.yml / check-sources.mts<br/>(외부 공식 페이지 대조 및 리포트)"] -. "읽기 전용 대조" .-> Content
```

## 핵심 기술 의사결정

### 1. 무서버 오프라인 전달, `canonicalPath` 캐시 키 정렬 및 라우트별 SHA-256 CSP 파이프라인

- **문제**: 공항 지하 승강장이나 로밍 전 음영 지역에서도 안내 화면이 즉시 열려야 하므로 런타임 서버 없이 `output: "export"` 정적 빌드를 선택했습니다. 그러나 정적 export에서는 요청별 CSP nonce를 쓸 수 없고, 첫 실배포 시 Next.js RSC 파일의 `$` 문자 경로 불일치와 `/404.html` 경로 때문에 13건의 HTTP 307 리다이렉트가 발생했습니다. 또한 초기 오프라인 E2E는 `context.setOffline(true)`가 서비스 워커의 fetch를 가로채지 못해 프리캐시가 비어도 통과하는 허점이 있었습니다.
- **해결**:
  - **콘텐츠 해시 서비스 워커와 경로 정규화**: 빌드 직후 [`scripts/postbuild-lib.mts`](scripts/postbuild-lib.mts)가 정적 산출물 368개 자산을 SHA-256으로 해싱해 [`scripts/sw.template.js`](scripts/sw.template.js)에 주입합니다. `canonicalPath`로 경로 조각의 퍼센트 인코딩(`$` -> `%24`)을 통일해 307 리다이렉트와 오프라인 RSC 캐시 미스를 제거하고, 잘못된 퍼센트 인코딩(`%E0%A4%A`)에서 `URIError`가 나지 않게 방어합니다.
  - **라우트별 SHA-256 인라인 스크립트 CSP**: `postbuild-lib.mts`가 모든 HTML 페이지의 인라인 `<script>` 해시를 추출해 67개 규칙(`_headers`, Cloudflare 100규칙 및 2000자 상한 검사 포함)을 생성하고 `404.html`에는 `<meta>` CSP를 주입합니다.
  - **프로덕션 동등 로컬 서버와 불변 아티팩트 배포**: [`scripts/serve-out.mjs`](scripts/serve-out.mjs)가 Cloudflare 307 리다이렉트와 `_headers` 재로드를 모사하고, [`.github/workflows/ci.yml`](.github/workflows/ci.yml)은 E2E를 통과한 `out/` 아티팩트를 재빌드 없이 그대로 Cloudflare Workers에 배포합니다.
- **검증**: [`playwright.config.ts`](playwright.config.ts)에 `PW_EXPERIMENTAL_SERVICE_WORKER_NETWORK_EVENTS=1`을 켜고 [`e2e/offline.spec.ts`](e2e/offline.spec.ts)에서 서비스 워커 네트워크 요청까지 차단(`blockedFromWorker > 0`)한 상태로 7개 언어 경로, 슬래시 없는 `/ja`, 깨진 인코딩 경로가 모두 캐시에서 열리는지 검증했습니다. CSP는 [`e2e/csp.spec.ts`](e2e/csp.spec.ts), 빌드 후처리 순수 함수는 [`scripts/postbuild.test.ts`](scripts/postbuild.test.ts)로 검증합니다.

### 2. 근거 등급(A/B/C) 콘텐츠 파이프라인, 7개 언어 단어 경계 수치 동기화 및 주간 출처 감시

- **문제**: 7개 언어로 번역하는 과정에서 교통 요금이나 막차 시각이 어긋나면 여행자가 현장에 고립됩니다. 전체 HTML 해시 비교 방식은 배너나 날짜 변경 때문에 오탐이 잦아 기각하고, 빌드 시점 스키마 계약과 표적 수치 감시 체계를 분리했습니다.
- **해결**:
  - **Zod v4 스키마 및 단어 경계 수치 동기화**: 58개 사실([`src/content/claims.json`](src/content/claims.json)), 34개 현장 문장([`src/content/phrases.json`](src/content/phrases.json)), 26x2 AREX 시간표([`src/content/timetables.json`](src/content/timetables.json)), 7개 외부 링크([`src/content/links.json`](src/content/links.json))를 UI 코드와 분리했습니다. [`src/content/schema.ts`](src/content/schema.ts)의 `Claim.superRefine`과 부정 전후방 탐색 기반 `hasNumber()`가 `data` 필드의 요금과 시간 숫자가 7개 언어 문장 전체에 정확히 존재하는지 검사해 `15,000` 속 `5,000`이나 `43` 속 `3` 같은 부분 문자열 오탐을 차단합니다([`scripts/check-content.mts`](scripts/check-content.mts)). 확인 기한 경과(staleness)는 긴급 배포를 막지 않도록 경고로 분리했습니다.
  - **주간 공식 출처 감시**: [`.github/workflows/sources.yml`](.github/workflows/sources.yml)이 매주 Node 22 무의존성 스크립트([`scripts/check-sources.mts`](scripts/check-sources.mts), [`scripts/sources-lib.mts`](scripts/sources-lib.mts))를 실행해 AREX 평일/휴일 시간표와 공식 페이지 수치를 대조하고, 해외 러너에서 차단되는 기관 사이트는 경고로 분리하며 [`scripts/sources-baseline.json`](scripts/sources-baseline.json)을 유지합니다. *(참고: `sources-lib.mts`의 `verifyClaimWithCiteguard`는 CI에 상시 연결되지 않은 선택적 로컬 감사 헬퍼입니다.)*
- **검증**: [`src/content/schema.test.ts`](src/content/schema.test.ts)에서 부분 문자열 수치 오탐 차단, 근거 등급 검증, 30/60일 및 90/180일 최신성 규칙을 검증하고, [`scripts/sources.test.ts`](scripts/sources.test.ts)와 [`scripts/timetable.test.ts`](scripts/timetable.test.ts), [`src/content/links.test.tsx`](src/content/links.test.tsx)로 외부 링크 및 시간표 파서를 검증합니다.

### 3. 결정론적 역사 엘리베이터 그래프 엔진(`src/station-map/`), 빌드 타임 SVG 사전 배치 및 URL 흐름 상태

- **문제**: 외부 지도 API는 오프라인에서 동작하지 않고, 클라이언트 런타임에서 SVG `getTotalLength()`를 계산하면 마운트 지연이 발생합니다. 또한 단계별 안내 상태를 React `useState`에만 두면 모바일 뒤로가기나 새로고침 시 상태가 유실되고, 고정 위치 버튼에서 빠른 더블탭 시 단계를 건너뛰는 문제가 생겼습니다.
- **해결**:
  - **직교 그래프 불변식 검증과 빌드 타임 SVG 사전 배치**: 서울역([`seoul-station.ts`](src/station-map/seoul-station.ts))과 홍대입구, 명동, 강남, 성수역([`hub-stations.ts`](src/station-map/hub-stations.ts))의 8개 경로(`3F` ~ `B7`)를 `walk`, `gate`, `elevator` 간선 그래프로 모델링했습니다. [`src/station-map/graph.ts`](src/station-map/graph.ts)의 `validateStation`이 노드 중복, 수직 엘리베이터 및 수평 이동 규칙, `claims`/`phrases` 참조 무결성을 검사하고, Server Component([`src/app/[lang]/station/page.tsx`](src/app/[lang]/station/page.tsx))가 빌드 타임에 `layoutRoute`를 실행해 층 생략 간격(`FLOOR_LEVEL` 기반 B3-B7 보정)과 정규화 진행률(`stepEnds`) 좌표를 사전 계산합니다.
  - **URL 기반 흐름 상태와 더블탭 가드**: [`src/components/useFlowHistory.ts`](src/components/useFlowHistory.ts)가 `useSyncExternalStore`로 `location.search`를 읽고 `history.state` 깊이를 추적해 앱 내 뒤로가기와 공유 딥링크 복귀를 일관되게 처리하며, 300ms/24px 시공간 더블탭 가드로 오조작을 막습니다(키보드 조작 비차단).
- **검증**: [`src/station-map/graph.test.ts`](src/station-map/graph.test.ts)(`verify:fast` 및 CI `check` 단계에서 실행)로 전 거점역 그래프 불변식과 층 생략 좌표 계산을 검증하고, [`src/components/useFlowHistory.test.ts`](src/components/useFlowHistory.test.ts) 및 [`e2e/flow-steps.spec.ts`](e2e/flow-steps.spec.ts)로 브라우저 뒤로가기, 딥링크, 더블탭 차단을 검증했습니다.

### 4. 추가 품질 설계 요약

- **TypeScript AST 미번역 검출과 7개 언어 동등성**: [`src/i18n/i18n.test.ts`](src/i18n/i18n.test.ts)가 TypeScript 컴파일러 API(`ts.createSourceFile`)로 `src/app/`과 `src/components/`의 JSX 텍스트, 표현식 문자열, 접근성 속성의 하드코딩 문구를 검출하고 7개 언어 100% 키 동등성과 126조합(320/390px x 7언어 x 9화면) 가로 오버플로 0px를 검증합니다([`e2e/flows.spec.ts`](e2e/flows.spec.ts)).
- **야간 도착 디자인 토큰, WCAG 대비 및 강제 색상 모드**: 다크 모드 기준 4단계 표면 계층(`bg`, `surface`, `surface-2`, `raised`)과 도형용/글자용 호박색 분리(3:1 및 4.5:1 대비), Windows `forced-colors` 11개 클래스 윤곽선 보존을 [`e2e/a11y.spec.ts`](e2e/a11y.spec.ts)로 검증하고, KST 시간표 계산([`next-departures.ts`](src/lib/next-departures.ts))은 뉴욕 타임존 고정 `page.clock` E2E([`e2e/next-train.spec.ts`](e2e/next-train.spec.ts))로 검증합니다.
- **번들 예산 게이트 및 PR 프리뷰**: [`scripts/check-bundle-budget.mts`](scripts/check-bundle-budget.mts)가 정적 산출물(`out/`)의 단일 JS 청크(550KB 상한, 실측 513.4KB), 총 프리캐시 용량(14MB 상한, 실측 12.09MB / 378파일), 11개 필수 오프라인 경로 존재를 검증합니다. [`.github/workflows/preview.yml`](.github/workflows/preview.yml)은 PR 단계에서 예산 검증과 Cloudflare Workers 프리뷰 별칭(`pr-<번호>`) 업로드를 수행합니다(PR 종료 시 정리 단계는 로그 기록 전용).

## 프로젝트 구성

- **프론트엔드 및 라이브러리**: Next.js 16 정적 export(`output: "export"`), React 19, TypeScript, Tailwind CSS v4, shadcn/ui, Zod, date-fns, nuqs, es-toolkit
- **콘텐츠 데이터**: `src/content/claims.json`(사실 58개: B 56, C 2), `phrases.json`(소통 문장 34개), `timetables.json`(AREX 직통 26x2편), `links.json`(공식 링크 7개)
- **호스팅**: Cloudflare Workers 정적 자산(`wrangler.jsonc`), 별도 서버 런타임 없이 `out/`만 배포

```text
src/app/[lang]/     8개 안내 화면 라우트 (gate, card, arex, station, transit, dining, emergency, staff)
src/components/     해결 흐름, 경로 지도, "크게 보기", 브랜드 그래픽, ui/
src/content/        claims, phrases, timetables, links 데이터와 Zod 스키마
src/station-map/    서울역 및 4개 거점역(홍대입구, 명동, 강남, 성수) 그래프와 경로 배치
src/lib/            다음 열차 시각 계산, 번들 예산 유틸
src/i18n/           7개 언어 번역 사전 (en, ja, zh-CN, zh-TW, fr, es, ro)
scripts/            콘텐츠 검사, 출처 감시, 번들 예산 검사, 서비스 워커 및 CSP 생성, 정적 규칙 검사
e2e/                Playwright E2E 테스트 (흐름, 오프라인, CSP, 접근성, 다음 열차, 브랜드)
```

## 테스트

단위 테스트, AST 및 스키마 검사, 번들 예산 검사, Cloudflare 307 모사 로컬 서버 기반 Playwright E2E로 전체 품질을 검증합니다.

- **단위 및 스키마 검증 (Vitest)**: [`schema.test.ts`](src/content/schema.test.ts), [`i18n.test.ts`](src/i18n/i18n.test.ts), [`graph.test.ts`](src/station-map/graph.test.ts), [`postbuild.test.ts`](scripts/postbuild.test.ts), [`sources.test.ts`](scripts/sources.test.ts), [`timetable.test.ts`](scripts/timetable.test.ts), [`useFlowHistory.test.ts`](src/components/useFlowHistory.test.ts), [`next-departures.test.ts`](src/lib/next-departures.test.ts)
- **브라우저 E2E (Playwright + `serve-out.mjs`)**: [`offline.spec.ts`](e2e/offline.spec.ts), [`csp.spec.ts`](e2e/csp.spec.ts), [`a11y.spec.ts`](e2e/a11y.spec.ts), [`flows.spec.ts`](e2e/flows.spec.ts), [`flow-steps.spec.ts`](e2e/flow-steps.spec.ts), [`next-train.spec.ts`](e2e/next-train.spec.ts), [`brand.spec.ts`](e2e/brand.spec.ts)

| 명령 | 설명 |
| --- | --- |
| `npm run verify:fast` | 콘텐츠 스키마 및 수치 동기화 검사, 린트, 타입 검사, 포맷, Vitest(그래프 불변식, TS AST i18n 포함), 정적 규칙 검사 |
| `npm run check:budget` | 정적 산출물(`out/`)의 단일 JS 청크(550KB), 총 프리캐시(14MB), 필수 오프라인 경로 예산 검증 |
| `npm run verify` | `verify:fast` 실행 후 정적 빌드(`out/`, `sw.js`, `_headers`) 및 Playwright E2E 전체 검증 |
| `npm run deploy` | 정적 빌드 산출물(`out/`)을 Cloudflare Workers 정적 자산으로 배포 |

CI([`.github/workflows/ci.yml`](.github/workflows/ci.yml))는 `check`와 `e2e`를 병렬로 실행한 뒤 `main` 브랜치에서 E2E를 통과한 `out/` 아티팩트를 그대로 Cloudflare Workers에 배포합니다.

## 로컬에서 실행하기

Node 22 환경이 필요합니다.

```bash
npm ci
npm run dev        # http://localhost:3000
```

## 현재 상태와 검증 범위

8개 이동 및 생활 안내 화면과 7개 언어 번역, 서비스 워커 오프라인 사전 캐시, Cloudflare Workers 정적 배포까지 프로덕션 환경에서 운영 중입니다.

- **남은 현장 과제**: 공식 출처(B 등급 56개, C 등급 2개)로 기록된 서울역 및 주요 거점역 엘리베이터 동선의 현장 실사(A 등급 전환)와 34개 다국어 문장의 원어민 감수를 순차적으로 진행하고 있습니다.
