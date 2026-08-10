---
title: SCHEMA
status: active
---

# SCHEMA — 디렉토리 및 메타데이터 규칙 (계약서)

이 문서는 각 폴더에 무엇을 넣고, 어떤 frontmatter를 요구하는지 정의합니다.
규칙을 바꿀 때는 이 파일을 먼저 수정하고, `log.md`에 이유를 남기세요.

## 토픽 확장 규칙

폴더는 토픽(부동산/주식/재테크/금융규제 등)별로 나누지 않습니다. 대신 **모든 canonical 문서에 `topic` 필드를 필수로 넣습니다.**
새 토픽을 열려면 `docs/topics.md`에 섹션을 추가하고 status를 `active`로 바꾸는 것만으로 충분합니다 — 폴더 구조 변경이나 마이그레이션이 필요 없습니다.
여러 토픽에 걸치는 개념은 주 토픽 하나(대개 `매크로`)를 지정하고, 각 하위 토픽 문서에서 `[[wikilink]]`로 연결하세요.

## 계층 구조

```
raw/          증거층 — 원본, 불변, 수정 금지
entities/     정준 지식 — 사람/기관/정책/상품
concepts/     정준 지식 — 개념/이론/지표
comparisons/  정준 지식 — 서로 다른 의견·해석의 비교
queries/      정준 지식 — 내가 던진 질문과 "내 판단"
docs/         메타 문서 — 스코프, 워크플로우 설명
_archive/     폐기 — 완전히 대체된 canonical 페이지
```

## raw/ — 원본 증거

- 하위 폴더: `articles/`(기사), `papers/files/`(논문·리포트 PDF/원문), `transcripts/`(영상·음성 스크립트), `web/`(웹 캡처), `youtube/`(유튜브 메타데이터)
- **저장 후 본문 수정 금지.** 오탈자 발견해도 고치지 않고 메모만 추가.
- 필수 frontmatter:

```yaml
---
title: 원문 제목
topic: 부동산  # docs/topics.md 에 등록된 토픽 중 하나
source_url: https://...
source_type: article | paper | transcript | web | youtube
author: 저자/매체
published_date: 2026-01-15
captured_date: 2026-08-10
stance: neutral | bullish | bearish | pro-regulation | anti-regulation  # 이 소스의 논조/입장
sha256: (원문 텍스트 해시, 선택)
tags: [DSR, 대출규제]
---
```

## entities/ concepts/ — 정준 지식 (단일 개념)

승격 조건: **2개 이상의 raw 소스에서 반복 등장하거나, 스코프의 핵심 개념일 때만 생성.**

```yaml
---
title: 스트레스 DSR
type: concept  # 또는 entity
topic: 부동산  # 여러 토픽에 걸치면 매크로 등 주 토픽 하나만 지정
status: active
sources:
  - raw/papers/files/2026-01-15-boK-report.md
  - raw/articles/2026-02-01-chosun-dsr.md
related: [[DSR]], [[LTV]], [[가계부채]]
---
```

본문 구조 권장: 정의 → 왜 등장했나(배경) → 이해관계자별 입장 차이 → 관련 링크.

## comparisons/ — 의견 비교 (이 프로젝트의 핵심 폴더)

승격 조건: 같은 사안에 대해 **서로 다른 소스가 다른 결론**을 낼 때.

```yaml
---
title: 스트레스 DSR 확대가 집값에 미치는 영향 — 두 가지 시선
type: comparison
topic: 부동산
status: active
sources:
  - raw/articles/2026-...
  - raw/youtube/2026-...
positions:
  - label: 하락론
    holders: [기관/인물]
  - label: 완만한 조정론
    holders: [기관/인물]
related: [[스트레스 DSR]], [[가계부채]]
---
```

본문 구조: 입장 A 요약(근거·전제) → 입장 B 요약(근거·전제) → 두 입장이 갈리는 지점(전제가 다른가, 데이터가 다른가) → **나의 판단은 아직 여기 쓰지 않음** (→ queries/로).

## queries/ — 내가 던진 질문과 내 판단 ("나만의 시선"이 기록되는 곳)

```yaml
---
title: "그래서 지금 무주택자는 지금 사도 되는가?"
type: query
topic: 부동산
status: open | tentative | resolved
sources:
  - comparisons/스트레스-DSR-집값-영향.md
related: [[스트레스 DSR 확대가 집값에 미치는 영향 — 두 가지 시선]]
---
```

본문 구조: 질문 → 관련 comparisons/concepts 링크 → **내 현재 판단(tentative여도 반드시 기록)** → 이 판단을 바꿀 수 있는 조건(무엇을 보면 생각을 바꿀지).

## 공통 규칙

1. **토픽 필수**: 모든 canonical 문서와 raw 소스는 `topic` 필드를 가져야 하며, 그 값은 `docs/topics.md`에 등록된 토픽이어야 함.
2. **연결성**: 활성 canonical 페이지(entities/concepts/comparisons/queries)는 반드시 다른 canonical 페이지 2개 이상과 `[[wikilink]]`로 연결.
3. **출처 필수**: `sources`에는 실제 `raw/` 경로만. 추측이나 "일반적으로 알려진" 식의 무출처 서술 금지.
4. **원자적 변경**: canonical 페이지를 만들거나 상태를 바꾸면 `index.md`와 `log.md`를 같은 커밋에서 함께 갱신.
5. **아카이빙**: 완전히 대체된 페이지는 `_archive/`로 이동하고, 그 페이지를 링크하던 다른 페이지의 링크를 수정.
