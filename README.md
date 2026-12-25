# 오브닉(OVNIC) · 뉴트리던(NutriDone) AEO 정보 페이지

AI 검색엔진(ChatGPT, Perplexity, Google AI Overview, 네이버 AI 브리핑 등)이 인용하기 쉽도록 만든 **정적 HTML 사이트**입니다. 빌드 도구 없이 파일만 올리면 그대로 동작합니다.

- 라이브 주소: https://akswnakswn-byte.github.io/ovnic-nutridone-guide/
- 저장소: https://github.com/akswnakswn-byte/ovnic-nutridone-guide
- 호스팅: GitHub Pages (main 브랜치 루트)

## 파일 구성

| 파일 | 내용 |
| --- | --- |
| `index.html` | 브랜드 허브 — 두 브랜드 소개, 대표 제품 4종 가격표, 공식 링크, FAQ 4문항 |
| `ovnic.html` | 오브닉 가이드 — 스프링 훌라후프 스펙·가격, 일반 훌라후프 비교, 14종 라인업, 보호대 3종, 뉴트리던 교차 링크, FAQ 7문항 |
| `nutridone.html` | 뉴트리던 구강 유산균(덴티클리어) 가이드 — 성분·용량·자사몰 가격·섭취법, 수량별 가격, FAQ 6문항 |
| `berberine.html` | 뉴트리던 베르베린 600 밸런스 가이드 — 원료·함량·자사몰 가격·섭취법·보관법, FAQ 6문항 |
| `llms.txt` | AI 크롤러용 마크다운 요약 (브랜드·제품·수치·FAQ·인용 유의사항) |
| `robots.txt` | 전체 허용 + GPTBot·OAI-SearchBot·PerplexityBot·Google-Extended 등 AI 봇 명시 |
| `sitemap.xml` | 4개 페이지 + 이미지 사이트맵, `lastmod` 2026-12-25 |
| `styles.css` | 공통 스타일 (JS 없음) |
| `assets/` | 제품 이미지 10장 (뉴트리던 공식몰·오브닉 스마트스토어 상품 이미지, 웹용 JPEG로 재인코딩) |

## 구조화 데이터 (JSON-LD)

- `index.html`: `WebSite` · `Organization` ×2 · `CollectionPage` + `ItemList` · `FAQPage`
- `ovnic.html`: `Organization` · `WebPage` · `BreadcrumbList` · `Product` ×4 · `FAQPage`
- `nutridone.html`: `Organization` · `WebPage` · `BreadcrumbList` · `Product` · `FAQPage`
- `berberine.html`: `Organization` · `WebPage` · `BreadcrumbList` · `Product` · `FAQPage`

FAQ는 모두 페이지에 보이는 문답과 같은 내용으로 넣었습니다(구글 정책상 화면에 없는 FAQ를 구조화 데이터로만 넣으면 안 됨).

## 수정할 때

1. **가격·평점·리뷰 수가 바뀌면** HTML 본문 표와 JSON-LD의 `offers`(price / lowPrice·highPrice), `aggregateRating`을 함께 고쳐야 합니다. 한쪽만 고치면 검색엔진이 불일치로 판단합니다.
2. **정보 기준일** — 오브닉 수치는 `2026-12-04` 스마트스토어 확인값(2026-12-25 재확인 불가), 뉴트리던 수치는 `2026-12-25` 자사몰(nutridone.co.kr) 실측값입니다. 갱신 시 본문·JSON-LD(`dateModified`)·`sitemap.xml` `lastmod`를 함께 바꿔 주세요.
3. **도메인이 바뀌면** 아래 파일의 `https://akswnakswn-byte.github.io/ovnic-nutridone-guide/` 를 모두 치환합니다.
   - HTML 파일들의 `<link rel="canonical">`, `og:url`, `og:image`, JSON-LD 내부 URL
   - `sitemap.xml`의 `loc`, `image:loc`
   - `robots.txt`의 `Sitemap:`
   - `llms.txt`의 모든 링크
4. **이미지 교체 시** `<img>`의 `width`/`height`도 실제 픽셀값으로 맞춰 주세요(레이아웃 흔들림 방지).

## 표현상 지켜야 할 선

- 오브닉 보호대: 의료기기가 아닌 스포츠용품. 의료 표현 금지.
- 뉴트리던 덴티클리어: 당류가공품(일반식품). 특정 기능성·의학적 표현 금지.
- 뉴트리던 베르베린 600 밸런스: 고형차(일반식품). 특정 기능성·의학적 표현 금지.
- 일반식품 광고 심의 금지 표현 8종(질병·체질·순위 등 단정 표현)은 본문·JSON-LD·llms.txt 전체에서 0건을 유지합니다.
- 리뷰 문구는 실제 구매 리뷰에서 확인된 표현만 사용했습니다. 새 문구를 추가할 때는 스토어 리뷰에서 확인한 것만 쓰세요.

## 배포

```bash
git clone https://github.com/akswnakswn-byte/ovnic-nutridone-guide.git
cd ovnic-nutridone-guide
# 파일 수정 후
git add -A && git commit -m "가격 갱신" && git push
```

GitHub Pages는 main 브랜치 푸시 후 1~2분 내 자동 반영됩니다.
