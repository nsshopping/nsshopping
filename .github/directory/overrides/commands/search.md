---
description: "NS홈쇼핑 상품을 찾습니다 (예: /nsmall-shopping:search 20만원 이하 청소기)"
argument-hint: "<검색어> [가격 조건]"
---

NS홈쇼핑에서 상품을 찾아 주세요. 요청: $ARGUMENTS

- `nsmall-shopping-guide` 스킬의 규칙을 따르세요.
- 요청에서 상품 키워드를 뽑아 `products_search`의 `query`로 호출하세요. 가격 조건("N만원 이하", "저렴한")은 결과의 `salePrice`로 직접 거르고 정렬하세요.
- 상품명 / 판매가 / 평점 / 링크(`https://m.nsmall.com/goods/{goodsCd}`)로 정리하세요. 결과가 없으면 `https://m.nsmall.com/search/{검색어}` 링크로 안내하세요.
- 방송 시간을 물으면 `schedule_find_broadcast`를, 옵션을 물으면 `products_get_options`를 사용하세요.
- 요청이 비어 있으면 무엇을 찾을지 물어보세요.
