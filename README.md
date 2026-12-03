# closet-note-data

옷장노트 앱의 **세일 달력**이 읽는 공개 데이터입니다.
패션 쇼핑몰·브랜드의 세일 기간을 공식 발표와 기사에서 모아 둡니다. 매주 한 번 새로 확인해서 고칩니다.

앱은 이 주소를 받아 씁니다:

```
https://raw.githubusercontent.com/Gupuroom/closet-note-data/main/sales.json
```

## sales.json

```jsonc
{
  "version": 1,               // 틀이 바뀌면 올린다. 앱은 1만 읽는다.
  "updatedAt": "2026-12-03",  // 고친 날. 앱은 이 날짜가 더 뒤인 데이터를 쓴다.
  "events": [
    {
      "id": "musinsa-2026-winter",  // 가게-연도-행사, 한 번 정하면 바꾸지 않는다
      "store": "무신사",
      "name": "무진장 26 겨울 블랙프라이데이",
      "start": "2026-11-22",        // YYYY-MM-DD
      "end": "2026-12-02",          // 끝이 없으면 null (재고 소진까지)
      "conf": "press",              // official | press | roundup | expected
      "note": "11월 22일 오후 7시 시작.",  // 선택
      "url": "https://..."          // 선택, 출처 (https만)
    }
  ]
}
```

| conf | 뜻 |
| --- | --- |
| `official` | 브랜드·쇼핑몰 공식 공지, 뉴스룸, 캠페인 페이지 |
| `press` | 날짜를 적은 언론 기사 |
| `roundup` | 여러 세일을 모은 정리 글, 커뮤니티 |
| `expected` | 아직 발표 전. 작년 날짜로 잡은 예상 |

## 고치는 규칙

- 출처가 더 확실한 쪽으로만 바꾼다 (`expected` → `roundup` → `press` → `official`).
- 날짜가 바뀌면 `updatedAt`을 오늘로 올린다. 아무것도 안 바뀌면 커밋하지 않는다.
- 끝난 행사도 지우지 않는다 (작년 기준 예상에 쓴다).
- 틀린 항목이 하나라도 있으면 앱은 그 항목만 버리고 나머지를 쓴다.
