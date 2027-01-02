# 매일 한복 · EVERYDAY HANBOK

일상에서 입는 한국, 매일 한복. 솔피(SOLPI)의 개인 큐레이션 생활한복 아카이브.

- 라이브 사이트: https://solpi-maeilhanbok.github.io/
- 저장소 주소가 곧 사이트 주소인 GitHub Pages 사용자 사이트(`<계정>.github.io`)입니다. `main` 브랜치 루트를 그대로 배포하며, 별도 빌드(Jekyll 등)는 쓰지 않습니다(`.nojekyll`).

## 구성

- `index.html` — 페이지 본체 (KR/EN 토글, 브랜드 카드 10곳, 룩북 6장 + 라이트박스)
- `assets/` — 워터컬러 일러스트 6장(`acc` `dress` `jeogori` `knot` `outer` `skirt`), 룩북 사진 6장(`assets/looks/look-01~06.jpg`), 필기체 폰트(`caveat-latin.woff`)

## Google Sheet 연동

페이지는 구글 시트 `매일 한복 아카이브 데이터`의 `BRANDS`·`LOOKS` 탭을 gviz CSV(`tqx=out:csv`)로 실시간 읽어 표시합니다.

- Sheet ID: `1NPxzYlrhndTzAMzi22dCEe2RRl9yU70qtv9UBxJi4cQ`
- 시트 공유: 링크가 있는 모든 사용자 보기(reader)
- HTML 안의 `const SHEET_ID = "..."` 값이 위 시트를 가리키고, 시트를 고치면 페이지에도 그대로 반영됩니다. 시트를 못 읽으면 HTML에 내장된 기본 목록을 보여 줍니다.
- 룩북 사진은 시트 `LOOKS` 탭의 `img` 값(예: `assets/looks/look-01.jpg`)으로 연결됩니다.

## 문의·운영

문의: 솔피(SOLPI) · 인스타그램 [@petal.blade_](https://instagram.com/petal.blade_)
