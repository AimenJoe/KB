---
title: 게임 소리(효과음·음악) 구하는 곳 — CC0·CC-BY, 계정 없이 받기, 자체 라이선스의 함정
type: reference
tags: [assets, audio, licensing, gamedev, solo-dev]
status: draft
created: 2026-12-02
updated: 2026-12-02
verified: |
  1차 출처로 확인(2026-12-01~02, Knellroot 0295의 2차 조사 — 클라우드 세션에서 curl로 그 곳의 페이지를 직접 열어 글을 읽음. 계정·키·유료 없음):
  - OpenGameArt: 항목 페이지의 License(s) 칸·Copyright/Attribution Notice 칸, 파일을 계정 없이 받음(음악·효과음 34항목).
    FAQ — 여러 라이선스가 걸린 항목은 "그중 하나만" 따르면 된다. CC-BY는 DRM을 거는 배포망에서 못 쓴다고 풀이하고, OGA-BY는 그 제한을 뺀 것.
    고급 검색 주소의 종류·라이선스 번호(아래 표)로 거른 결과가 실제로 그 라이선스였다.
  - Kenney: support 글 — 에셋 페이지의 것은 모두 CC0, 크레딧 의무 없음(이번에는 curl에 200. 2026-10-29에는 403이었다).
  - Internet Archive: advancedsearch·metadata·download를 계정 없이 부름. USC Optical Sound Effects Library(묶음 usc-sound-effect-archive)의
    항목 여덟 개의 licenseurl이 CC0 1.0이고 FLAC을 받아 풀어 쟀다(모노 48kHz, 한 파일에 여러 번 녹음, 바닥 잡음).
  - BigSoundBank: 소리 페이지 아홉 장의 License 줄이 CC0, licenses 페이지(CC0·WTFPL·퍼블릭 도메인, 권하는 크레딧 문구, Content ID 오신고 대처).
    재생기의 OGG는 주소로 바로 받았다. WAV는 5초 기다리는 폼이라 스크립트로 받지 않았다.
  - Wikimedia Commons: 파일 페이지 Licensing 절을 읽음(CC0·CC BY 4.0·CC BY-SA·GFDL이 섞여 있다). API는 429, 파일 서버(upload.wikimedia.org)는
    12-01에 한 번 200, 그 뒤와 12-02에는 내내 429("Too many requests")였다.
  - freesound: FAQ(라이선스 셋 + 옛 Sampling+, 크레딧 형식)와 API 문서(원본 내려받기는 OAuth2, 미리 듣기는 토큰). 소리 페이지의 원본 단추는 로그인으로 넘어간다.
  - Incompetech: FAQ(전부 CC BY 4.0, 크레딧 세 줄 형식, 크레딧은 찾기 쉬운 곳에)와 곡 목록 pieces.json(1,443곡), mp3 다섯 곡을 주소로 받음.
  - Scott Buckley: licensing 페이지(CC BY 4.0, 크레딧을 못 넣으면 유료, 단독 되팔기·음원 유통 서비스 등록 금지), 곡 페이지 둘, WP REST 검색, mp3 둘.
  - 글만 읽은 곳(내려받기는 안 해 봄): Audionautix, Free Music Archive(License Guide·검색 거르기), ccMixter, Soundimage.org(attribution-info),
    Philharmonia 샘플, Univ. of Iowa MIS, VCSL·VSCO-2-CE(raw.githubusercontent의 LICENSE·README), Sonic Pi 샘플 README, jsfxr, ChipTone, LabChirp,
    99Sounds license, SoundJay tos, SoundBible about, Mixkit license(첫 문단만), BBC Sound Effects licensing, NASA 미디어 지침, LibriVox, FreePD(닫힘 안내),
    gamesounds.xyz, itch.io 태그 목록과 항목 페이지의 Asset license 줄.
  - CC BY 4.0 원문 3(a)(출처 표시 항목)·6(b)(30일 안에 고치면 되살아남).
  2차(요약기로만 읽음 — curl은 403, WebFetch의 요약 글): Sonniss GDC 묶음의 라이선스(상업 사용 됨·크레딧 없음·효과음으로 되팔기 금지·AI 학습 금지,
    2024년 묶음 23.5GB), Pixabay Content License(무료·크레딧 없음·단독 배포 금지).
  확인 못 함(이 세션 네트워크에서 403·429·응답 없음): ZapSplat, Musopen, chosic, filmmusic.io, partnersinrhyme, samplefocus, bandcamp, uppbeat,
    versilstudios.com, itch.io의 CC0로 거른 목록(봇 확인 화면). 열렸지만 라이선스 글을 끝까지 못 읽은 곳: Serpent Sound Studios, Purple Planet,
    Bensound, free-stock-music, Tabletop Audio, quicksounds, freesfx, Soundly, bfxr, freepats.
  확인 못 함: 소리의 질(Claude는 듣지 못한다 — 숫자와 페이지 글뿐), 각 곳의 조건이 법적으로 어떻게 풀리는지(법률 자문 아님).
sources:
  - https://opengameart.org/content/faq
  - https://opengameart.org/art-search-advanced
  - https://kenney.nl/support
  - https://archive.org/details/usc-sound-effect-archive
  - https://archive.org/advancedsearch.php
  - https://bigsoundbank.com/licenses.html
  - https://commons.wikimedia.org/wiki/Category:Sounds_of_bells
  - https://freesound.org/help/faq/
  - https://freesound.org/docs/api/overview.html
  - https://incompetech.com/music/royalty-free/faq.html
  - https://www.scottbuckley.com.au/library/licensing/
  - https://freemusicarchive.org/License_Guide
  - https://soundimage.org/attribution-info/
  - https://philharmonia.co.uk/resources/sound-samples/
  - https://theremin.music.uiowa.edu/MIS.html
  - https://raw.githubusercontent.com/sgossner/VCSL/master/LICENSE
  - https://raw.githubusercontent.com/sgossner/VSCO-2-CE/master/LICENSE
  - https://sfxr.me/
  - https://sfbgames.itch.io/chiptone
  - https://99sounds.org/license/
  - https://www.soundjay.com/tos.html
  - https://sound-effects.bbcrewind.co.uk/licensing
  - https://freepd.com/
  - https://creativecommons.org/licenses/by/4.0/legalcode.en
---

# 게임 소리 구하는 곳

## 요약
유료 팩 없이 게임 소리를 구할 때 여는 순서는 이렇다.
1. **효과음**: Kenney(CC0 팩) → OpenGameArt(CC0, 모자라면 CC-BY) → **BigSoundBank**(CC0 현장 녹음) → **Internet Archive의 USC 효과음 묶음**(CC0, 옛 영화 효과음) → Wikimedia Commons(파일마다 다름). freesound는 가장 넓지만 원본을 받으려면 계정이 있어야 한다.
2. **음악**: OpenGameArt(CC0 → CC-BY) → Incompetech·Scott Buckley(둘 다 CC BY 4.0, 크레딧 문구가 정해져 있다).
3. **그래도 빈 칸**: 합성(jsfxr·ChipTone) 아니면 CC0 악기 샘플(VCSL·VSCO-2-CE)로 직접 만든다.

"무료"라고 적힌 곳의 반은 CC가 아니라 **자체 라이선스**다. 게임에 넣는 것은 되지만 파일을 따로 내놓는 것은 막는다 — 에셋이 든 레포가 공개라면 걸린다. 라이선스는 늘 **그 항목의 페이지에서 그날** 읽고 적는다.

## 본문
"확인" 칸: **직접** = 2026-12-01~02에 페이지를 열어 읽음 · **요약만** = 요약기로만 · **못 엶**.

### 1. CC0·CC-BY로 바로 후보가 되는 곳
| 곳 | 무엇 | 라이선스가 적힌 곳 | 계정 없이 원본 | 스크립트·묶음 | 형식·질 | 걸리는 것 | 확인 |
|---|---|---|---|---|---|---|---|
| OpenGameArt | 게임용 음악·효과음 | 항목의 `License(s)` 칸 + `Copyright/Attribution Notice` 칸 | 됨(파일 주소 그대로) | API 없음. 고급 검색 주소에 종류·라이선스 번호(3절) | ogg·wav·mp3·flac, zip·7z. 질은 들쭉날쭉 | 5절 | 직접 |
| Kenney | UI·타격·RPG 효과음 팩 | support 글 + 팩 안 `License.txt` | 됨 | 팩 zip | ogg, 고르고 깨끗 | 음악·녹음 소리(종·활)는 거의 없다 | 직접 |
| BigSoundBank | 한 사람(Joseph Sardin)의 현장 녹음 3,500개 남짓 | 소리 페이지 `License` 줄 + licenses 페이지 | OGG·MP3는 주소로 바로. WAV·BWF·AIFF는 5초 기다리는 폼 | `search?q=`, UCS 분류 `search?CatID=BELLLrg` | 깨끗한 녹음, 주변 소리가 깔린 것은 설명에 적혀 있다 | 폼을 스크립트로 넘지 않는다(봇 막이). 크레딧은 부탁일 뿐 | 직접 |
| Internet Archive — USC Optical Sound Effects Library | 1930~80년대 할리우드 효과음(무기·종·수레·유리 …) 180항목 | 항목 메타데이터의 `licenseurl`(CC0) | 됨 | `advancedsearch.php?q=collection:usc-sound-effect-archive`, `/metadata/<항목>`, `/download/<항목>/<파일>` | FLAC·WAV·MP3, 모노, 복원하지 않은 옛 녹음이라 바닥 잡음. 한 파일에 여러 번 | 한 번씩 잘라 써야 한다. freesound의 craigsmith 묶음과 같은 것 — 여기는 로그인이 없다 | 직접 |
| Wikimedia Commons | 종·악기·자연의 녹음 | 파일 페이지 `Licensing` 절 | 됨(막히지 않으면) | API | ogg·wav·flac | CC BY-SA가 많다(뺀다). 공용 IP에서는 429가 이어진다 | 직접 |
| freesound | 거의 모든 소리 | 소리 페이지(CC0 · CC BY 4.0 · CC BY-NC 4.0 · 옛 Sampling+) | **안 됨**(로그인) | API 키. 원본은 OAuth2, 미리 듣기(mp3·ogg)는 토큰만 | 올린 형식 그대로, 질은 들쭉날쭉 | NC가 섞여 있다. 미리 듣기는 손실 압축. 크레딧 형식: `"제목" by 사용자 (주소) licensed under CCBY 4.0` | 직접 |
| Incompetech(Kevin MacLeod) | 음악 1,443곡 | FAQ: 전부 CC BY 4.0 | 됨(mp3 주소) | `pieces.json`(악기·느낌·설명·빠르기) | mp3 | 크레딧 세 줄 형식 그대로, 찾기 쉬운 곳에. 널리 쓰여 귀에 익은 곡이 많다 | 직접 |
| Scott Buckley | 시네마틱 관현악·피아노 | 곡 페이지: CC BY 4.0 + 그 곡의 크레딧 한 줄 | 됨(mp3 주소, WAV는 따로) | WP REST `wp-json/wp/v2/posts?search=` | mp3 | 크레딧을 못 넣는 쓰임은 유료. 단독 되팔기·음원 유통 서비스 등록 금지. 영상은 Content ID | 직접 |
| Audionautix | 음악 | 첫 페이지: CC BY 4.0 | 안 해 봄 | — | mp3 | 글만 읽음 | 직접(글) |
| Free Music Archive | 음악(곡마다 CC) | 곡 페이지 · 검색의 라이선스 거르기 | 확인 못 함 | — | — | NC·ND·SA 곡이 섞여 있다. 사이트는 권리자가 아니라고 밝힌다 | 직접(글) |
| ccMixter | 리믹스·보컬 | 곡마다 | 확인 못 함 | — | — | 크레딧 의무, 곡마다 조건 | 직접(글) |

### 2. 직접 만들 재료(샘플·합성기)
| 곳 | 무엇 | 조건 | 확인 |
|---|---|---|---|
| VCSL · VSCO-2-CE(sgossner) | 악기 샘플(타악·종·현·관) | 레포의 LICENSE가 CC0 | 직접(raw 주소. github.com 화면은 이 세션에서 403) |
| Univ. of Iowa MIS | 악기 한 음씩 | "제한 없이" 쓸 수 있다고 적혀 있다 | 직접 |
| Philharmonia 샘플 | 관현악 악기 한 음씩 | 상업 작품에 써도 된다. 샘플 그대로 팔거나 내놓는 것만 금지 | 직접 |
| Sonic Pi 묶음 샘플 | 타악·앰비언트 | README: CC0(출처는 freesound의 CC0) | 직접 |
| jsfxr(sfxr.me) | 8비트 효과음 합성 | "Unrestricted commercial use" | 직접 |
| ChipTone | 칩 효과음 합성 | 만든 소리는 CC0 | 직접 |
| LabChirp | 효과음 합성(Windows) | 도구는 무료. 만든 소리의 조건은 안 적혀 있다 | 직접 |

### 3. OpenGameArt 고급 검색의 번호
`https://opengameart.org/art-search-advanced?keys=<낱말>&field_art_type_tid[]=<종류>&field_art_licenses_tid[]=<라이선스>&sort_by=count&sort_order=DESC`

| 종류 | 번호 | | 라이선스 | 번호 |
|---|---|---|---|---|
| Music | 12 | | CC0 | 4 |
| Sound Effect | 13 | | CC-BY 3.0 / 4.0 | 2 / 17981 |
| | | | OGA-BY 3.0 / 4.0 | 10310 / 31772 |
| | | | CC-BY-SA 3.0 / 4.0 | 3 / 17982 |
| | | | GPL 2.0 / 3.0 | 5 / 6 |

라이선스 번호를 여러 개 주면 "그중 하나라도 걸린 항목"이 나온다 — 결과의 페이지를 열어 칸을 다시 읽는다.

### 4. 자체 라이선스라 조심할 곳 · 쓰지 않는 곳
| 곳 | 조건(읽은 것) | 판단 | 확인 |
|---|---|---|---|
| Sonniss GDC 묶음 | 상업 사용 됨 · 크레딧 없음 · 효과음으로 되팔기 금지 · AI 학습 금지. 해마다 수십 GB | 게임에는 됨. 공개 레포에 파일을 두는 것은 "따로 내놓기"가 될 수 있다 | 요약만 |
| 99Sounds | 로열티 없음 · 크레딧 의무 없음. **무료라도 파일만 따로 다시 내놓지 못한다** | 위와 같다 | 직접 |
| SoundJay | 게임·앱에 됨. 파일을 받게 올리기 · 효과음 재료로 쓰기 · AI 금지 | 위와 같다 | 직접 |
| Pixabay | 무료 · 크레딧 없음 · 단독 배포 금지 | 위와 같다. 올린 사람이 권리자인지는 아무도 보증하지 않는다 | 요약만 |
| Mixkit | 항목 종류마다 라이선스가 따로 | 효과음 라이선스 원문은 못 읽음 | 직접(첫 문단) |
| SoundBible | 소리마다 CC BY 아니면 퍼블릭 도메인 | 소리 페이지에서 하나씩 | 직접 |
| Soundimage.org(Eric Matyas) | 자체 라이선스. **게임 안** 크레딧 화면에 `Music by Eric Matyas / www.soundimage.org` 필수(상점 설명란으로는 안 됨) | 크레딧 화면이 있으면 됨 | 직접 |
| BBC Sound Effects | RemArc 라이선스 — 상업 사용 불가 | 안 씀 | 직접 |
| FreePD | 사이트가 닫혔다(2008~2025) | 없음 | 직접 |
| NASA · LibriVox | 미국 안에서 저작권이 없는 것이 보통(NASA는 출처 밝히기 · 로고 예외) | 소리 자체가 게임에 맞는 일은 드물다 | 직접 |
| gamesounds.xyz | Kenney · Sonniss 묶음의 거울 | 거울은 라이선스의 출처가 아니다 — 원래 곳에서 읽는다 | 직접 |
| itch.io | 항목마다 `Asset license` 줄 | 태그 목록은 열리지만 CC0로 거른 목록은 봇 확인 화면 | 직접(일부) |
| ZapSplat · Musopen | — | — | 못 엶(403) |

### 5. OpenGameArt에서 실제로 본 것
- **페이지와 묶음이 다른 말을 한다**: 페이지 칸은 CC-BY 3.0인데 zip 안 EULA는 "양도할 수 없는 라이선스"와 다른 크레딧 형식을 요구했다 → 뺐다.
- **다시 올린 것 같은 파일 이름**(`win-176035.mp3`처럼 스톡 사이트의 번호가 붙은 것) → 올린 사람이 권리자인지 알 수 없어 뺐다.
- **루프 서비스로 만든 곡**("○○의 루프로 만들었다")을 CC0로 낸 것 → 루프의 조건이 CC0를 허락하는지 알 수 없어 뺐다.
- **다른 소리를 가공한 것**: 설명에 적힌 원본(freesound·다른 OGA 항목)의 라이선스도 열어 본다. 원본이 CC0면 통과.
- **작가 사이트의 조건이 뒤에 바뀐 것**: OGA 칸은 CC-BY 그대로인데 작가 사이트는 "쓰기 전에 연락"으로 바뀌어 있었다. 한번 준 CC 라이선스는 거둘 수 없지만, 쓰기 전에 사이트 글을 읽고 기록에 날짜를 남긴다.
- **상업 게임의 소리를 "본뜬" 것**이라고 작가가 적은 효과음 → 녹음을 가져온 것이 아니어도 닮음이 걸리면 뺀다.

### 6. 크레딧 문구(작가가 정해 둔 것은 그대로)
| 곳 | 형식 |
|---|---|
| CC BY 일반 | 제목 · 작가 · 라이선스 이름과 주소 · 원본 주소 · 고쳤으면 고쳤다는 말(CC BY 4.0 3(a)) |
| OpenGameArt | `Copyright/Attribution Notice` 칸의 글 그대로. 비어 있으면 위 일반 형식 |
| Incompetech | `<제목> Kevin MacLeod (incompetech.com)` / `Licensed under Creative Commons: By Attribution 4.0` / 라이선스 주소 |
| Scott Buckley | `'<제목>' by Scott Buckley - released under CC-BY 4.0. www.scottbuckley.com.au` |
| freesound | `"<제목>" by <사용자> ( 소리 주소 ) licensed under CCBY 4.0` |
| BigSoundBank(부탁) | `Additional sounds: Joseph SARDIN - BigSoundBank.com` |

## 왜?
- **CC0와 CC-BY는 "파일을 다시 내놓아도 된다"까지 허락한다.** 자체 "royalty-free" 라이선스는 거의 다 그것을 막는다. 에셋이 든 레포가 공개이거나 웹 빌드가 파일을 주소로 그대로 내주면, 자체 라이선스의 "따로 내놓지 말 것"에 닿는다. 그래서 순서의 앞은 CC0·CC-BY뿐이다.
- **계정 없이 받을 수 있는 곳을 먼저 두는 까닭**: 에이전트·CI가 다시 받을 수 있어야 "어느 파일에서 만들었나"가 재현된다. freesound는 넓지만 원본이 로그인 뒤에 있어, 같은 녹음이 다른 곳(USC 묶음 = Internet Archive)에 있으면 그쪽을 쓴다.
- **라이선스를 항목 페이지에서 그날 읽는 까닭**: 사이트 전체 문구가 아니라 항목마다 다르고(Commons·freesound·OGA), 뒤에 바뀌며(작가 사이트), 거울·모음 사이트는 틀릴 수 있다. Internet Archive의 `licenseurl`은 올린 사람의 주장이다 — 상업 효과음 라이브러리가 CC0·퍼블릭 도메인 표시를 달고 올라와 있는 것을 봤다. 올린 주체가 믿을 만한지(USC 묶음은 Archive 직원 계정 + 디지털화한 사람이 밝혀져 있다)를 같이 본다.
- **CC-BY를 받아들이면** 음악의 폭이 크게 는다(Incompetech 한 곳이 1,443곡). 값은 크레딧 장부다 — 곡마다 문구를 적어 두고, 게임 안 크레딧 화면과 배포물의 글 파일에 넣고, 잘라 고리로 만들었으면 "고쳤다"고 적는다. 어기면 권리가 끝나지만 4.0은 알게 된 날부터 30일 안에 고치면 되살아난다(6(b)).

## 함정
- **CC-BY와 DRM**: OpenGameArt의 FAQ는 CC-BY 작품을 "DRM을 거는 배포망"(iOS·콘솔을 예로 들고, Steam·Android는 묶는 방식에 따라)에서 쓸 수 없다고 풀이한다. 그래서 OGA-BY(그 제한을 뺀 것)가 따로 있다. 이것은 OGA의 풀이이고 CC 쪽의 공식 견해는 확인하지 못했다 — 상점판에 CC-BY 소리를 넣기 전에 한 번 더 읽고, 걱정되면 CC0·OGA-BY를 고르거나 작가에게 묻는다.
- **여러 라이선스 = 하나 고르기**(OGA FAQ). CC0가 섞여 있으면 CC0로 쓸 수 있다. 다만 설명에 "이 파일은 A, 저 파일은 B"라고 갈라 적은 페이지는 그 글이 먼저다. 기록에는 고른 라이선스를 적는다.
- **Commons의 "둘 중 고르기"**: GFDL 또는 CC BY 4.0처럼 고르게 한 파일이 있다 — CC BY를 고르고 그렇게 적는다. CC BY-SA뿐이면 게임에 넣지 않는다(같은 조건으로 내놓기가 따라온다).
- **Commons는 공용 IP를 막는다**: 클라우드 세션에서 API는 429, 파일 서버도 몇 번 뒤 429가 이어졌다. 연락처가 든 User-Agent를 요구하는데 개인 정보를 실어 보낼 수는 없으니, 페이지에서 라이선스만 읽고 파일은 사람이 받는다.
- **봇 막이를 넘지 않는다**: BigSoundBank의 WAV 폼(5초 대기), itch.io의 확인 화면. 주소로 그냥 주는 판(OGG)을 받거나 사람이 받는다. 손실 압축 판에서 만든 것은 기록에 그렇게 적는다.
- **옛 효과음 묶음은 한 파일에 여러 번 찍혀 있다**(USC): 바닥 잡음 위로 솟은 곳을 찾아 한 번씩 자른다. 종은 치는 사이가 붙어 있고 꼬리가 길어 문턱으로 자르면 꼬리가 잘린다 — 종은 "앞 10초 + 꼬리 쪽 10초"로 듣게 하고 자르는 자리는 사람이 정한다.
- **freesound의 미리 듣기로 만들지 않는다**: 계정 없이 닿는 것은 손실 압축 미리 듣기뿐이다. 후보를 고르는 데만 쓰고, 원본은 계정을 가진 사람이 받는다.
- **"AI가 만든 것"**: 이번에 본 곳 가운데 Soundimage는 AI를 쓰지 않는다고 적었고 SoundJay·Sonniss는 AI 학습을 막는다. OGA·freesound·Pixabay의 새 항목은 설명을 읽어 본다 — 생성 도구의 약관이 CC0로 내는 것을 허락하는지 알 수 없으면 뺀다.
- **Content ID**: CC0 녹음도 남의 곡에 섞여 등록되면 영상 플랫폼에서 오신고가 온다(BigSoundBank가 대처 글을 따로 둘 만큼). 출처 주소를 기록해 두면 이의 제기에 쓴다.

## 관련 노트
- [작곡가·음향 담당 없이 게임 소리 넣기](../../guides/game-audio-without-a-composer.md) — 숫자로 거르기·듣기 페이지·변환 스크립트
- [무료 그림·사진 구하는 곳](free-image-sources.md) — 같은 꼴의 그림 쪽 표(PDM과 CC0)
- [소리(quad-snd)](../macroquad/audio.md) — 엔진이 푸는 형식
