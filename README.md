# anagram-chronicle-img

[아나그램 크로니클](https://github.com/polos0117/anagram-chronicle)의 그림 저장소. 설정 · 규칙 · 등록부는 그쪽에 있고, 여기에는 그림과 그림마다의 기록만 둔다.

## 폴더
- `img/` — 그림(WebP). `img/thumb/` — 작은 그림.
- `records/<인물 열쇠>/` — 그림마다의 기록(JSON: 지시문 · 화풍 · 고른 설계 · 그린 날).

## 이름
`<인물 열쇠>_<세계>_<화풍>_<컷>.webp`
- **인물 열쇠** — 판타지 이름의 소문자(`gwin` · `shien` · `arsiyan` …). 설정 표 `data/characters.json` 의 `id`.
- **세계** — `fantasy` · `mecha`.
- **화풍** — 화풍 열쇠. 화풍은 하나(한국형 글로시 게임 일러스트 + 피부 광택)고 그림 모델 판에 따라 열쇠가 둘: `kr_game_gloss`(2.6 — 기본) · `kr_game_gloss_25`(2.5).
- **컷** — `main`(대표) · `ability`(능력) · `ultimate`(궁극기) · `casual1` …(일상컷 — 따로 여러 장).

인물 한 명 · 세계마다 대표 · 능력 · 궁극기 세 장. 두 세계의 외형은 다른 사람으로 그린다. 자세한 것은 설정 저장소 `docs/RULES.md` 7절.

## 지키는 것
- 이미 올린 그림을 덮지 않는다. 바꿀 때는 바꾼 까닭과 앞 그림의 sha256 을 `records/replacement.json` 에 남긴다.
- 시험으로 그린 그림(화풍 시험 · 확인용)은 올리지 않는다.
- 비상업 팬작업.
