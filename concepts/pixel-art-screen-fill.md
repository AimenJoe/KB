---
title: 도트 게임이 화면을 채우는 다섯 가지 방법 (정수 배율의 검은 띠를 어떻게 하나)
type: concept
tags: [pixel-art, rendering, resolution, aspect-ratio, gamedev, steam-deck, mobile]
status: draft
created: 2026-12-02
updated: 2026-12-02
verified: |
  조사 방법: 2026-12-02 웹 조사(조사 에이전트가 아래 출처를 열어 읽고 등급을 매겼다). 이 노트를 쓴 세션이 출처를 하나씩 다시 열어 보지는 못했다(교차검증 전 — 그래서 status: draft).
  1차 출처(개발자 글·공식 문서)로 확인했다고 보고된 것: Enter the Gungeon 480×270과 "Pixel Perfect"/scaled 두 모드, 띠를 게임 화면으로 채우는 셋째 방식은 "gameplay implications" 때문에 출시 때 못 넣음(개발자 Steam 글 2016-04-18). Shovel Knight는 세로 240을 지키고 가로만 넓힘·1080p에서 픽셀 4.5배(Yacht Club "Breaking the NES"). Celeste 320×180(Noel Berry). Animal Well 320×180·일정 해상도 아래에서 스캔라인 자동 끔(Billy Basso Steam 글). Hypnospace Outlaw 480×270·비정수 배율은 옵션("not very pretty"). Stardew Valley 1.5 줌 200%·UI 배율 분리. Unity Pixel Perfect Camera(URP)의 Crop Frame·Grid Snapping·Filter Mode 이름. Godot 4 stretch mode/aspect/scale mode(integer는 4.2부터). GameMaker 공식 블로그의 "한 축 고정, 다른 축은 비율에서". Steam Deck 호환 문서(1280×800 또는 1280×720 권장, 띠 언급 없음). Android 레터박스 가이드(4:3~21:9, 테마 띠, 늘리기 금지). Apple HIG(16:10·19.5:9·4:3). Cole Cecil 2017 필터 글, Sassone 2021 정리 글.
  2차 출처(리뷰·위키·모드·기사)만 있음: Celeste·Animal Well이 Steam Deck에서 위아래 띠(SDHQ 리뷰), Celeste 엔진의 스케일 코드(제3자 미러), CrossCode 옵션 이름, Sea of Stars "Pixel Perfect", Nuclear Throne Update 100 "Widescreen support·side art", Deltarune 테두리 옵션, Pizza Tower 필터 옵션, 여러 게임의 내부 해상도(유저 주장).
  직접 실행: 방식 (b)의 3D 판은 Knellroot 0046에서 확인(reference/macroquad/pixel-perfect-rendering.md). 2D 방 단위 게임에 (b)를 넣어 본 적은 아직 없다.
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
  - https://jorenjoestar.github.io/post/pixel_art_filtering
  - https://github.com/rsn8887/Sharp-Bilinear-Shaders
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
- 스무딩 필터 + premultiplied alpha에서 알파 블렌딩을 안 하면 가장자리가 반짝인다(Sassone).

## 관련 노트
- [reference/macroquad/pixel-perfect-rendering.md](../reference/macroquad/pixel-perfect-rendering.md) — 정수 배율 구현, 화면에 맞춘 내부 해상도(3D에서 확인한 식)
- [concepts/touch-action-layout.md](touch-action-layout.md) — 터치 버튼 자리
- [concepts/screen-contrast-budget.md](screen-contrast-budget.md)
