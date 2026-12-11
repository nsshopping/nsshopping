---
description: "NS홈쇼핑 방송 편성표를 조회합니다 (예: /nsmall-shopping:schedule 내일 저녁)"
argument-hint: "[지금|다음|오늘|내일|모레] [시각 예: 저녁 8시]"
---

NS홈쇼핑 방송 편성표를 조회해 주세요. 사용자 조건: $ARGUMENTS

- `nsmall-shopping-guide` 스킬의 규칙을 따르세요.
- 조건이 비어 있거나 "지금"이면 `products_get_live`로 지금 방송 중인 상품을 먼저 보여주고, `products_get_next`로 다음 방송도 알려 주세요.
- "다음"이면 `products_get_next`를 사용하세요.
- 날짜나 시각이 있으면 `schedule_get_by_time`을 사용하세요. 오늘 0 / 내일 1 / 모레 2를 `day_offset`에, 0~23시를 `hour`에 넣습니다. "저녁"처럼 범위면 18, 19, 20시를 차례로 조회하세요.
- 모레보다 먼 날짜는 조회할 수 없으니 공식 편성표 링크로 안내하세요.
- 결과는 시간 / 방송 상품 / 판매가 / 링크를 표로 정리하고, 마지막에 공식 편성표 링크를 넣으세요.
