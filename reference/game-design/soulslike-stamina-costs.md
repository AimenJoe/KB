---
title: 소울라이크의 구르기·점프 기력 값 — 기력 막대와 회복에 견준 몫(DS3·Elden Ring·Bloodborne·Salt and Sanctuary)
type: reference
tags: [gamedev, game-design, combat, soulslike, stamina]
status: draft
created: 2026-12-01
updated: 2026-12-01
verified: |
  2026-12-01 다시 확인(위키를 직접 열어 읽음 — 모두 팬 위키, 개발사 수치 문서는 못 찾음):
    - Dark Souls III: 구르기 16 · 뒷걸음 11 · 점프 20, 기력 회복 기본 45/초(darksouls3.wikidot.com/stamina의 Action 표).
      막대: 지구력 11에서 95(위키 표의 가장 낮은 줄), 지구력 40에서 160(소프트 캡), 99에서 170. 장비 무게 70% 넘으면 회복 37/초(fextralife).
    - Elden Ring: "Rolls and backsteps always cost 12 Stamina regardless of Equip Load"(fextralife Equip Load 문장). 막대: 지구력 1에서 80, 99에서 170(fextralife Stamina 표).
      다른 글(공략 블로그)은 "무게가 무거우면 구르기 기력이 더 든다"고 적어 갈린다 — 위키 쪽을 적었지만 직접 재 보지 않았다.
      점프: Bandai Namco 공식 전투 안내가 "a sizeable amount of Stamina"라고만 적는다(1차지만 숫자 없음). 점프의 수는 못 찾았다. 기본 회복 속도도 못 찾았다.
    - Bloodborne: 회피(스텝) 1번 10(fextralife Stamina). 막대의 절대값·회복 속도는 위키 쪽글에 없었다(지구력 40 캡과 레벨당 증가만) —
      Knellroot 조사 메모의 "지구력 40에서 160"은 이번에 다시 확인하지 못했다.
    - Salt and Sanctuary: 막대 = 30 + 10 × 의지(fextralife Stamina). 구르기 40 → 35는 일본 팬 위키의 업데이트 기록(Enhanced 모드 줄)뿐이고
      같은 기록에 "Classic과 같게 되돌림" 줄도 있어 어느 판의 값인지 갈리지 않는다. 점프 값은 못 찾았다.
    - 가벼운 공격 한 대의 기력은 이번에 찾지 않았다(Knellroot 조사 때도 위키 쪽글에 무기별 숫자가 모여 있지 않았다).
  1차(Knellroot에서 직접 측정·실행, 결정 0289, 2026-11-30): 막대 100 · 회복 28/초 · 평타 12 · 구르기 30 → 24 · 점프 12 → 10(`tuning.rs`·얼린 값 파일에서 읽음).
  아래 "몫" 열과 "한 번 구르기를 되찾는 초"는 위 값으로 이 노트에서 셈한 것이다.
sources:
  - http://darksouls3.wikidot.com/stamina
  - https://darksouls3.wiki.fextralife.com/Stamina
  - https://eldenring.wiki.fextralife.com/Equip+Load
  - https://eldenring.wiki.fextralife.com/Stamina
  - https://www.bandainamcoent.com/news/elden-ring-introduction-part-4-combat-guide
  - https://bloodborne.wiki.fextralife.com/Stamina
  - https://saltandsanctuary.wiki.fextralife.com/Stamina
  - https://wikiwiki.jp/salt_sanc/%E3%82%A2%E3%83%83%E3%83%97%E3%83%87%E3%83%BC%E3%83%88%E6%83%85%E5%A0%B1
  - https://github.com/AimenJoe/knellroot/blob/release/v0.9/docs/decisions/0289-feel-and-difficulty-from-the-second-judgment.md
---

# 소울라이크의 구르기·점프 기력 값

## 요약
구르기 값의 절대 숫자는 게임마다 막대 크기가 달라 견줄 수 없다. **막대에 견준 몫**과 **그 값을 되찾는 초(값 ÷ 회복 속도)** 둘로 바꿔 견준다.
큰 소울 셋은 구르기가 막대의 약 15~17%(낮은 지구력) → 7~9%(높은 지구력)이고, DS3는 한 번 구르기를 0.36초 만에 되찾는다. 인디 2D(Salt and Sanctuary)는 막대의 30~40%대로 훨씬 비싸다.
숫자는 모두 팬 위키다 — 개발사가 낸 수치 표는 찾지 못했다.

## 본문

### 값 표(위키, 2026-12-01 확인)
| 게임 | 구르기 | 뒷걸음 | 점프 | 기력 막대 | 기본 회복 |
|---|---|---|---|---|---|
| Dark Souls III | 16 | 11 | 20 | 95(지구력 11) · 160(40, 소프트 캡) · 170(99) | 45/초(무게 70% 넘으면 37) |
| Elden Ring | 12(무게와 상관없이 — 위키) | 12 | 쓴다("sizeable" — 공식 안내), 수 못 찾음 | 80(지구력 1) · 170(99) | 못 찾음 |
| Bloodborne | 10(스텝) | — | — | 못 찾음 | 못 찾음 |
| Salt and Sanctuary | 40 → 35(어느 모드의 값인지 갈림) | — | 못 찾음 | 30 + 10 × 의지 | 못 찾음 |

### 바꿔 본 몫(이 노트의 셈)
| 게임 | 구르기 ÷ 막대 | 점프 ÷ 구르기 | 한 번 구르기를 되찾는 초 |
|---|---|---|---|
| DS3 | 17%(95) → 9.4%(170) | 1.25 | 0.36초(45/초) |
| Elden Ring | 15%(80) → 7%(170) | — | — |
| Bloodborne | 막대를 못 찾아 셈 못 함 | — | — |
| Salt and Sanctuary | 의지 7(막대 100)이면 35~40% | — | — |
| Knellroot(견줌, 1차) | 30% → 24% | 0.4 | 1.07 → 0.86초(28/초) |

## 왜?
- 구르기의 "비쌈"은 몫 하나로 안 정해진다. 같은 몫이라도 회복이 느리면 다음 구르기까지 오래 묶인다 — Knellroot는 몫을 24%로 낮춘 뒤에도 되찾는 초가 DS3의 두 배를 넘는다. 그래서 큰 셋(15~17%)에 맞추지 않고 그 사이에 두었다(사장 판정 "조금 줄이자"에 맞춘 가장 작은 걸음 — 설계 판단이지 사실이 아니다).
- 막대가 레벨로 커지는 게임은 같은 구르기가 뒤로 갈수록 싸진다(DS3 17% → 9%). 막대가 고정인 게임과 견줄 때는 **초반 몫**을 쓴다.

## 함정
- 위키 숫자는 판(패치·모드)이 섞인다. Salt and Sanctuary의 40/35처럼 같은 기록 안에서 갈리면 "어느 판인지 모름"으로 적는다.
- Elden Ring의 "무게와 상관없이 12"는 위키 한 문장이고, 반대로 말하는 공략 글이 있다. 프레임 표의 "12"(무적 프레임)와 헷갈린 글도 있다.
- 몫만 맞추고 회복 속도를 안 보면 같은 값이 전혀 다르게 느껴진다.
- "되찾는 초"는 회복이 다시 시작하기까지의 지연(Knellroot 0.8초)을 넣지 않은 값이다. 큰 셋의 지연은 이번에 찾지 않았다.

## 관련 노트
- [1인 개발용 액션 로그라이트 설계 원칙](../../concepts/action-roguelite-for-solo-dev.md) — 캔슬에도 기력이 든다
- [모든 행동에 재사용 대기](../../concepts/action-reuse-gating.md) — 공용 자원(기력)이 막을 때
- [공격 타이밍 패링](../../concepts/timing-parry.md) — 패링의 기력
