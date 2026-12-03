---
title: 도트 게임이 화면을 채우는 다섯 가지 방법 (정수 배율의 검은 띠를 어떻게 하나)
type: concept
tags: [pixel-art, rendering, resolution, aspect-ratio, gamedev, steam-deck, mobile]
status: draft
created: 2026-12-02
updated: 2026-12-03
verified: |
  조사 방법: 2026-12-02 웹 조사(조사 에이전트가 아래 출처를 열어 읽고 등급을 매겼다). 이 노트를 쓴 세션이 출처를 하나씩 다시 열어 보지는 못했다(교차검증 전 — 그래서 status: draft).
  1차 출처(개발자 글·공식 문서)로 확인했다고 보고된 것: Enter the Gungeon 480×270과 "Pixel Perfect"/scaled 두 모드, 띠를 게임 화면으로 채우는 셋째 방식은 "gameplay implications" 때문에 출시 때 못 넣음(개발자 Steam 글 2016-04-18). Shovel Knight는 세로 240을 지키고 가로만 넓힘·1080p에서 픽셀 4.5배(Yacht Club "Breaking the NES"). Celeste 320×180(Noel Berry). Animal Well 320×180·일정 해상도 아래에서 스캔라인 자동 끔(Billy Basso Steam 글). Hypnospace Outlaw 480×270·비정수 배율은 옵션("not very pretty"). Stardew Valley 1.5 줌 200%·UI 배율 분리. Unity Pixel Perfect Camera(URP)의 Crop Frame·Grid Snapping·Filter Mode 이름. Godot 4 stretch mode/aspect/scale mode(integer는 4.2부터). GameMaker 공식 블로그의 "한 축 고정, 다른 축은 비율에서". Steam Deck 호환 문서(1280×800 또는 1280×720 권장, 띠 언급 없음). Android 레터박스 가이드(4:3~21:9, 테마 띠, 늘리기 금지). Apple HIG(16:10·19.5:9·4:3). Cole Cecil 2017 필터 글, Sassone 2021 정리 글.
  2차 출처(리뷰·위키·모드·기사)만 있음: Celeste·Animal Well이 Steam Deck에서 위아래 띠(SDHQ 리뷰), Celeste 엔진의 스케일 코드(제3자 미러), CrossCode 옵션 이름, Sea of Stars "Pixel Perfect", Nuclear Throne Update 100 "Widescreen support·side art", Deltarune 테두리 옵션, Pizza Tower 필터 옵션, 여러 게임의 내부 해상도(유저 주장).
  직접 실행: 방식 (b)의 3D 판은 Knellroot 0046에서 확인(reference/macroquad/pixel-perfect-rendering.md). 2D 방 단위 게임에 (b)를 넣어 본 적은 아직 없다.
  직접 실행(2026-12-02, nail-under-the-roots 시안 갈래 poc/fit-view, 웹 빌드 + 헤드리스 Chromium): 방식 (b)를 2D 방 단위 게임에 넣어 1920×969(시야 384×193 ×5)·1280×800(320×200 ×4)·1200×540(400×180 ×3)·1024×768(341×256 ×3)에서 띠 없이 차는 것을 스크린숏으로 확인. 시야가 홀수(193·341)여도 게임 픽셀은 고르다 — 스크린숏의 월드 영역에서 배율×배율 칸이 한 색인 비율이 고정 320×180일 때와 같았다(×5: 0.997 대 0.997, ×3: 0.995 대 0.994). 크기가 고정된 방(320×180)은 가운데에 놓이고 둘레가 어둠으로 남는 것도 확인.
  직접 실행(2026-12-03, Naïl v1.0.4 갈래, 헤드리스 Chromium dpr 흉내): 배율을 논리 px(macroquad screen_width)로 재면 고밀도 폰에서 정수 배율이 한 단계 낮아져 띠가 남았다 — 기기 px(× dpi)로 재서 고침. 914×411 CSS × 2.625(= 2400×1080 폰)에서 캔버스가 2399×1078로 잡혀 ×6이 ×5로 떨어지는 것을 스크린숏으로 봤고, 배율 고를 때 4 기기 px 여유를 두어 ×6으로 차는 것을 확인. 안전 영역은 숨긴 요소 padding을 덮어 흉내 냈을 때 가장자리 HUD·터치 버튼만 안쪽으로 비키는 것을 확인(실기 값은 못 봄). 넓어진 시야에서 문 없는 옆 방의 바닥·적이 벽 너머로 보여 "뚫려 있는데 못 지나간다"는 사장 제보 — 굴 237개 BFS 시험으로 막힌 칸은 0, 원인은 보이는 것.
  1차 출처(공식 문서, 검색 결과의 요약으로 봄 — 페이지 본문은 이 세션에서 열지 않았다): Android 15에서 대상 SDK 35+ 앱은 edge-to-edge가 강제되고, 떠 있지 않은 창의 컷아웃 모드 DEFAULT·NEVER·SHORT_EDGES가 ALWAYS로 읽혀 창이 컷아웃까지 그린다(developer.android.com "Support display cutouts", "Behavior changes: Android 15").
  2차 출처(블로그)만 있음: Unity Pixel Perfect Camera 체크리스트 — 짝수 해상도, Filter Mode Point, Texture Compression None, Pixel Snapping과 Upscale Render Texture는 하나만(flying16.tistory.com/2438). "홀수 해상도면 외곽선이 울퉁불퉁"의 원인 설명은 그 글의 주장이고 Unity에서 직접 확인하지 않았다.
  확인 못 함: 스무딩 필터(c)를 쓴다고 개발자가 밝힌 유명 출시작. 플레이어가 띠를 얼마나 싫어하는지의 수치. Celeste 출시판의 최종 필터. Dead Cells·Noita·Eastward·Hyper Light Drifter 등의 처리. 모바일 탑다운 도트 로그라이트의 처리.
sources:
  - https://steamcommunity.com/app/311690/discussions/1/371919771751798558
  - https://www.yachtclubgames.com/blog/breaking-the-nes/
  - https://www.noelberry.ca/posts/celeste_lighting
  - https://steamcommunity.com/app/813230/discussions/0/4361250264577867864
  - https://itch.io/post/704722
  - https://www.stardewvalley.net/stardew-valley-1-5-update-full-changelog/
  - https://docs.unity.com/en-us/engine/6000.0/manual/unity2d/2d-urp/2d-pixelperfect/ref
  - https://docs.godotengine.org/en/stable/tutorials/rendering/multiple_resolutions.html
  - https://gamemaker.io/en/blog/the-basics-of-scaling-the-game-view
  - https://partner.steamgames.com/doc/steamdeck/compat
  - https://partner.steamgames.com/doc/steamdeck/recommendations
  - https://developer.android.com/games/develop/multiplatform/letterboxing
  - https://developer.apple.com/design/human-interface-guidelines/designing-for-games
  - https://colececil.dev/blog/2017/scaling-pixel-art-without-destroying-it/
  - https://developer.android.com/guide/topics/display-cutout
  - https://d.android.com/about/versions/15/behavior-changes-15
  - https://jorenjoestar.github.io/post/pixel_art_filtering
  - https://github.com/rsn8887/Sharp-Bilinear-Shaders
  - https://flying16.tistory.com/2438
  - https://steamdeckhq.com/game-reviews/celeste/
  - https://deltarune.wiki/w/Borders
  - https://www.gamingonlinux.com/2025/12/classic-roguelike-top-down-shooter-nuclear-throne-major-update-100-out-now
---

# 도트 게임이 화면을 채우는 다섯 가지 방법

## 요약
내부 해상도를 고정하고 정수 배율로 올리면 16:9가 아닌 화면(16:10 핸드헬드, 20:9 폰, 4:3 태블릿, 브라우저 창)에 검은 띠가 남는다. 업계가 하나로 모인 답은 없다 — **띠를 그대로 두는 게임이 지금도 가장 많고**(Celeste·Animal Well), 채우는 게임은 "더 보여 주기"(Shovel Knight)·"띠를 그림으로"(Deltarune 콘솔판)·"부드럽게 늘리기"(옵션으로) 가운데 게임 구조에 맞는 것을 고른다. 고르는 기준은 **화면 밖을 더 보여 줘도 게임이 안 깨지는가**다.

## 다섯 방법

| | 방법 | 쓰는 곳 | 대가 | 맞는 때 |
|---|---|---|---|---|
| a | 정수 배율 + 검은 띠 | Gungeon 기본, Celeste·Animal Well(Deck), Hypnospace, Godot 픽셀 아트 권장값 | 16:10·4:3·20:9에 띠. 1366×768 같은 화면은 네 변 다 | 방·연출이 한 화면에 정확히 맞춰져 있을 때 |
| b | 뷰 확장(한 축 고정, 다른 축을 화면 비율에서) | Shovel Knight(세로 240 고정·가로 확장), Stardew(줌), Unity "Upscale Render Texture", GameMaker 공식 권고 | 설계 밖이 보인다 — Gungeon 개발자의 "gameplay implications" | 스크롤하는 맵, 또는 방 밖을 가릴 수단(어둠·안개)이 있을 때 |
| c | 비율 유지 + 스무딩(sharp-bilinear, 텍셀 경계만 섞기) | Pizza Tower 옵션·CrossCode Fit(둘 다 2차), Unity "Retro AA" | 경계가 조금 무르다. 띠는 비율이 같을 때만 사라진다 | 배율이 커서(3~4배 이상) 한 픽셀 블렌드가 덜 보일 때 — 정수가 아닌 창 크기를 메우는 용도 |
| d | 띠를 그림으로(테두리·side art) | Undertale/Deltarune 콘솔판(None/Simple/Dynamic), Nuclear Throne U100, Android 가이드 권고 | 그림이 필요하다. "players quickly notice static borders" | 방이 고정이고 터치 기기라 띠에 HUD·터치 버튼을 둘 수 있을 때 |
| e | 설정으로 내놓기 | Gungeon "Pixel Perfect", Sea of Stars "Pixel Perfect", CrossCode "Display Type"·"Pixel Size", Deltarune 테두리 | 시험할 조합이 는다 | a + (b 또는 c)를 같이 둘 때 — 정수와 맞춤 둘이 흔한 구성 |

- (b)와 (c)는 푸는 문제가 다르다. (b)는 **비율이 다른 화면**을, (c)는 **정수로 안 떨어지는 크기**를 메운다. 둘 다 있는 화면(브라우저 창 1920×969)은 하나만으로는 띠가 남는다.
- 탑다운 방 단위 게임의 1차 증거는 Enter the Gungeon 하나: 띠를 게임 화면으로 채우는 것을 원했지만 게임플레이 문제로 출시 때 못 넣었다.
- Android 가이드가 탑다운에 드는 대응: 안 보여야 할 지형은 어둡게(fog of war), 적·아이템은 숨김, play area 밖 지형은 그리지 않음. HUD·터치 컨트롤은 play area 밖 화면 가장자리에, 컷아웃은 피한다.

## 엔진이 내놓는 이름
- **Unity Pixel Perfect Camera(URP)**: Crop Frame(None/Pillarbox/Letterbox/Windowbox/Stretch Fill), Grid Snapping(None/Pixel Snapping/Upscale Render Texture), Filter Mode(Point — "can result in shimmering" / Retro AA).
- **Godot 4**: Stretch Mode(disabled/canvas_items/viewport) × Aspect(ignore/keep/keep_width/keep_height/expand) × Scale Mode(fractional/integer, 4.2부터). 픽셀 아트 권고는 640×360 + viewport + keep(여러 비율이면 expand) + integer.
- **GameMaker**: 한 축을 고정하고 다른 축을 화면 비율에서 구한다. 기준을 설계 크기보다 조금 작게 잡으면 "더 보이는 양"이 줄어든다.

## (b)를 2D 방 단위 게임에 넣어 보니 (Naïl 시안)
- **픽셀 퍼펙트와 화면 채우기는 다른 축이다.** 픽셀 퍼펙트 = 배율이 정수인가, 띠 = 시야를 고정했는가. 배율은 정수로 두고 시야 = floor(화면 ÷ 배율)로 잡으면 둘 다 얻는다.
- 월드 쪽은 싸다: 카메라 가두기에 "방이 시야보다 작으면 가운데에"가 있으면 시야 크기만 바꾸면 된다. 손이 가는 곳은 **가장자리에 붙는 것**(HUD·대사 상자·안내)이다 — UI 좌표를 가운데 기준 칸에 두고, 조각마다 "어느 가장자리에 붙는가"만 정하면(`pin(왼·가·오, 위·가·아래)`) 배치 숫자는 그대로 쓴다.
- 화면 전체를 덮는 것(어둡게 덮기·페이드)이 "기준 칸"이 아니라 "화면"을 덮는지 확인한다. 화면 크기로 그리던 것은 그대로 되고, 기준 칸 크기(320×180)로 그리던 것만 샌다.
- **고정 크기 방은 채워지지 않는다**(더 보여 줄 것이 없다): 가운데에 놓고 둘레를 어둡게 — 띠가 "어둠 + HUD 자리"로 바뀔 뿐이다. 넓은 장소(마을·필드·문이 열린 방)에서만 실제로 더 보인다. 고정 그림(일러스트 16:9)도 같다.
- 홀수 시야(193·341)는 렌더 타깃 왼쪽 위를 정수 카메라에 맞추는 구조에서는 문제가 없었다(위 측정). Unity처럼 카메라 중심 기준으로 그리는 엔진에서는 짝수 해상도 권고가 있다(2차 출처).
- **작업 크기와 보장 영역**(Naïl 0325): 지원할 비율마다의 시야(16:9 320×180 · 16:10 320×200 · 4:3 341×256 · 20:9 400×180 · 21:9 426×180)를 가운데를 맞춰 겹친다. 모두를 감싸는 네모(432×256)가 **작업 크기** — 크기가 정해진 장면·지도는 이만큼 그린다. 모두가 겹치는 네모(320×180)가 **보장 영역** — 걷는 자리·적·꼭 보여야 하는 것은 이 안에. 시야 상한 = 작업 크기라 그보다 긴 화면(32:9)만 띠.
- **배율은 기기 px로 잰다.** 엔진의 화면 크기가 논리 px(dpi로 나눈 값)면 고밀도 폰(dpr 2.6~3)에서 정수 배율이 한 단계 낮게 나와 띠가 남는다. 배율 = floor(기기 px ÷ 기준), 그리는 자리는 기기 px에서 내림한 뒤 dpi로 나눈다.
- **안전 영역은 HUD만 비킨다.** 바탕은 노치 밑까지 그리고, 가장자리에 붙는 HUD·터치 버튼만 안전 영역 안으로 — 시야가 화면보다 좁아 띠가 남는 쪽은 띠가 이미 가렸으니 덜 비킨다. 화면 끝을 덮는 것(영화 띠·페이드)은 비키지 않는다.
- **넓어진 시야는 옆 방을 보여 준다.** 방 단위 굴에서 문 없는 옆 방의 바닥·적이 벽 너머로 보이면 "뚫려 있는데 못 지나간다"로 읽힌다(Naïl 사장 제보). 안 가 본 방을 덮거나 방 사이 벽을 두껍게 하는 것을 같이 정한다.
- 엔진 용어로 옮기면: 저해상도 렌더 타깃에 그려 올리기 = Unity "Upscale Render Texture", 그릴 때 좌표 반올림 = "Pixel Snapping". Unity에서는 하나만 고르지만 직접 짠 렌더러에서는 둘을 같이 쓴다(타깃 + 반올림 + 카메라 소수점만 화면에서 밀기).

## 플랫폼이 요구하는 것
- **Steam Deck**: 1280×800(우선)이나 1280×720 지원은 권장. 띠가 있어도 호환 통과.
- **Android**: 4:3~21:9를 직접 처리, 늘려서 채우기는 금지, 띠는 테마 그림으로.
- **Apple HIG**: 메뉴가 16:10·19.5:9·4:3에서 읽혀야 하고 safe area를 지킨다.

## 왜?
- 띠가 생기는 원인은 둘이다: **정수 내림**(화면 ÷ 내부 해상도가 정수가 아님)과 **비율 고정**. 원인마다 약이 다르므로, 먼저 자기 대상 화면에서 어느 쪽 띠가 큰지 잰다(폰·태블릿은 비율, 브라우저 창은 둘 다).
- 방 단위 게임이 (b)를 꺼리는 이유는 정보다: 옆 방의 적·보상이 보이면 탐험의 긴장과 잠긴 방의 규칙이 흐려진다. 반대로 이미 "문 너머를 넘겨다보는 카메라"나 어둠이 있는 게임은 가릴 수단을 갖고 있다.
- UI는 월드와 따로 맞춘다(Stardew의 UI 배율 분리) — 월드 시야가 바뀌어도 글 크기는 그대로여야 한다.

## 함정
- 테두리가 사라지면 그동안 띠에 가려 있던 UI 넘침이 드러난다(pixel-perfect-rendering 노트의 Knellroot 기록).
- 내부 px로 센 값(화면 크기를 상수로 쓴 카메라 경계·HUD 자리·컷씬 좌표)이 전부 변수로 바뀐다 — 상수 사용처 수가 곧 비용.
- Godot Fullscreen 모드는 높이가 1px 줄어 정수 배율이 한 단계 내려갈 수 있다(Exclusive Fullscreen 권장) — "거의 맞는" 화면에서 띠가 갑자기 커지는 원인.
- **브라우저 캔버스는 몇 px 모자랄 수 있다**: 캔버스 크기 = 정수로 반올림한 CSS px × devicePixelRatio라 2400×1080 폰(dpr 2.625, CSS 914.3×411.4)이 2399×1078이 된다 — 1080 = 180×6에 2px 모자라 ×6이 ×5로 떨어지고 띠가 생긴다. 배율을 고를 때 게임 1px보다 작은 여유(기기 px 몇 개)를 두고 그만큼은 잘리게 한다. 흉내 시험은 915×412(→ 1081)로만 하면 못 본다.
- **Android 15 + 대상 SDK 35 이상은 창이 카메라 컷아웃까지 그린다**(DEFAULT·SHORT_EDGES도 ALWAYS로 읽힌다). 시스템 막대만 비키는 레이아웃(miniquad 기본 `ResizingLayout`)은 노치를 안 비킨다 — 컷아웃 인셋(`WindowInsets.Type.displayCutout()`)을 게임에 넘겨야 한다.
- 스무딩 필터 + premultiplied alpha에서 알파 블렌딩을 안 하면 가장자리가 반짝인다(Sassone).

## 관련 노트
- [reference/macroquad/pixel-perfect-rendering.md](../reference/macroquad/pixel-perfect-rendering.md) — 정수 배율 구현, 화면에 맞춘 내부 해상도(3D에서 확인한 식)
- [concepts/touch-action-layout.md](touch-action-layout.md) — 터치 버튼 자리
- [concepts/screen-contrast-budget.md](screen-contrast-budget.md)
