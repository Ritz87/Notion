# Notion 위젯

노션 페이지에 임베드해서 쓰는 **D-day 카운트다운 위젯**입니다. 빌드 과정 없이 HTML 파일 하나로 동작하고, GitHub Pages로 서빙됩니다.

## 주소

| 용도 | URL |
| --- | --- |
| 루트 | <https://ritz87.github.io/Notion/> |
| 노션 임베드용 (기존 주소 유지) | <https://ritz87.github.io/Notion/D-day%20widget.html> |

`index.html`과 `D-day widget.html`은 **같은 위젯**입니다. 루트 주소로 들어와도 위젯이 바로 뜨도록 `index.html`을 두었고, 노션에 이미 넣어 둔 임베드는 `D-day widget.html` 주소를 그대로 씁니다.
→ 한쪽을 고치면 다른 쪽도 똑같이 갱신하세요.

## 노션에 넣기

1. 노션에서 `/embed` 블록을 만듭니다.
2. `https://ritz87.github.io/Notion/D-day%20widget.html` 을 붙여넣습니다.
3. 블록 폭은 컬럼 폭에 맞춰 두면 됩니다. 위젯이 컬럼 폭에 맞춰 글자와 여백을 줄이므로 좁은 칸에서도 잘리지 않습니다.

노션 라이트/다크 모드를 자동으로 따라가고, 배경은 투명이라 노션 페이지 배경이 그대로 비칩니다.

> 노션 앱 다크 모드와 운영체제 설정이 다르면 노션 화면과 위젯 톤이 어긋날 수 있습니다. 그럴 때는 임베드 주소에 `&theme=dark`(또는 `theme=light`)를 붙여 고정하세요.

> 수정한 내용은 GitHub Pages 빌드(보통 1분 안팎) 뒤에 반영되고, 브라우저 캐시 때문에 최대 10분 정도 예전 화면이 보일 수 있습니다. 임베드 주소 끝에 `&v=2` 처럼 임의의 값을 붙여 새로고침하면 바로 확인됩니다.

## URL 파라미터

| 파라미터 | 값 | 설명 |
| --- | --- | --- |
| `date` | `YYYY-MM-DD` 또는 `YYYY-MM-DDTHH:MM:SS` | 목표 시각(한국 시간 기준, 브라우저 로컬 시간). 생략하면 **다가오는 1월 1일 00:00:00** 을 자동 계산합니다. |
| `label` | 임의의 글자 | 위젯 위쪽 제목. 생략하면 `2027 NEW YEAR` 처럼 새해 라벨, 새해가 아니면 날짜(`2026.12.25`)를 보여 줍니다. |
| `theme` | `light` \| `dark` | 테마를 강제합니다. 생략하면 브라우저·노션의 다크 모드 설정을 따릅니다. |

`date` · `label` 값은 URL 인코딩이 필요합니다. 한글 라벨은 예를 들어 `원스` → `%EC%9B%90%EC%8A%A4` 입니다.

## 예시

- 크리스마스까지: `https://ritz87.github.io/Notion/?date=2026-12-25&label=Christmas`
- 예약 오픈 시각, 다크 고정: `https://ritz87.github.io/Notion/?date=2027-01-24T18:00:00&label=%EC%9B%90%EC%8A%A4&theme=dark`
- 노션 임베드에 파라미터 붙이기: `https://ritz87.github.io/Notion/D-day%20widget.html?date=2027-01-01&label=NEW%20YEAR`

## 표시 규칙

- 목표가 남아 있으면 `DAYS / HOURS / MINUTES / SECONDS` 카운트다운 (1초마다 갱신)
- 목표 당일이면 제목 옆에 `D-DAY` 배지
- 목표가 지나면 음수 대신 `+3 DAYS` 처럼 **경과** 표시로 바뀌고, 강조색이 빠집니다
- `date` 형식이 잘못되면 다음 새해로 표시하고 위젯 아래에 안내 문구를 띄웁니다

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 루트 주소(`/`)가 404가 되지 않도록 둔 사본 |
| `D-day widget.html` | 노션 임베드용 본체 (파일명 변경 금지 — 임베드 주소가 깨집니다) |
| `README.md` | 이 문서 |
