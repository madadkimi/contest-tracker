# 응모·공모전 대시보드

무료 이벤트, 무료 퀴즈, 상금 공모전의 응모 기록을 모아 보는 공개 대시보드입니다.

- `index.html` — GitHub Pages 진입 페이지 (반응형, 카드/표 보기, 상태 필터, 검색)
- `data.json` — 기록 데이터. 이 파일만 갱신하면 화면이 바로 반영됩니다.

## data.json 형식

```json
{
  "updated_at": "2026-11-30T03:13:00+09:00",
  "entries": [
    {
      "id": "evt-20261130-healing1375",
      "type": "무료 이벤트 | 무료 퀴즈 | 상금 공모전",
      "title": "이벤트·공모전 이름",
      "url": "공식 URL",
      "applied_at": "YYYY-MM-DD 또는 null",
      "deadline": "YYYY-MM-DD 또는 YYYY-MM-DD HH:MM",
      "status": "진행 상태",
      "result": "발표 대기 | 미제출 | 당첨 | 낙첨 등",
      "note": "짧은 메모"
    }
  ]
}
```

상태 분류는 `status`·`result`·`applied_at` 값에서 자동으로 계산됩니다.
`result`에 `당첨`/`낙첨` 계열 단어가 있으면 그대로 분류되고, `applied_at`이 있으면
`응모 완료`, 없으면 `진행·대기`로 표시됩니다.

## 개인정보

공개 페이지이므로 연락처, 이메일, 생년월일, 주소 등 개인정보는 넣지 않습니다.
