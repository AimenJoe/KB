---
title: "탑다운 게임의 탐험 재미 — 닫을 수 있는 틈, JRPG의 막힘·단서·다시 읽히는 지도, 동료는 짐이 되지 않게"
type: concept
tags: [gamedev, game-design, level-design, exploration, jrpg]
status: draft
created: 2026-12-07
updated: 2026-12-07
verified: |
  1차, 내가 원문을 직접 열어 글자를 맞춤(2026-12-07):
    - God of War(Game Informer 2018-01-22): Shroff "keeping combos continuing … made a lot of sense autonomously" / 기절·쓰러뜨리기는
      "didn't make sense to do autonomously. Because that may not be what the player wants", Barlog "we weren't making an escort-mission game".
    - Minit(Game Developer): Calis "We know how far you can walk in a minute so we can design the world around it",
      "we really love hiding things in plain sight, and having them close to where you spend 20 or 30 runs".
    - BioShock Infinite의 Elizabeth(GamesBeat, Abercrombie 강연 보도): "We found ourselves needing to provide an icon spotlight on the challenge".
    - Gómez-Maureira 외 2021(CHI PLAY, Shinobi Valley): 254명, 3D 오픈 월드, 빽빽한 숲은 탐험할 곳이 아니라 경계로 읽힘.
  1차, 조사 에이전트가 읽음(같은 세션, 내가 다시 열지 않음 — 다섯 갈래 조사 · 2026-12-07):
    - Loewenstein 1994 정보 격차 이론(스캔 PDF라 내 쪽에서는 글자를 못 뽑음), To·Ali·Kaufman·Hammer 2016, Khan & Rahman(미니맵 vs 랜드마크
      말 안내, 34명), Dormans 2010, Gilbert 1989, Iwata Asks(젤다 1·꿈꾸는 섬), Miyamoto 1991 가이드북 인터뷰(GlitterBerri 번역),
      Tunic·Sea of Stars·CrossCode·Hyper Light Drifter·Death's Door·Hades·Unsighted·Undertale·Outer Wilds 개발자 발언,
      Horii 2011·Sakaguchi·Ishii(성검전설) 인터뷰, Tajiri 1999 TIME.
  2차만 있음: 젤다 1 128화면(검색 요약 — 1988년 보도는 "over 97 scenes"로 어긋남), ALttP 256칸 중 못 가는 6칸(Game Developer 분석),
    BotW "삼각형 법칙·인력"(GDC가 아니라 CEDEC 2017 강연, 팬 번역으로만), 드래곤 퀘스트의 "보이는 성·다리 = 난이도"(설계 묘사이지 Horii 본인 말 아님),
    분량 수치(HowLongToBeat를 옮긴 사이트들).
  확인 못 함: Horii의 "스스로 찾았다고 느끼게" 원문, 크로노 트리거·EarthBound가 보이는 적을 고른 까닭(개발자 발언), 포켓몬 HM–배지 대응 세부,
    A Short Hike GDC 강연 세부(AI 요약만), "never be a burden" 문구, **2D 탑다운에서 비밀을 넌지시 알리는 동료의 선례**(없음 — 해당 절은 3D 사례에서 옮긴 추론),
    탑다운 시점만 다룬 이론·실험(없음).
sources:
  - https://www.cmu.edu/dietrich/sds/docs/loewenstein/PsychofCuriosity.pdf
  - https://dl.digra.org/index.php/dl/article/download/793/793
  - https://liacs.leidenuniv.nl/~plaata1/papers/_CHIPlay21__Shinobi_Valley.pdf
  - https://www.gameinformer.com/b/features/archive/2018/01/22/three-reasons-kratos-son-wont-be-annoying-in-god-of-war.aspx
  - https://www.gamedeveloper.com/design/in-it-to-i-minit-i-designing-a-world-of-one-minute-adventures
  - https://gamesbeat.com/how-soccer-and-theater-helped-irrational-create-bioshock-infinites-elizabeth/
  - https://www.gamedeveloper.com/design/designing-content-for-no-one-an-interview-with-the-team-behind-tunic
  - https://glitterberri.com/a-link-to-the-past/development-interview/
  - https://www.radicalfishgames.com/?p=1168
  - https://quanticfoundry.com/wp-content/uploads/2019/04/Gamer-Motivation-Model-Reference.pdf
---

# 탑다운 게임의 탐험 재미

## 요약
탐험이 재미있는 것은 지도가 넓어서가 아니라 **눈에 띈 틈("저기 뭐가 있지, 어떻게 가지")을 곧 스스로 닫을 수 있다고 믿는 순간이
박자처럼 되풀이되기 때문**이다. JRPG의 "탐험의 맛"은 같은 뼈대 위에 선다: 처음부터 보이는 목표 → 벽 대신 센 적·탈것·사건의 막힘 →
사람의 말이 주는 단서 → 풀리면 지나온 지도가 다시 읽힌다. 업계를 놀라게 한 명작들은 이 틈을 여닫는 새 방법을 냈고, 그 상당수는
계획이 아니라 제약의 부산물이었다. 작은 팀은 넓이가 아니라 **같은 곳을 바뀐 상태로 다시 쓰기**로 탐험량을 번다.
근거는 얇다 — 탐험 재미를 잰 통제 실험은 전투 없는 3D 게임 하나뿐이고, 이름난 원칙 대부분은 실무 경험칙이다.

## 본문

### 1. 명작이 틈을 여닫은 방법(새로 한 것 → 남은 교훈)
| 작품 | 새로 한 것 | 옮길 교훈 |
|---|---|---|
| 젤다 1(1986) | 순서 없는 오버월드, 표시 없는 비밀, 저장. 안내는 설명서·접는 지도·친구로 **카트리지 밖**에 | 바깥 안내(친구·설명서)가 없는 오늘은 그 겹을 게임 안(이웃의 말·채워지는 지도·수첩)으로 들여야 한다. Second Quest는 남은 메모리 절반으로 만든 **같은 지도의 재배치** |
| 신들의 트라이포스(1991) | 비밀을 "표시 없음"에서 **"보이지만 잠김"**으로(턱 위 하트 조각, 물 건너 입구). 빛/어둠 두 세계는 ROM 안의 겹쳐 쓰기 | 닿기 전에 본다 → 뒤지기가 "기억해 둔 할 일 목록"이 된다. Miyamoto는 찾는 기쁨과 못 찾는 답답함을 저울질했다 |
| 꿈꾸는 섬(1993) | 일부러 작은 섬(16×16화면 전해짐), 물물교환 연쇄, 조개 26개 | 작은 범위가 밀도가 된다. 이웃 몇의 "바라는 것"을 엮으면 지도를 한 번 더 쓴다 |
| BotW(2017) | 탑다운 NES풍 시제품으로 "곱하는 놀이"(물체가 서로 반응)를 먼저 증명. 처음 배치는 모두 한 줄로 걸어 다시 놓았다 | 열려 있어도 끌림이 고르지 않으면 모두 같은 길을 걷는다 |
| 드래곤 퀘스트 1·3 | 갈 곳이 지도 한 장에 보이고, **센 적**이 벽 구실(다리 건너면 센 적 — 2차). 3은 배 → 마지막 열쇠 → 오브 → 라미아로 단계적으로 연다 | 벽 대신 "넘을 수는 있되 혼나는" 막힘 |
| 파이널 판타지 1·6 | 탈것 단계가 같은 지도를 다시 읽게 한다. 6의 무너진 세계는 **바뀐 같은 세계**(원래 계획에 없었음) | 새 지도 없이 상태를 바꿔 다시 쓴다 |
| 크로노 트리거(1995) | 보이는 적·같은 화면 전투·합동기·시대를 넘는 인과·엔딩 여럿(갈래를 못 만들어서) | 곁가지는 심부름이 아니라 그 사람의 매듭으로(Kato) |
| EarthBound(1994) | 보이는 적 + 약해진 적은 달아나고 닿으면 이긴다 | **지나온 곳은 조용하게** — 다시 들르기의 피로를 지운다 |
| 포켓몬(1996) | 도감(빈칸)과 기술 관문, 교환 | 모음집은 탐험의 보상을 빈칸으로 바꾼다. Tajiri: 처음 자전거를 탄 아이처럼 "가 보지 않은 곳에 가고 싶다" |
| Tunic·Minit·Death's Door·Sea of Stars·CrossCode | 아는 것이 열쇠·1분 단위 세계·지도 없음과 지름길·격자 없는 이동·높낮이 퍼즐 | 세계를 넓히지 않고 같은 화면을 다시 보게 했다 |

### 2. 이론 — 무엇이 근거가 있고 무엇이 관행인가
- **정보 격차(Loewenstein 1994)**: 모르는 공간 자체는 끌지 못한다. **알아챈 빈칸**이 끌고, 빈칸이 좁혀질수록 세지고, 닫힐 가망이 없거나 오래 걸려 보이면 피한다.
  To 외(2016): 견디는 정도는 빈칸의 크기가 아니라 **닫을 수 있다는 자신감**에 달렸다 → "길을 잃음"과 "막힘"을 가르는 선.
- **유일한 통제 실험(Gómez-Maureira 외 2021, 254명, 3D·전투 없음)**: 어울리지 않는 물체와 높은 전망 자리가 탐험을 가장 많이 끌었다. 빽빽한 숲 같은
  가림은 **경계로 읽혔다**. 목표를 분명히 주거나 보상을 약속하면 탐험이 줄었다. 단서 끝에 아무것도 없으면 다음부터 안 봤다.
- **길 안내**: 길을 그려 주는 미니맵은 랜드마크로 말해 주는 안내보다 공간 기억을 덜 남겼다(Khan & Rahman, 34명). 빛나는 길은 해가 없었다는 연구도 있다 —
  근거는 엇갈린다. 퀘스트 표시와 즐거움을 따로 잰 연구는 못 찾았다.
- **동기**: Quantic Foundry 모델에서 "발견"과 "완성(수집 목록)"은 다른 동기다 — 체크리스트는 발견을 대신하지 못한다.
- **관행(검증 없음)**: 랜드마크(위니)·Lynch의 다섯 요소(게임에서 확인된 것은 랜드마크·경계·NPC뿐)·빵부스러기·삼각형 법칙·40초 규칙·"한 화면 한 생각".
  쓸 만한 형식 틀은 **Dormans의 임무 그래프 vs 공간**(외길 임무를 넓은 지도에 얹을 수 있다, 넓은 임무를 좁은 지도에 얹으면 되짚기가 된다)과
  **Gilbert(1989)의 규칙**(자물쇠를 열쇠보다 먼저 보인다, 소리 없이 영영 놓치는 것은 없게).

### 3. 탑다운 시점으로 옮기기(추론 — 탑다운만 다룬 이론은 없다)
- 탑다운에는 **지평선이 없다**. 먼 실루엣 대신: 같은 화면 안 건널 수 없는 가장자리 너머(강·벼랑·턱 위)의 것, 스크롤 가장자리로 들어오는 것, 화면 밖에서 새는 빛·소리, 사람의 소문.
- 정직하게 숨길 수 있는 곳: 덮개(지붕·나무 그늘) 밑, 키 큰 것의 카메라 반대쪽, 높이 관계(턱이 두 곳을 잇는 것). 다만 **숨긴 것마다 같은 모양의 표시**(끊긴 무늬·눌린 풀)가 있어야 하고, 가림이 경계로 읽히지 않아야 한다.
- 탑다운에서는 고리의 두 끝이 한 화면에 같이 보이는 일이 많아 **"어떻게 저기 가지"를 싸게 연출**할 수 있다 — 턱 아래로 내려와 출발점에 닿는 지름길.
- 밀도의 단위는 3D의 40초가 아니라 **겹친 고리**(몇 초마다 눈에 걸리는 것 · 30초쯤마다 고를 것 · 몇 분마다 바뀌는 상황)와 Minit의 "1분에 걸을 수 있는 만큼".

### 4. 작은 팀의 범위
- 2~5명이 여러 해: Death's Door(약 8.5시간)·Hyper Light Drifter(약 7.8시간, 5년)·Tunic(약 12시간, 7년). 1인 장기: Ocean's Heart 4년("bigger and bigger"), Chained Echoes 7년.
  Tunic의 초기 빌드는 "두 배 컸지만 대부분 빈 공간"이라 잘랐다. 절차 생성으로 채운 쪽(Sparklite·Garden Story)은 지역의 개성을 잃었다는 평.
- 그래서 **다시 들르기**로 번다: 바뀐 상태(사건 뒤의 지역·돌아올 때마다 새 한마디·다른 지역의 재주가 여는 자리)가 새 타일보다 싸다.

### 5. 동료
- **같이 싸우는 동료**: 저절로 하는 일은 **콤보 이어 주기**만, 기절·넘어뜨리기처럼 판을 바꾸는 일은 버튼으로(God of War — 저절로 하면 "플레이어가 원하던 게 아닐 수 있다").
  호위 게임이 아니다(맞지 않게 두면 실패의 절반이 사라진다). 남는 실패: 지형에 낌·길 막기·있으나 마나(성검전설 리메이크·CrossCode 파티). 합동기는 "자주 쓰는 가벼운 것 + 가끔 큰 것" 두 층(Tales of Arise).
- **따라오는 비전투 동료**: Elizabeth는 뒤가 아니라 **플레이어와 목적지 사이**에 섰다. 관심 대상마다 쿨다운, 화면 밖이면 한숨·소리로 부르고, 그래도 못 보면 표시(스포트라이트)를 더했다. 안 보일 때 슬쩍 옮기는 꼼수를 옹호했다.
  2D 탑다운으로는 선례를 못 찾았다 — 옮기면 "몸짓 → 소리 → 작은 표시" 단계, 비밀에만 반응하면 탐지기가 되니 풍경·사람에도 반응하게.

### 6. 한 지역 점검표(손으로 짠 지역 하나에 묻는다 · T = 이론·실험 근거, F = 관행)
1. 들어선 첫 한두 화면 안에 **보이는데 못 닿는 것**이 있나(T).
2. 자물쇠를 열쇠보다 먼저 보나(T/F).
3. 그 틈은 대강 어떻게 갈지 짐작이 가고, 값이 한 나들이 안에 치러지나(T).
4. 끌리는 것은 일부만 보이고 다가가면 나머지가 보이나(T/F).
5. 숨긴 것마다 **같은 모양의 표시**가 있고, 가림이 경계로 읽히지 않나(T).
6. 입구 가까이에 쉬운 첫 비밀이 있어 이 지역의 숨기는 방식을 가르치나(T).
7. 어울리지 않는 물체는 반드시 무언가로 이어지나(T).
8. 막다른 길마다 값이 있고, 그 종류(힘·지름길·아는 것·전망·이야기·꾸밈)가 섞여 있나(T).
9. 임무 그래프를 지도와 따로 그렸을 때 외길보다 넓나. 되돌아가야 하는 자리에 같은 복도 대신 고리나 새로 열린 가장자리가 있나(T).
10. 아는 땅으로 다시 이어져 머릿속 지도를 다시 그리게 하는 연결이 하나 있나(T/F).
11. 어디서든 랜드마크·경계 하나로 자리를 알 수 있고, 랜드마크로 길을 말해 주는 사람이 있나(T).
12. 가장 헤매는 자리에서도 "본 것 하나 · 해 볼 것 하나"를 말할 수 있나(T).
13. 목표가 걸어 돌아다닐 틈을 남기나 — 끌림의 세기가 고르게 흩어져 순서가 플레이어 것인가(T).
14. 몇 초마다 눈에 걸리는 것, 30초쯤마다 고를 것, 몇 분마다 바뀌는 상황이 있나(F).
15. 영영 놓치는 것이 소리 없이 놓치지 않나(F).

## 왜?
- 호기심은 "모르는 것"이 아니라 "알아챈 빈칸"에 반응하므로, 탐험 설계는 **빈칸을 보이게 하고 닫을 가망을 믿게 하는 일**이다. 넓은 빈 땅은 빈칸이 아니다.
- JRPG의 막힘이 벽보다 적·탈것·사건이었던 것은 "넘으려면 무엇이 달라져야 하는가"를 플레이어가 짐작할 수 있게 하기 때문이다 — 짐작 가능한 빈칸이 끌림이 된다.
- 보이는 적·바뀐 같은 세계·지름길은 모두 **다시 지나가는 값**을 낮추는 장치다. 작은 세계를 두 번 쓰게 하려면 두 번째가 피곤하지 않아야 한다.
- 동료의 자동 행동을 이어 주기로 묶는 것은 플레이어의 결정권을 지키려는 것이다. 판을 바꾸는 일이 저절로 일어나면 플레이어의 계획이 깨진다.

## 함정
- 2차 노트·리뷰의 "누가 이렇게 말했다"는 원문과 어긋나기 쉽다. 이번 조사에서도 "삼각형 법칙은 GDC 2017"(실은 CEDEC 2017), "BotW 2D 시제품"(실은 3D 엔진 위의 탑다운 표현)이 바로잡혔다.
- 인용문을 요약 도구로 뽑으면 문장이 잘린다 — 밖에 실을 때는 원문에서 다시 맞춘다.
- 근거가 3D·전투 없는 실험 하나라, 점검표는 **플레이 테스트로 확인할 물음**이지 법칙이 아니다. 물을 것 셋: 지역을 나서는 시험자가 "보았지만 못 닿은 것"을 하나 대나 · 시험자들의 길이 갈리나 · 턱에서 떨어진 사람이 "내가 못 봤네"라고 하나 "안 보였다"고 하나.
- 수집 목록(완성 동기)으로 탐험(발견 동기)을 대신하면 체크리스트 피로가 된다(Ubisoft 탑의 사례 — 개발자 본인의 사과).

## 관련 노트
- [미니맵 없이 길 알려 주기](wayfinding-without-a-minimap.md) — 갈 곳이 빛난다·화면 밖 화살
- [탑다운 2D의 높낮이](top-down-elevation-levels.md) — 턱·비탈, 높이 읽기 규칙 먼저(CrossCode의 비판)
- [선형 진행을 갈래 길로 느끼게 하는 지도](branching-route-map.md)
- [탑다운 모험 구조](adventure-field-and-procedural-dungeon.md)
- [로그라이트 방이 반복되게 느껴질 때](roguelite-room-variety.md) — 모양보다 결정
- [PoC와 Lab](../guides/poc-and-lab-before-content.md) — 시험 줄로 먼저 묻기
