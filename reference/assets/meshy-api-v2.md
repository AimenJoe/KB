---
title: Meshy API v2 — 작업 하나의 꼴, 저폴리 전용 모델(Smart Topology), 값, v1이 꺼지는 날
type: reference
tags: [assets, 3d, meshy, gltf, gamedev]
status: draft
created: 2026-12-08
updated: 2026-12-26
verified: |
  1차 출처로 확인(공식 문서, 2026-12-08 읽음): docs.meshy.ai `llms.txt`(v2 색인 · LLM 안내) · `/api/pricing` · `/api/v2/models` ·
  `/api/v2/image-to-3d` · `/api/v2/rigging` · `/api/v2/animation` · `/api/v2/image-to-image` · `/api/v2/tasks` · `/api/v2/balance`.
  - 끝점 · 인자 · 값 · 한도 · v1이 꺼지는 날(새 기능 2027-01-15까지, v2 판이 있는 끝점은 2027-03-15에 멈춤)은 모두 위 문서의 글이다.
  1차(직접 실행, 2026-12-08, knellroot — Pro 플랜 API 키):
  - `GET /openapi/v2/balance`가 v1과 같은 값을 준다(0 크레딧). `GET /openapi/v2/animations/library`는 배열 — `rig_type` biped 678 ·
    quadruped 127.
  - Image to 3D `meshy-t2.5` + `meshy-n1` · `target_polycount` 1200: **15 크레딧, 45초 안**, GLB 삼각형 1,172 · 정점 1,003 ·
    이어지지 않은 조각(섬) 16 · 텍스처 PNG 한 장. `meshy-t2` 같은 인자: 15 크레딧, 삼각형 1,240 · 정점 1,084 · 섬 19.
    같은 그림의 `meshy-6`(v1, 리메시 3만): 30 크레딧, 삼각형 30,000 · **섬 1**(한 덩어리).
  - 그림 한 장(앞)으로 받으면 뒤는 모델이 지어낸다 — t2.5는 등에 진 틀의 아래를 상자로 만들었고 t2는 그림의 틀 꼴을 지켰다(한 번의
    시험 — 모델의 성질이라고 일반화하지 않는다).
  1차(직접 실행, 2026-12-26, knellroot — 소품 열: 그림 `nano-banana-2` 60 + 메시 150 크레딧): 아래 "소품에 써 보니"의 전부.
  확인 못 함: v2의 리깅 · 동작 입히기 · Text to Motion · Video to Motion · Model Edit · Retexture · Multi-Image to 3D는 부르지 않았다
  (문서의 글만). `meshy-n1`의 텍스처가 `meshy-7`보다 저폴리에 나은지는 눈으로 견주지 않았다. 네발 리깅의 품질.
sources:
  - https://docs.meshy.ai/llms.txt
  - https://docs.meshy.ai/api/pricing
  - https://docs.meshy.ai/api/v2/models
  - https://docs.meshy.ai/api/v2/image-to-3d
  - https://docs.meshy.ai/api/v2/rigging
  - https://docs.meshy.ai/api/v2/tasks
---

# Meshy API v2

## 요약
2026-12에 나온 v2는 ① 모든 작업이 **한 가지 꼴**(만들기 → `tasks/{id}` 읽기 → `output`)이고 ② 게임용 저폴리를 **삼각형 수를 정해서**
주는 모델(Smart Topology `meshy-t2.5` · `meshy-t2`)과 저폴리용 텍스처 모델(`meshy-n1`)이 있고 — 메시 + 텍스처가 15 크레딧으로 보통
모델(30)의 절반 ③ v1은 2027-03-15에 꺼진다. 촘촘한 메시를 받아 줄이던 파이프라인은 저폴리 전용 모델로 바꿀 만하다.

## 본문

### 작업의 꼴(v1과 달라진 것)
| | v1 | v2 |
|---|---|---|
| 만들기의 답 | `{"result": "<id>"}` | `202` + 작업 객체(`id` · `status` · `input` · `output: null`), `Retry-After` 헤더 |
| 읽기 | 끝점마다 `GET /v1/<끝점>/{id}` | 어느 작업이든 `GET /openapi/v2/tasks/{id}`(끝점별 읽기는 404 `route_not_found`) |
| 결과 | 맨 위(`model_urls` · `result`) | `output` 안(`output.model_urls.glb` · `output.image_urls` · `output.rigged_character_glb_url` …) |
| 실패 | 끝점마다 다름 | HTTP 오류 `{type, code, message, doc_url}` / 작업 실패 `task_error{type, code, message}` |
| 모르는 인자 | 조용히 무시 | `400 parameter_unknown`(글이 무엇을 보낼지 말한다) |
| 텍스처 모델 | 기본값 있음 | **`texture_model` 필수**(텍스처를 받는다면) |

- 상태: `PENDING` · `IN_PROGRESS` · `SUCCEEDED` · `FAILED` · `CANCELED`. 읽기도 초당 한도(20)에 든다 — `Retry-After`만큼 기다린다.
- `output`의 주소는 서명돼 있고 `expires_at`에 죽는다 — 받자마자 내려받는다. v1로 만든 작업도 v2의 `tasks/{id}`로 읽힌다.
- 만들기가 시간 초과로 끊겨도 **다시 보내지 않는다**(작업이 하나 더 생겨 값을 또 낸다) — `GET /tasks?type=…`로 찾는다.
- `GET /openapi/v2/balance`: `balance` · `monthly_credits`(다음 달 지움 `monthly_resets_at`에 사라진다) · `permanent_credits`. 0 크레딧.

### 모델 고르기
| 만들 것 | `ai_model` | `texture_model` | 값(메시 + 텍스처) |
|---|---|---|---|
| 리깅할 게임 캐릭터 · 면 수 예산이 있는 것 | `meshy-t2.5`(`target_polycount` 100~30,000, 기본 15,000) | `meshy-n1` | 15 |
| 소품 여럿 · 빠르게 | `meshy-t2`(100~15,000, 기본 4,000 — "부위가 따로") | `meshy-n1` | 15 |
| 쿼드가 필요한 것(3D 도구에서 고칠 것) | `meshy-t3-preview`(쿼드 100~15,000) | `meshy-7` | 20 |
| 가장 촘촘한 것 | `meshy-7.5`(`latest`) · `meshy-7.1` · `meshy-6` | `meshy-7` | 30(`geometry_resolution` 2k/4k +5) |
| 촘촘한 것 + 노멀 맵 실은 저폴리 | `meshy-7.5` + `add_low_poly: true` | `meshy-7` | 30 + 10 |
| 싼 초안 | `meshy-6-lite` | `meshy-6-lite` | 15(메시만 5) |

- 저폴리 전용 모델은 삼각형만 만든다(`topology: "quad"`는 400), 리메시 인자 · `image_enhancement`를 무시한다.
  `auto_polycount: true`는 그림을 보고 면 수를 고른다(t2.5 · t3).
- 텍스처 모델: `meshy-7`(PBR · 글 프롬프트 · 4K/8K) / `meshy-n1`(참조 그림에서 **바탕색만** 2K — 모델 위에 바로 칠해 이음매가 적다,
  글 프롬프트 · PBR · 4K 없음) / `meshy-6-lite`(2K). 텍스처 모델은 값을 바꾸지 않는다.
- 여러 장(2~4, 앞이 먼저)으로 받는 Multi-Image to 3D에는 **저폴리 전용 모델이 없다**(보통 모델 · `meshy-6-lite`만).
- Image to Image의 `generate_multi_view: true`는 앞 · 옆 · 뒤를 따로 준다(바탕 없음). 기본 `background`가 `transparent`(v2는
  바탕을 지워서 준다 — 그린 바탕을 원하면 `opaque`).

### 그 밖의 값(크레딧, 2026-12-08)
그림 nano-banana 3 · nano-banana-2 6 · pro 9 / 리깅 5(가능한지 보기 1) · 라이브러리 동작 하나 3 · Text to Motion prime 10 · swift 3 ·
Video to Motion 초당 5 / Retexture 10(8K 15) · Remesh 5 · UV Unwrap 5 · Model Edit 20 · Convert 1 · Resize 1.

### 리깅
두발(`biped`, 기본)과 **네발(`animation_type: "quadruped"`)**. 네발은 뼈 이름 틀(`skeleton_template`) · 손가락을 같이 못 보내고,
입힐 수 있는 동작은 라이브러리의 `rig_type: quadruped`뿐이다. 몸은 +Z를 봐야 하고 38만 삼각형까지. 리깅 작업마다 걷기 · 달리기가 딸려 온다.

## 왜?
- **왜 저폴리 전용 모델인가**: 촘촘한 메시(3만 삼각형)는 한 덩어리로 붙어 온다 — 1~2천 정점으로 줄이면 얇은 부위(지게 · 뿔 · 다리)가
  몸에 먹히고, 부위를 가르려면 높이 · 색 문턱을 모델마다 손봐야 한다([AI 3D 메시를 강체 부위 모델로](../../guides/ai-mesh-to-rigid-part-model.md)).
  저폴리 전용 모델은 처음부터 그 면 수로 "짓는" 것이라 면이 깨끗하고, 직접 재 보니 **부위가 이어지지 않은 조각으로 온다**(섬 16~19) —
  이어짐으로 부위를 고를 수 있다. 값은 절반, 시간은 분 → 초.
- **왜 지금 옮기나**: v1은 날짜가 박혀 있고, v2는 v1의 작업도 읽는다 — 옮기는 값이 가장 쌀 때는 쓰는 끝점이 적을 때다.

## 함정
- 줄이기 스크립트가 촘촘한 원본을 전제하면(줄이는 비율을 0.2 아래에서만 찾는 식) 이미 예산 안인 저폴리 메시를 한 번 더 뭉갠다 —
  먼저 줄이지 않고 재 본다.
- 받은 GLB의 정점 수 ≠ 내 엔진의 정점 수: UV를 새로 펴거나 면마다 법선을 가르면 이음매에서 갈린다(같은 1,172 삼각형이 Meshy의 UV로
  1,003, 새로 편 UV로 1,340).
- 그림 한 장이면 보이지 않는 쪽은 모델이 지어낸다. 뒤가 중요하면 여러 방향 그림을 먼저 받아 본다(그러면 저폴리 전용 모델은 못 쓴다 —
  값과 맞바꾼다).
- 달마다 주는 크레딧은 다음 지움에 사라진다(`monthly_resets_at`) — 남는 크레딧보다 먼저 쓰인다고 문서에 적혀 있지는 않다(확인 못 함).

### 소품에 써 보니(열 개 — 수레 · 우물 테 · 나무 기둥 · 손잡이 · 줄 묶음 · 흙더미 …)
- **움직일 부위가 있으면 `meshy-t2`**(수레의 바퀴, 손잡이의 가로대가 따로 떨어진 섬으로 왔다), 한 덩어리면 `meshy-t2.5`(꼴이 그림에 가깝다).
- **속이 빈 것의 안감이 뒤집힌 상자로 올 수 있다** — 짐칸의 안감 윗면이 덮개처럼 막았다. 위에서 광선을 쏘아 바닥 높이를 재면 바로 드러난다.
- **나란한 굵은 줄 · 널은 사이가 뚫려 온다.** 다시 뽑기보다 안쪽에 조금 작은 상자를 넣어 메우는 편이 싸다.
- **받은 비례가 아니라 부딪힘의 크기에 맞춘다**, 그리고 **실제 크기로 짓는다**: 외곽선을 법선으로 부풀려 그리는 게임에서 한 변 1로 지어
  늘이면 외곽선도 그 배로 굵어진다.
- **빛깔에 붉은 기가 돈다**(열 가운데 잰 여덟의 평균 색상 17 ~ 29도 — 이 그림체에서의 관찰). 따뜻한 조명 아래에서 녹처럼 붉어져 텍스처의
  채도를 낮추고 바라는 빛깔 쪽으로 옮겼다.
- 밝기와 빛깔은 회색 시험장이 아니라 **실제 장소의 조명**에서 고른다 — 문제 둘 다 거기서만 보였다.

### 몸 하나를 두 모델로 견줘 보니(같은 그림 · 같은 예산 정점 700)
- 이 몸에서는 촘촘한 `meshy-7.5`를 줄인 쪽이 `meshy-t2.5`(1,300 삼각형)보다 **색이 그림에 가까웠다**(저폴리 쪽은 푸른 기). 하나만 본 것이라
  규칙은 아니다 — 자주 보는 몸은 둘 다 받아 견줄 만하다.
- **부위로 자른 몸은 돌 때 잘린 자리로 뒤가 비친다.** 잘린 가장자리의 정점을 이웃 부위 속으로 밀어 넣은 깃(폭의 0.8배로 오므림)을 달면
  다시 받지 않고 메워진다. 깃의 정점을 가장자리와 나눠 쓰고 부드러운 음영으로 두면 늘어나는 정점이 1/3쯤이다(각지게 108 → 40).

## 관련 노트
- [AI 3D 메시를 작은 게임용 강체 부위 모델로](../../guides/ai-mesh-to-rigid-part-model.md)
- [AI 리깅 동작을 스킨 게임 모델로](../../guides/ai-rigged-motions-to-skinned-game-model.md)
- [레트로 3D 모델 파이프라인](retro-3d-models-blockbench-gltf.md)
