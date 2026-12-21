# 비트코인 매크로 노트

매일 아침 비트코인 시세와 수급, 유동성·신용 지표를 정리하는 개인 기록 사이트입니다.

- 주소: https://khs9438-lgtm.github.io
- 구조: 정적 HTML + CSS (프레임워크 없음), GitHub Pages로 배포
- 글: `posts/YYYY-MM-DD.html`, 홈 `index.html`의 목록과 함께 갱신

## 파일

| 파일 | 역할 |
|---|---|
| `index.html` | 홈. 최근 글 카드와 날짜별 전체 글 목록 |
| `posts/2026-12-17.html` | 첫 글 (2026-12-17 모닝 브리핑) |
| `posts/2026-12-22.html` | 2026-12-22 통합 분석 (미국채 금리·IBIT 공매도·12/25 옵션 만기) |
| `style.css` | 공통 스타일. 다크/라이트 모드, 모바일 대응 |
| `theme.js` | 테마 전환 버튼 |
| `feed.xml`, `sitemap.xml`, `robots.txt` | RSS, 사이트맵, 크롤러 규칙 |

## 새 글 추가 순서

1. `posts/YYYY-MM-DD.html`을 이전 글 복사해서 작성 (제목·`<meta name="description">`·canonical·JSON-LD의 날짜/URL 갱신)
2. `index.html`의 `LATEST:CARD` 사이 카드를 새 글로 교체, 이전 글은 `ARCHIVE:ITEMS-START` 바로 아래로
3. `sitemap.xml`·`feed.xml`에 새 URL 추가
4. 커밋 후 push (Pages가 1분 안에 반영)

지표 해석이며 매매 권유가 아닙니다.
