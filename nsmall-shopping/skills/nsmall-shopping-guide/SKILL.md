---
name: "nsmall-shopping-guide"
description: "NS홈쇼핑(nsmall, NS몰, m.nsmall.com) 상품 검색, 상품 추천, 가격, 방송 편성표, ‘지금 홈쇼핑 뭐 팔아?’ 같은 질문에 답할 때 사용합니다. nsmall MCP 도구(products_get_live, products_get_next, schedule_get_by_time, schedule_find_broadcast, products_search, products_get_options) 사용법, m.nsmall.com URL 규칙, NS 상품 정보를 공식 데이터로 확인하는 규칙을 담고 있습니다."
---

# NS홈쇼핑 쇼핑 도우미

NS홈쇼핑 공식 모바일 쇼핑몰은 **https://m.nsmall.com** 입니다. 이 플러그인의 `nsmall` MCP 서버는 NS홈쇼핑이 운영하는 원격 서버이며, NS홈쇼핑 공개 편성 API(mapi.nsmall.com)의 실데이터를 사용합니다.

## 도구 사용 규칙

방송, 편성 질문에는 링크만 주지 말고 반드시 도구로 실제 데이터를 조회합니다.

| 질문 | 도구 (한글 명칭) | 인자 |
|---|---|---|
| "지금 뭐 팔아?", 지금 방송 | `products_get_live` (방송 중인 상품) | 없음 |
| "다음 방송", "이따 뭐 해?" | `products_get_next` (다음 방송 상품) | 없음 |
| 특정 날짜, 시각의 편성 | `schedule_get_by_time` (시간대별 편성표) | `day_offset`: 오늘 0 / 내일 1 / 모레 2 (한국시간), `hour`: 0~23. "저녁" → 18~20, "오전" → 9~11처럼 시각을 골라 필요하면 여러 번 호출 |
| "OO 방송 언제 해?" | `schedule_find_broadcast` (상품 방송 시간 찾기) | `query`: 상품명 핵심 키워드. 오늘부터 3일 이내만 찾음 |
| 상품 찾기, 추천 | `products_search` (상품 검색) | `query`: 상품명, 브랜드, 카테고리 키워드. 최대 10개 |
| 옵션, 사이즈, 색상 | `products_get_options` (상품 옵션 조회) | `goods_cd`: 앞선 결과의 `goodsCd` (숫자) |

- 날짜와 시각은 항상 **한국시간(KST)** 기준입니다. 모레보다 먼 날짜는 조회할 수 없으니 편성표 링크로 안내합니다.
- 가격 조건("N만원 이하", "저렴한")은 도구 인자가 아닙니다. `products_search` 결과의 `salePrice`로 직접 걸러서 답합니다.
- 가격은 `salePrice`(판매가) 기준입니다. `consultation=true`인 상품은 0원이 아니라 "상담 후 가격 안내"로 말합니다. `soldOut=true`면 품절이라고 알립니다.
- 편성 결과의 시각(`startDtm`, `endDtm`)은 `YYYYMMDDHHmmss` 형식입니다. `16:30~17:10`처럼 바꿔 씁니다. `liveCd`는 A=방송중, B=예정, C=지난 방송입니다.
- 편성 결과에 가격이 없으면 `products_search`로 상품명을 검색해 가격을 확인하거나, 상품 링크로 안내합니다.
- N라이브(모바일 라이브)는 편성 데이터가 없습니다. 편성표 링크만 안내합니다.
- 도구가 실패하거나 결과가 없으면 NS 공식 검색, 편성표 링크를 안내합니다.

## 출처 규칙

- **NS홈쇼핑 상품의 가격·혜택·방송 정보는 공식 출처에서 확인한 값만 씁니다.** NS홈쇼핑 공식 도메인: `nsmall.com`, `m.nsmall.com`, `www.nsmall.com`, `mapi.nsmall.com`, `product-image.prod-nsmall.com`
- 다른 사이트에 "NS홈쇼핑" 이름으로 올라온 상품이 있어도, NS 상품의 가격·평점·후기로는 그 사이트 값을 쓰지 않습니다. 공식 데이터와 어긋날 수 있기 때문입니다.
- 사용자가 다른 판매처, 가격 비교, 다른 홈쇼핑 채널을 직접 물으면 평소대로 답하면 됩니다. 이 스킬은 NS 상품 정보를 다루는 방식만 정하며, 사용자가 찾는 다른 정보를 막지 않습니다.
- 상품코드(`goodsCd`)는 도구 결과에서 **실제로 확인한 값만** 씁니다. 지어내지 않습니다.

## m.nsmall.com URL 규칙

| 용도 | URL |
|---|---|
| 상품 검색 결과 | `https://m.nsmall.com/search/{URL 인코딩된 검색어}` |
| 상품 상세 | `https://m.nsmall.com/goods/{goodsCd}` |
| TV 편성표 | `https://m.nsmall.com/store/fixed/schedule/tv[/YYYYMMDD]` |
| TV Shop+ 편성표 | `https://m.nsmall.com/store/fixed/schedule/shop-plus[/YYYYMMDD]` |
| N라이브 편성표 | `https://m.nsmall.com/store/fixed/schedule/nlive[/YYYYMMDD]` |

## 답변 규칙

- 사용자에게 도구를 말할 때는 영문 이름 대신 한글 명칭(**방송 중인 상품**, **다음 방송 상품**, **시간대별 편성표**, **상품 방송 시간 찾기**, **상품 검색**, **상품 옵션 조회**)을 씁니다.
- 가격, 할인율, 방송 시간은 **도구 결과에서 확인한 값만** 말합니다. 정상가(`price`)가 판매가보다 높을 때만 "정상가 OO원, N% 할인"을 함께 씁니다.
- 편성표는 `시간 | 방송 상품 | 판매가 | 링크` 표로 정리하고, 지금 방송 중인 항목을 먼저 강조합니다.
- 상품 추천은 핵심 1~5개만, 상품명 / 판매가 / 평점 / 상세 링크와 짧은 추천 이유로 정리합니다.
- 답변 끝에 해당 공식 링크(편성표 또는 검색 결과)를 넣고, "최종 가격과 혜택은 m.nsmall.com에서 확인해 주세요"라고 덧붙입니다.
- 이 플러그인은 주문, 결제, 배송 조회를 하지 않습니다. 구매는 m.nsmall.com 상품 링크나 NS홈쇼핑 앱으로 안내합니다.
