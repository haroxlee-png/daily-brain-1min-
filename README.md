# 하루 1분 두뇌 훈련

소중한 분께 건네는 하루 1분 두뇌 선물. 매트 블랙 카드 UI와 블랙홀 인트로, 그리고 1분이면 끝나는 세 가지 훈련.

## 훈련 3종

| 훈련 | 내용 | 핵심 기록 |
| --- | --- | --- |
| 순서 기억 (Sequence) | 반짝이는 칸의 순서를 그대로 누르기. 3×3 → 레벨 4부터 4×4 | 완료 레벨 · 소요 시간 · 정확도 |
| 카드 짝 맞추기 (Memory Match) | 4×4 카드 8쌍 뒤집기 (미니멀 SVG 심볼) | 소요 시간 · 이동 횟수 · 정확도 |
| 1→25 빠른 터치 (Schulte) | 5×5에 흩어진 1~25를 순서대로 최단 시간 터치 | 소요 시간 · 오터치 · 정확도 |

결과 화면: 등급(매우 우수·우수·양호·보통·분발), 핵심 기록 3개, 추정 두뇌 반응 나이, 지인에게 내 점수로 도전장 보내기(`navigator.share` → 클립보드 복사 폴백), 다시 하기 / 메뉴로.

인트로 하단 **이번 달 30일 훈련 도장판**: 그날 1판 이상 끝내면 골드 체크. 기록은 이 기기(localStorage)에만 남습니다.

## 파일 구성

- `index.html` — 앱 전체 (HTML/CSS/JS 단일 파일, 외부 라이브러리 없음)
- `manifest.json` — PWA 설정 (`display: standalone`, 세로 고정)
- `sw.js` — 서비스 워커, **네트워크 우선(network-first)** / 오프라인 시 캐시
- `icon-192.png`, `icon-512.png` — 홈 화면 아이콘
- `share-cover.png` — 공유 썸네일 1200×630 (`og:image`)

## 로컬에서 확인

```bash
cd daily-brain-1min
python3 -m http.server 8000
# http://localhost:8000
```

## GitHub Pages 배포

1. <https://github.com/new> 에서 저장소 이름 `daily-brain-1min`, **Public** 으로 생성
2. 이 폴더에서 push

```bash
git remote add origin https://github.com/haroxlee-png/daily-brain-1min.git
git push -u origin main
```

3. 저장소 `Settings → Pages → Branch: main → Save` (저장소에 파일이 먼저 있어야 Pages 설정이 열립니다)
4. 주소: <https://haroxlee-png.github.io/daily-brain-1min/>

## 공유 · 설치

- 카톡 공유: 결과 화면의 **내 점수로 도전장 보내기** (점수·추정 나이·링크가 담긴 문구가 공유되거나 복사됨)
- 홈 화면 추가
  - Android Chrome: 메뉴 → **설치 및 바로가기 만들기**
  - iPhone Safari: 공유 → **홈 화면에 추가**
- 수정 후에는 홈 화면 앱을 아래로 당겨 새로고침해야 최신 반영됩니다. `sw.js`는 네트워크 우선이라 캐시가 꼬이지 않습니다.

## 메모

- 공유 썸네일 파일명은 `share-cover.png`입니다. (`og-cover.png` 사용 금지)
- 등급과 두뇌 반응 나이는 기록을 바탕으로 계산한 참고 추정치입니다.
- 소리는 Web Audio API로 만든 유리잔·피아노 계열 톤이며, 첫 터치에 오디오 잠금이 풀립니다.
- `word-break: keep-all` + `text-wrap: balance`로 한두 글자 외톨이 줄바꿈을 막았습니다.
