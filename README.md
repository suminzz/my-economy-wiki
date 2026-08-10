# 나만의 경제 Wiki (PKM)

[ains-lab/2nd-brain-template](https://github.com/ains-lab/2nd-brain-template)의 4계층 구조(증거층 → 정준 지식층 → 발견층 → 인간 결정층)를 기반으로,
경제(부동산/주식/재테크/금융규제) 주제에 대해 여러 의견을 수집·비교하여 "나만의 시선"을 만드는 개인 위키입니다.

현재는 **부동산**만 활성 토픽입니다. 폴더는 토픽별로 나누지 않고, 모든 문서에 `topic` 필드를 태깅하는 방식으로
주식/재테크/금융규제를 나중에 구조 변경 없이 추가할 수 있게 설계했습니다. [docs/topics.md](docs/topics.md) 참고.

## 시작하기
1. [docs/topics.md](docs/topics.md)에서 부동산 토픽의 스코프를 확정하세요 (다른 토픽은 나중에 여기에 추가).
2. [SCHEMA.md](SCHEMA.md)에서 각 폴더의 규칙과 frontmatter 형식(특히 `topic` 필드)을 확인하세요.
3. 새 소스는 `inbox/`에 넣고, 정리 후 `raw/` 하위 폴더로 옮기세요.
4. 2개 이상 소스에서 반복되는 개념은 `concepts/` 또는 `entities/`로 승격하세요.
5. 의견이 갈리는 사안은 `comparisons/`에, 내 판단은 `queries/`에 기록하세요.
6. 변경할 때마다 `index.md`와 `log.md`를 함께 갱신하세요.

## 폴더 구조
```
inbox/              분류 전 임시 입력
raw/                원본 증거 (수정 금지)
  articles/         기사
  papers/files/     논문·리포트
  transcripts/      영상/음성 스크립트
  web/              웹 캡처
  youtube/          유튜브 메타데이터
entities/           인물·기관·정책 등 정준 지식
concepts/           개념·지표 등 정준 지식
comparisons/        서로 다른 의견 비교
queries/            내 질문과 판단 ("나만의 시선")
docs/               스코프, 워크플로우 문서
_archive/           폐기된 정준 지식
```
