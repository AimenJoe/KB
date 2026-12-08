---
title: macroquad 글자 그리기 비용과 브라우저 프레임레이트 — 아틀라스 통째 올리기, 레티나, WebGL 안티에일리어싱 기본값, Safari 저전력 30fps
type: reference
tags: [macroquad, wasm, performance, safari, fonts, gamedev]
status: draft
created: 2026-10-25
updated: 2026-12-08
verified: |
  직접 측정(2026-12-08, Knellroot 0337, 헤드리스 Chromium — rAF를 감싸 같은 프레임의 rAF 시각 · `Date.now()` · `performance.now()`를 적음):
  rAF 시각의 차는 16.67ms의 정수배(83.3 · 100.0 · 116.7 …), 콜백이 불린 때는 rAF 시각보다 1.5~16ms 늦음(가운데 8.8 · 표준편차 4.9ms — 무거운 판).
  가벼운 60fps 장면의 프레임 시간 흔들림(지난 프레임과의 차의 크기)은 엔진 시계 0.72ms, rAF 시각 0.08ms.
  1차 출처로 확인(2026-10-25, macroquad 0.4.16 quad_gl.rs `varying lowp vec2 uv`, text.rs `ceil(font_size × dpi)`, 헤드리스 texImage2D 세기): dpi 2.625에서 화면 크기로 구우면 4096², ceil 규칙으로 24px로 구우면 1024². Android Chrome 검은 글자가 lowp 때문이라는 것은 추정(실기기 확인 전).
  직접 측정(2026-11-04, Knellroot 0049, 헤드리스 Chromium + texImage2D 감싸기): 고운바탕(벡터) 화면 크기 굽기 + 두 언어 × 1·2·3배 미리 굽기 = 915×412@2.625 4096², 1280×720 4096², 1920×969 8192². 56px 상한 + 본문만 미리 굽기 뒤 각각 1024²(게임 중 2048²)·2048²·1024², 지워진 텍스처 경고 0. 실기기 검은 글자가 사라졌는지는 아직 확인 못 함.
  1차 출처로 확인(2026-10-25, macroquad 0.4 소스 text/atlas.rs + 헤드리스 콘솔): 그리는 도중 넘치면 텍스처를 지웠다 새로 만들어 같은 프레임 글이 지워진 ID를 본다, ASCII·두 배 크기를 함께 미리 구우면 경고가 사라진다.
  1차 출처로 확인: macroquad 0.4.16 소스 — text.rs(draw_text_ex·measure_text가 `font_size × dpi_scale`로 글자를 굽고
  처음 보는 (글자, 크기)를 cache_glyph), text/atlas.rs(cache_sprite가 dirty를 켜고, texture()가 그릴 때
  `texture_update(전체 이미지)`; 자리가 모자라면 가로세로 2배로 키우고 전부 다시 담음), miniquad 0.4.11 js/gl.js(`now()` = `Date.now()/1000`).
  직접 측정(2026-10-25, nail-under-the-roots, 헤드리스 Chromium + WebGL 후킹): 한국어 대화가 한 글자씩 찍히는 동안
  texImage2D/texSubImage2D가 새 글자마다 4MB(1024² RGBA)씩, 대화 몇 장에 40번·160MB. 언어 글자를 미리 구우니 0번.
  번들의 getContext 호출에 옵션이 없어 antialias·alpha가 켜진다(getContextAttributes로 확인), 옵션을 끼우면 꺼진다.
  원래 크기(12 물리 px)로 굽고 정수배로 키운 화면이 화면 크기로 구운 것과 픽셀 단위로 같음(dpi 1·2).
  확인 못 함: 실제 Safari에서의 프레임 시간(컨테이너에 Safari·GPU 없음. 헤드리스 Chromium은 소프트웨어 GL이라 절대 시간은 의미 없다).
  2차 출처만 있음: Safari가 저전력 모드에서 requestAnimationFrame을 30fps로 낮추고 의도된 동작이라는 것, ProMotion에서
  "Prefer Page Rendering Updates Near 60fps" 설정이 켜져 있으면 60에 묶인다는 것(WebKit Bugzilla 댓글·블로그). Safari의 WebGL
  텍스처 올리기가 Chrome보다 느린 사례(WebKit 버그 294602, 캔버스→WebGL 경로).
  직접 측정(2026-11-19, Knellroot 0254): Android 핸드헬드 Chrome 실기 사진 — 본문 글꼴(아틀라스 2048², 헤드리스로 잼)만 글자 칸마다 검은 네모, 같은 프레임의 굵은 제목 글꼴(1024² 안)은 멀쩡. 같은 기기의 APK(네이티브 GL)·iOS 웹·앱은 멀쩡 — Android Chrome의 WebGL 경로에서만(사장 확인). 글자를 장마다 320자로 나눠 모든 아틀라스를 1024² 안에 두는 고침의 실기 확인은 아직. 2048²가 왜 안 되는지(메모리·정밀도·드라이버)는 확인 못 함.
sources:
  - https://github.com/not-fl3/macroquad/blob/master/src/text.rs
  - https://github.com/not-fl3/macroquad/blob/master/src/text/atlas.rs
  - https://bugs.webkit.org/show_bug.cgi?id=236780
  - https://motion.dev/blog/when-browsers-throttle-requestanimationframe
  - https://bugs.webkit.org/show_bug.cgi?id=294602
---

# macroquad 글자 그리기 비용과 브라우저 프레임레이트

## 요약
macroquad는 글자를 **`font_size × dpi` 크기로 구워** 아틀라스에 넣고, 새 글자가 하나라도 들어가면 **아틀라스 텍스처 전체를 GPU에 다시 올린다**. 화면 배율이 큰 UI 글자(특히 레티나·한글·타자 효과 대화창)는 프레임마다 수 MB를 올려 버벅일 수 있다. 픽셀 폰트면 **원래 크기로 굽고 `font_scale`로 정수배**, 그리고 **그 언어 글자를 시작할 때 한 번에 굽기**로 없앤다. Safari 버벅임은 이것 말고도 **저전력 모드 30fps**일 수 있다.

## 본문
- **굽는 크기**: `draw_text_ex`·`measure_text`는 `ceil(font_size × dpi_scale)` px로 굽는다. 그리는 크기는 `구운 크기 / dpi × font_scale`. 그래서 "화면 크기로 보이게" `font_size = 12 × 배율`로 주면 레티나(dpi 2)·배율 4에서 글자 하나가 96px이다.
- **아틀라스**: 처음 1024², 새 글자 → dirty → 다음 그리기에서 `texture_update(이미지 전체)`. 모자라면 2048², 4096²으로 키우고 전부 다시 담는다(올리는 양도 4MB → 16MB → 64MB).
- **원래 크기로 굽기**(픽셀 폰트만): 구운 크기 = 12 × m 물리 px, 키우는 배 = 12 × 배율 × dpi ÷ (12 × m)가 정수인 가장 작은 m. dpi 1·2·3·1.5는 m = 1(12px 그대로)로 된다. 결과는 화면 크기로 구운 것과 같다(폰트 픽셀이 정사각형 윤곽이라).
- **미리 굽기**: 언어 표의 모든 글자를 이어 붙인 문자열을 한 번 `measure_text` → 굽기만 하고 올리기는 다음 그리기에서 한 번. 언어·배율·dpi가 바뀌면 다시. 12px 글자면 수백 자도 1024²에 넉넉하다.
- **브라우저 프레임레이트**: Safari는 저전력 모드(맥북 배터리 기본값, iPhone 저전력)에서 rAF를 30fps로 낮춘다(의도된 동작). ProMotion 120Hz도 설정에 따라 60에 묶인다. 고정 타임스텝 + 보간이면 속도는 그대로지만 눈에는 끊겨 보인다 — 게임 쪽에서 고칠 수 없으니 "전원을 꽂고 비교"가 먼저다.
- **WebGL 컨텍스트 기본값**: 번들(`mq_js_bundle.js`)은 `canvas.getContext("webgl")`/`("webgl2")`를 옵션 없이 부른다 → 브라우저 기본값 `antialias: true`, `alpha: true`. `high_dpi: true`면 아이폰(dpr 3)에서 캔버스가 2532×1170이고 매 프레임 4배 샘플을 칠하고 합친다. 도트 게임엔 쓸모가 없으니 `index.html`에서 번들보다 먼저 `HTMLCanvasElement.prototype.getContext`를 감싸 `{antialias:false, alpha:false, powerPreference:"high-performance"}`를 끼운다(번들 복사본은 그대로). 헤드리스 Chromium(같은 조건, 3초)에서 그린 프레임 62 → 144(2026-10-25, 실제 iPhone 측정은 아님).
- **시계**: miniquad 웹의 `now()`는 `Date.now()/1000`(ms 단위, 벽시계)이고 macroquad의 `get_frame_time()`은 그것을 **rAF 콜백이 불린
  때** 읽은 차다. 브라우저가 rAF에 넘기는 시각은 화면의 박자(60Hz면 정확히 16.67ms 격자)인데 콜백은 그보다 늦게 불린다 — 가벼운 판은
  1ms 눈금의 흔들림(0.7ms)뿐이지만 무거운 판은 몇 ms다. 누적기 + 보간은 이 흔들림을 **흡수하지 않고 걸음에 옮긴다**(예전에 "흡수한다"고
  적었던 것을 바로잡는다) — 화면 전체가 고르게 흐르는 시점에서 끊김으로 보인다. 고치기: 번들의 `animation` 고리를 감싼 페이지 쪽
  함수가 받는 `t`를 전역에 적고 플러그인 import로 게임에 넘겨 프레임 시간을 그 차로 잰다(번들은 고치지 않는다) + 박자에 맞추기 —
  [고정 타임스텝](../../concepts/fixed-timestep-and-hitstop.md).

## 왜?
- 텍스처 전체 올리기는 구현이 단순하지만 글자가 자주 새로 생기는 UI(타자 효과, 숫자·시간, 다국어)에서 비용이 글자 수 × 아틀라스 크기가 된다. 브라우저마다 올리기 경로의 속도가 달라(Safari가 느린 사례가 있다) 같은 코드가 한 브라우저에서만 버벅인다.
- 픽셀 폰트는 구울 해상도를 높여도 정보가 늘지 않는다. 작게 굽고 정수배로 키우면 모양은 같고 아틀라스는 작다.

## 함정
- **창 크기가 바뀌는 게임은 글자를 한 크기로만 굽는다**(Knellroot 0054): UI 배율이 창 높이를 따라가면 전체 화면을 켜고 끌 때마다(주소창 있음/없음) 새 크기로 또 굽고, macroquad 글자 캐시는 지우지 않아 아틀라스가 다시 4096²까지 컸다(폰에서 글자가 다시 검어짐). 굽는 글자 크기를 DPI로만 정하고(물리 ≈48px, `round(48/dpi)`) 보이는 크기는 모두 `font_scale`로 맞추니, 창을 여러 번 바꿔도 1024²에 머물렀다(헤드리스 DPR 2.625·1에서 잼). 미리 굽기의 열쇠도 (언어, DPI)만.
- **벡터(명조 등) 글꼴은 굽는 크기에 상한을 둔다**(Knellroot 0049): 화면 크기로 굽고 두 언어 표 전부를 1·2·3배 × 보통·굵게로 미리 구우면, 한글 수백 자에서 아틀라스가 4096²(폰·720p)~8192²(1080p 창)까지 컸다. 굽는 물리 크기를 56px 안팎으로 묶고 더 큰 글은 `font_scale`로 늘린다. 미리 굽기는 본문 크기 + 지금 언어 + ASCII만 하고, 큰 제목은 글자가 적으니 처음 그릴 때 굽는다. 그러면 1024²~2048²로 줄어든다.
- **미리 굽는 크기와 그리는 크기의 셈이 다르면 미리 구운 것을 못 쓴다**: macroquad는 그릴 때 `ceil(font_size(u16) × dpi)`로 굽는다. 미리 굽기를 `ceil(실수 px × dpi)`로 하면 소수점 아래만큼 어긋나 같은 글자를 다른 크기로 또 굽는다. 굽는 글자 크기를 정수로 정하고 두 곳이 같은 식을 쓰게 한다. UI 배율이 화면 높이를 그대로 따라가면(정수가 아닌 배율) 더 잘 드러난다.
- 헤드리스 Chromium(소프트웨어 GL)의 프레임 시간은 픽셀 수에 비례해 느려질 뿐 GPU 사정을 보여 주지 않는다. **WebGL 함수를 감싸 올린 바이트를 세는 쪽**이 원인을 가르는 데 낫다.
- 벡터(매끈한) 폰트에 같은 방법을 쓰면 흐려진다. 픽셀 폰트일 때만.
- dpi가 어중간하면(1.25 등) 정수배 조합이 없을 수 있다. 처음 판은 이때 화면 크기로 구웠는데, 그러면 아래처럼 아틀라스가 커진다 → 지금 방법은 아래 마지막 두 줄(정확히 구워지는 크기 + 정수가 아닌 배).
- **어중간한 dpi(Android 2.625·2.75·3.5)에서 정수배 조합을 못 찾아 화면 크기로 구우면 아틀라스가 4096²까지 큰다.** 큰 아틀라스에서 Android Chrome 글자가 검게 뭉개졌다(iOS dpi 3은 멀쩡).
  - 의심 원인: 기본 셰이더의 `varying lowp vec2 uv`. 폰 GPU의 낮은 정밀도로는 큰 텍스처의 글자 칸을 정확히 못 집는다. 실기기 확인 전이다.
  - macroquad는 `ceil(font_size × dpi)`로 굽는다. 그러니 `font_size = 굽는 크기 / dpi`가 정수일 필요는 없다. `ceil(k × dpi) = 12m`인 정수 k를 찾으면 된다.
  - 그래도 정수배가 없으면 작게(예: 24px) 굽고 **정수가 아닌 배**로 키운다. 픽셀 폭이 조금 고르지 않아도 선명하고 아틀라스가 작다.
  - 아틀라스 크기는 헤드리스에서 `texImage2D`를 감싸 세면 dpi별로 바로 보인다(`deviceScaleFactor`).
- **그리는 도중 아틀라스가 커지면 그 프레임 글이 지워진 텍스처를 본다.**
  - 넘칠 때 `cache_sprite`는 이미지를 두 배로 만들고, `texture()`는 옛 텍스처를 `delete_texture` 한 뒤 새로 만든다.
  - 같은 프레임에 이미 쌓인 글 그리기는 옛 텍스처 ID를 들고 있다. 웹 콘솔에 `glBindTexture called with an already deleted texture ID`가 찍히고, 그 프레임 글이 빠질 수 있다.
  - 미리 굽기 목록이 **언어 표의 글자만**이면 표 밖에서 찍는 글자를 놓친다(버튼 이름 "Enter"·"J", 로고, 숫자, 개발 화면). 그러면 그 글자들이 처음 그려질 때 넘친다.
  - 출력 가능한 ASCII 전부와 **다른 크기(두 배 제목 등)**도 같이 굽는다.
  - 표를 고치기만 해도 언제 넘치는지가 바뀐다. 예: 이름을 라틴 문자에서 현지 글자로 바꾸면 그 라틴 글자가 목록에서 빠진다.
  - **번역하지 않는 개발 화면**(시나리오 목록·대화 검수 등 한 언어로만 쓴 글)이 있으면, 다른 언어에서 그 화면을 처음 열 때 넘친다. 개발 판에서만 그 문자 집합을 통째로(예: 폰트에 든 한글 2,350자, 폰트 cmap에서 뽑은 목록을 `include_str!`) 기본 글꼴로 굽는다 — 12px 픽셀 폰트면 1024² 안에 든다(nail-under-the-roots, 2026-11-24, 영어·프랑스어·일본어 헤드리스에서 오류 0건).

- **표가 자라면 한 크기로만 구워도 아틀라스가 다시 2048²가 된다**(Knellroot 0254). 한글 약 620자를 물리 48px로 구우니 2048²였다(1024²에는 약 400자). Android 핸드헬드 Chrome에서 그 글꼴만 글자 칸마다 **불투명한 검은 네모**였다. 같은 기기 APK·iOS 웹은 멀쩡했으니 Android Chrome의 WebGL 경로에서만이다. 같은 화면에서 아틀라스가 작은 다른 글꼴은 멀쩡했다.
  - 검은 네모(0,0,0,1)는 WebGL이 쓸 수 없는 텍스처를 읽을 때 돌려주는 값과 같다. 정밀도 문제라면 글자가 뭉개지지 검어지지는 않는다 → 의심은 큰 텍스처 자체다(확인 못 함).
  - 고침: macroquad는 `Font` 하나에 아틀라스 하나다. 그래서 **같은 TTF를 여러 번 읽어 글자를 나눠 담는다**(한 장에 N자, 처음 본 글자는 자리가 남은 장에). 글은 같은 장 글자끼리의 토막으로 그리고, 폭은 토막 폭을 더한다.
  - macroquad는 글자마다 advance로 나아가므로 토막 폭의 합은 한 번에 그린 폭과 같다. 장 사이의 커닝만 빠진다.
  - 굽는 크기를 줄이는 것보다 낫다. 명조 같은 벡터 글꼴은 작게 구워 늘리면 흐려진다.
  - 표에 글을 더할 때마다 헤드리스 `texImage2D` 감싸기로 1024² 넘는 글자 텍스처가 없는지 본다.

## 관련 노트
- [픽셀 퍼펙트 렌더링](pixel-perfect-rendering.md)
- [WASM 빌드와 JS 번들](wasm-build.md) — 헤드리스 확인, WebGL 후킹
- [중국어·일본어 픽셀 폰트](../fonts/cjk-pixel-fonts.md)
