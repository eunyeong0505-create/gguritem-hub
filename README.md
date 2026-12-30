# 꾸르템 GGUR.ITEM — 링크 허브

인스타그램 `@ggur.item` 프로필에 연결하는 꾸르템 편집샵 링크 허브입니다.

- 라이브 주소: https://eunyeong0505-create.github.io/gguritem-hub/
- 구성: `index.html` + `assets/`(상품 사진) · Pretendard · Cormorant Garamond 웹폰트 CDN 외 외부 의존성 없음

## 수정할 때

- **협업 문의 이메일** — `index.html` 의 `const INQUIRY_EMAIL = "..."` 값
- **상품 · 제휴 링크** — `index.html` 의 `PRODUCTS` 배열에서 각 항목의 `url` 에 제휴 링크를 넣으면 카드가 링크로 동작합니다. 비워 두면 "링크 연결 예정"으로 표시됩니다.
- **제휴 대가성 문구** — 지금은 쿠팡 파트너스 · 네이버 쇼핑 커넥트 2줄만 표시합니다. 올리브영 쇼핑 큐레이터는 승인 후 고지 한 줄 · 탭 · 카드를 되살립니다(HTML 안에 주석으로 자리 표시).

## 배포

`main` 브랜치에 push하면 GitHub Pages가 자동으로 반영합니다. (Settings → Pages: Deploy from a branch, `main` / `/`)
