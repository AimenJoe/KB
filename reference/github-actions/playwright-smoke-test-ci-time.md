---
title: GitHub Actions에서 Playwright 연기 시험이 느려질 때 — `--with-deps`의 apt 글꼴과 같은 커밋 두 번 돌리기
type: reference
tags: [github-actions, ci-cd, playwright, testing, web]
status: draft
created: 2026-11-04
updated: 2027-01-02
verified: |
  2027-01-02 검토. [Fall City #182](https://github.com/AimenJoe/fall-city/pull/182)에서 동일한 개발 WASM과 Chromium 844×390으로 비교한 로컬 실측. 전체 진행 190.473초, 개발판 대표 경로 11.870초. 차이 178.603초는 이 실행 한 쌍에 한정하며 Actions 전체 시간은 측정하지 않았다.
  1차(2026-12-22, Naïl PR #59 actual run 50976726917): Playwright 설치 8분 42초 중 APT 22.2MB 다운로드 7분 55초(46.7 kB/s), npm 약 2초, Chromium·FFmpeg·헤드리스 셸 약 8초. 대부분 새 패키지는 범용 글꼴/유틸리티.
  1차(같은 날 PR #60 actual run 50979451306): Chromium만 설치 약 8.7초, 같은 실행 옵션 WebGL 사전 검사 약 1.1초, APT fallback 미실행, 기존 산출물 재사용 부팅 스모크 성공. 비교는 서로 다른 실행이므로 8분 절약이 매번 보장된 것은 아님.
  1차 로컬 분기 시험: 정상·실행 실패 후 의존성 설치·복구 실패·APT 실패·WebGL 오류·시간 초과·CDN 및 npm 오류, 총 8개 분기와 실제 브라우저 WebGL/부팅 스모크 통과.
  1차(2026-12-22, Knellroot PR #114): 전체 스크린숏 대신 실제 새 판·이동·일시정지·락온 상태 판정과 진단 화면을 필수 검사로, 전 갤러리는 수동 유지. 로컬 Chromium 약 16초; 해당 PR CI 통과(운영 배포 아님).
    1차(같은 날 Naïl PR #56): 같은 실행 아티팩트의 전체 SHA·flavor와 WASM 존재 검사 후 재사용. 첫 머지 push에서 검증 성공, dev 재컴파일 skipped, release 빌드·dev 배포 성공, dev 시나리오 중 취소되어 release boot 미실행. 후속 같은 갈래 push 및 cancel-in-progress 때문에 대체된 것으로 추정하되 두 브라우저 완료로 세지 않음.
    1차(같은 날 대체 release push): 최신 SHA 검증·dev 재사용 및 중복 빌드 생략, release 1회 빌드, dev 시나리오와 release boot 모두 성공, dev alias 배포도 성공. 첫 취소와 최종 성공을 구분했다.
  1차 문서: GitHub Actions workflow artifacts와 workflow concurrency.
  1차 출처로 확인:
  - 직접 실행(knellroot deploy-web, 2026-11-04, ubuntu-latest = 24.04, playwright@1.47.2):
    `npx playwright install --with-deps chromium`이 apt로 받은 새 패키지는 글꼴뿐이었다(fonts-ipafont-gothic·fonts-wqy-zenhei·
    fonts-freefont-ttf·fonts-unifont·fonts-tlwg-loma-otf·xfonts-cyrillic·xfonts-scalable·xfonts-encodings·xfonts-utils, 21.1MB).
    브라우저가 쓰는 라이브러리(libnss3·libgbm1·libxkbcommon0·libasound2t64·xvfb …)는 모두 "already the newest version".
    그날 apt 미러가 128kB/s라 글꼴 받기만 2분 44초. 브라우저 본체(165MB)는 Playwright CDN에서 약 4초.
    같은 워크플로의 전날 실행(v0.1.1)은 연기 시험 단계 전체가 1분 37초 — 미러 속도에 따라 크게 흔들린다.
  - 직접 실행: 그 배포는 push부터 운영 반영까지 7분. 그중 연기 시험 단계가 5분 8초(설치 약 2분 50초 + 시험 2분), 빌드·검사 전체는 약 1분.
  - 공식 문서(playwright.dev/docs/ci, 2026-11-04 읽음): CI 예시는 `npx playwright install --with-deps`. "Caching browser binaries is not
    recommended" — 캐시 복원이 받기와 비슷하게 걸리고, Linux OS 의존성은 캐시할 수 없다고 적혀 있다. 공식 컨테이너 이미지
    `mcr.microsoft.com/playwright`를 쓰는 방법도 있다.
  - 공식 문서(playwright.dev/docs/docker, 2026-11-04 읽음): 이미지 태그는 `mcr.microsoft.com/playwright:v<버전>-noble`, "browsers and browser system dependencies"가 들어 있고 playwright 패키지는 따로 설치한다.
  - 직접 실행(nail-under-the-roots smoke-web, 2026-11-04, ubuntu-24.04 이미지 20261025.353.1, playwright@1.63.0):
    최근 실행 12개의 "Install Playwright" 단계는 18~41초(잡 전체 4~5분). 한 실행을 로그로 나누면 npm 2초, apt(목록 9.9MB + 같은 글꼴 9개 21.1MB를
    32MB/s로) 약 10초, 브라우저 본체 약 7초 — 미러가 빠른 날은 `--with-deps`가 10초 남짓이다. 잡 시간의 대부분은 시험 자체(약 3분).
  - 직접 실행(같은 레포, 작업 갈래에서 손으로 한 번, run 41851593291): `--with-deps`를 빼고 `npx playwright install chromium`만 해도
    Chromium이 떠서 연기 시험 39개 확인이 모두 통과, 설치 단계 8초. 즉 이 러너 이미지에는 브라우저가 쓰는 OS 라이브러리가 이미 다 있다.
  확인 못 함:
  - 러너 이미지가 바뀐 뒤에도 그대로인지(이미지 버전마다 다를 수 있다 — 깨지면 브라우저가 안 떠서 시험이 크게 실패하므로 조용히 틀리지는 않는다).
  직접 측정(knellroot 0135, 2026-11-10): 헤드리스 시험이 `page.on('console')`에서 `type() === 'error'`만 모았다. 같은 시험 한 판에
    엔진 경고 `geometry() exceeded max drawcall size, clamping`(macroquad `warn!` → 콘솔 warning)이 2,350번 있었는데 "통과"였다 —
    외곽선·그림자가 매 프레임 잘리던 버그. 리눅스 데스크톱 빌드의 stderr에서 처음 보고 찾았다. 고친 뒤 0번.
sources:
  - https://playwright.dev/docs/ci
  - https://playwright.dev/docs/docker
  - https://github.com/AimenJoe/knellroot/pull/114
  - https://github.com/AimenJoe/nail-under-the-roots/pull/56
  - https://github.com/AimenJoe/nail-under-the-roots/actions/runs/50972488211
  - https://docs.github.com/en/actions/concepts/workflows-and-actions/workflow-artifacts
  - https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency
  - https://github.com/AimenJoe/nail-under-the-roots/actions/runs/50974001441
  - https://github.com/AimenJoe/nail-under-the-roots/pull/60
  - https://github.com/AimenJoe/nail-under-the-roots/actions/runs/50976726917
  - https://github.com/AimenJoe/nail-under-the-roots/actions/runs/50979451306
  - https://playwright.dev/docs/browsers#install-system-dependencies
---

# GitHub Actions에서 Playwright 연기 시험이 느려질 때

## 요약
배포 앞에 헤드리스 연기 시험을 두면, 배포 시간은 그 시험의 **가장 느린 외부 다운로드**에 묶인다. ubuntu-latest에서 `playwright install --with-deps chromium`이 실제로 새로 받는 것은 대부분 **글꼴 apt 패키지**다(다국어 웹 페이지용). 캔버스에 자기 글꼴로 그리는 게임에는 필요 없는데, apt 미러가 느린 날에는 이것 하나로 몇 분이 늘어난다. 또 같은 산출물을 다시 컴파일하거나 검사하는 일은 줄일 수 있지만, 빌드 유형과 실제 시험 범위가 같은지 먼저 확인한다.

## 본문
### 어디서 시간이 가는가(재 보기)
- 잡 단계별 시간은 API `GET /repos/{owner}/{repo}/actions/runs/{run_id}/jobs`의 `steps[].started_at/completed_at`. 단계 안은 로그 타임스탬프로 나눈다.
- 한 번만 보지 말고 같은 워크플로의 이전 실행 몇 개와 비교한다. 네트워크 다운로드 단계는 날마다 몇 배씩 흔들린다.

### 줄이는 방법(효과가 큰 순)
1. **`--with-deps`를 빼거나 줄인다**: 러너에 라이브러리가 이미 있으면 `npx playwright install chromium`만. 웹 글꼴이 필요 없는 캔버스 게임이면 잃는 것이 없다.
   OS 의존성까지 확실히 해야 하면 공식 이미지 `mcr.microsoft.com/playwright:v<버전>-noble`을 잡의 `container:`로 쓴다(브라우저·OS 의존성이 들어 있고 playwright 패키지만 따로 — 다만 Rust 툴체인 등 다른 단계도 그 안에서 돈다).
2. **같은 검증 대상을 두 번 시험하지 않는다**: 반복을 건너뛰려면 전체 SHA뿐 아니라 같은 빌드 유형·구성·필수 시험을 이미 검증했는지까지 확인한다. 개발판과 운영판은 같은 SHA라도 다른 대상이다. 같은 실행의 정확한 빌드 아티팩트부터 재사용하면 시험을 생략하지 않고도 컴파일 횟수를 줄인다.
3. **시험을 배포와 떼어 놓는다**: 시험을 다른 워크플로(또는 `needs` 없는 잡)로 두면 배포는 기다리지 않는다. 대신 시험이 실패해도 이미 배포된 뒤라는 것을 받아들여야 한다 — 개발 갈래에서 먼저 걸러진다면 괜찮은 거래.
4. 브라우저 캐시는 하지 않는다: 공식 문서가 권하지 않고, 실제로도 본체 받기는 몇 초였다.

### 빌드 결과 재사용 — 같은 실행·같은 SHA·같은 flavor
- 같은 CI 실행에서 deploy용으로 이미 지은 WASM+에셋을 smoke 잡에도 넘긴다(upload-artifact / download-artifact). 다른 실행의 의존성 cache와 목적이 다르다. 아티팩트명 및 조립 시 전체 GITHUB_SHA와 dev/release 유형을 표시 파일로 남긴다. 받아서 둘의 정확한 일치와 WASM 존재를 검사, 해당 flavor 디렉터리로 보낸다. 불일치·누락은 실패시킨다. 이는 산출물 혼동 방지이지 보안 증명/attestation은 아니다.
- 개발판 시나리오/운영판 부팅이 둘 다 필요하면 이미 지은 유형 한 개를 다시 짓지 않고 없는 유형만 조립한다. PR 화면만으로 운영판을 검증했다고 하지 않는다. needs로 기다리므로 총 컴파일량이 줄어도 검사의 완료 시각은 늦어질 수 있다. 배포 게이트 요구는 독립적으로 정한다.
- 필수 smoke와 많은 장면을 찍는 갤러리는 구분한다. 필수에는 새 판·이동·메뉴·전투 관문 상태 확인과 실패 진단 화면, 터치·저장·PWA·운영판 부팅의 핵심 조건을 유지한다. 전체 갤러리는 수동/별도 검증으로 옮긴다.
- 같은 ref의 concurrency group에 cancel-in-progress: true이면 후속 push가 이전 실행을 취소할 수 있다. cancelled·skipped를 성공/실패와 구별한다. build와 deploy가 먼저 성공해도 두 smoke가 끝났다는 뜻이 아니다. 해당 정확한 SHA의 단계·로그·배포 확인 후 최신 ref의 대체 실행을 추적한다.

### 느린 APT 미러에 매번 의존하지 않기 — 실제 실행으로 확인하고 필요할 때만 설치
- 이미 Chromium 런타임 라이브러리가 있는 Linux 러너에 `playwright install --with-deps chromium`을 매 실행 사용하면 불필요한 APT 색인·범용 글꼴 다운로드가 생긴다. 먼저 고정 Playwright와 `playwright install chromium`을 정상 설치한다. npm/CDN 실패는 이 단계에서 실패시키고 APT로 해결하려 하지 않는다.
- 기존 스모크와 **동일한 브라우저 시작 함수·옵션**을 호출해 실제 headless Chromium + WebGL 한 픽셀 그리기를 확인한다. 브라우저 **시작 실패**만 별도 종료 코드로 반환하고, 그때만 공식 `playwright install-deps chromium`을 한 번 실행한 뒤 같은 제한 시간의 사전 검사를 재시도한다. 그리기 실패·재실행 실패·시간 초과·설치 실패는 CI 실패로 남긴다. 성공 경로에서만 기존의 산출물·상태·화면 스모크를 **그대로** 수행한다.
- 실제 게임 스크린샷의 글꼴이 배포물에 포함되는지 확인한다. OS 폰트 의존 화면이라면 필요한 글꼴을 명시하고 기존 화면 검사 범위를 유지한다. WebGL 사전 검사 한 번으로 전체 테스트를 대신하지 않는다.
- 실제 한 느린 실행은 설치 522초 중 APT 다운로드 475초였다. 다른 실행의 조건부 경로에서는 패키지 설치 약 8.7초 + WebGL 검증 약 1.1초, fallback 미실행으로 부팅 스모크까지 성공했다. 이는 두 실제 실행의 사례이며 모든 러너·네트워크에서 고정 시간 단축을 보장하지 않는다.

## 왜?
- `--with-deps`는 "이 브라우저가 어떤 Linux에서든 웹 페이지를 제대로 그리게"가 목적이라 CJK·태국어 같은 글꼴까지 넣는다. 일반 웹 앱 E2E에는 맞지만, 글자를 직접 그리는 WebGL 게임의 연기 시험에는 목적이 다르다.
- apt는 러너 지역의 공유 미러에서 받는다. Playwright CDN(브라우저 본체)은 빠른데 apt 미러는 느린 날이 있어, 작은 21MB가 165MB보다 오래 걸릴 수 있다.
- 배포 앞의 시험은 "운영에 나가기 전 마지막 확인"인데, 같은 SHA·같은 빌드 유형/구성의 산출물을 이미 같은 시험이 봤다면 새 정보가 없다.

## 함정
- 운영판이 개발 기능을 뺀 빌드라 시험이 개발 빌드를 따로 짓는다면(개발 메뉴로 장면에 들어가는 시험), 그 시험은 **운영 빌드를 보지 않는다** — 그러면 실제로 나가는 빌드는 아무도 띄워 보지 않은 셈이다. 운영 빌드를 따로 조립해 타이틀까지만이라도 띄운다(nail 0277). 건너뛰기를 따질 것은 개발 시나리오 시험뿐이다. → [개발판·운영판 나누기](../../guides/dev-and-release-flavors.md)
- **콘솔 error만 모으면 엔진 경고를 놓친다.** 엔진이 "잘라 냄·대체함·실패해서 건너뜀"을 경고 한 줄로만 알리는 경우가 있다(macroquad: 그리기 호출 용량을 넘긴 기하를 `warn!` 한 줄 찍고 자른다 — 화면에서는 조용하다). warning도 모아 **알려진 잡음 목록 밖이면 실패**하게 하거나, 최소한 종류별 개수를 찍어 늘어나면 보이게 한다. 한 번은 네이티브 빌드를 터미널에서 켜서 stderr를 읽어 보는 것도 싸다.
- 시험 단계를 건너뛸 때 SHA 비교는 "같은 커밋"이어야 한다. 운영 갈래를 PR로 합치면(merge·squash·rebase 모두) 새 커밋이 생겨 SHA가 늘 달라 건너뛰기가 한 번도 걸리지 않는다. 그 흐름에서 같은 내용인지 보려면 커밋이 아니라 **트리 해시**(`git rev-parse HEAD^{tree}`)를 비교해야 한다 — 트리 해시는 파일 내용만 동일하다는 뜻이다. SHA·갈래·환경 의존 빌드/시험, 정확한 산출물 및 시험 구성도 같음을 확인하지 않으면 생략하지 않는다. 복잡할 때는 그냥 두 번 돌리는 편이 싸다.
- 설치 단계가 길다고 느껴지면 먼저 단계를 나눠 잰다. 미러가 빠른 날은 `--with-deps`가 10초 남짓이라, 연기 시험이 느린 진짜 이유는 시험 안의 고정 대기(`waitForTimeout`)인 경우가 많다.

### 같은 실행 파일로 중복 경로 비용 분리하기

개발판과 배포판이 같은 전체 여정을 두 번 돌릴 때는 각 판에서만 확인할 수 있는 조건을 먼저 적는다. 한쪽에 전체 여정을 남기고 다른 쪽에서는 실제 시작, 조작, 화면 상태와 해당 판의 설정을 검사한다. 두 경로의 실행 시간을 비교할 때는 브라우저, 뷰포트, WASM 바이트를 고정한다. 단축한 쪽의 전체 여정은 수동으로 다시 실행할 수 있게 남긴다. 터치나 저장 구현이 두 판에서 달라지면 그 경로는 양쪽 모두 검사한다.

## 관련 노트
- [WASM 빌드와 JS 번들 — 헤드리스로 웹 빌드 확인](../macroquad/wasm-build.md#헤드리스로-웹-빌드-확인-playwright)
- [Rust → wasm32 빌드 워크플로](rust-wasm-build.md)
- [개발판·운영판 나누기](../../guides/dev-and-release-flavors.md)
