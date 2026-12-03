# STRUCTURE · designbogo-sample (v0.1 · 원페이지 · Concrete Archive · 단지별 시공 아카이브)

```
designbogo-sample/
├─ index.html                 단일 파일(CSS · JS 인라인) · lang="ko"
├─ wrangler.toml              name = designbogo-sample → designbogo-sample.lgt3232.workers.dev
├─ .assetsignore              img/ · _old/ · 문서 · _deploy 배포 제외
├─ db-grotesk-v01.woff2       영문(Space Grotesk 300–700 · 라틴만)
├─ db-pretendard-v01.woff2    본문 · 한글(Pretendard 300–700 · 페이지 글자만)
├─ db-logo-v01.webp           사장님 로고 전체(img #3 획 추출 · 투명 · 푸터)
├─ db-logo-text-v01.webp      로고 글자 부분(헤더)
├─ db-hero.webp               히어로(img #17 · 4:3)
├─ db-w01~16.webp             시공 사진(img #45 · 71 · 78 · 82 · 84 · 90 · 93 · 97 · 8 · 53 · 88 · 95 · 96 · 68 · 79 · 13 · 4:3)
├─ og-designbogo.jpg · favicon.png
├─ img/                       원본 99장 + _원문.md + _build/db-mark-v01.webp(파비콘 원본) (배포 제외)
└─ CHANGELOG.md / STRUCTURE.md (레포에 안 올림 · R-38)
```

## 섹션 순서
헤더(+ 모바일 `.snav`) → 히어로 + 세 가지 신념 + 대표 문장 → `#projects`(띠 · 지역 칩 6 · 사례 20) → `#works`(16장 · 2/4열) → `#process`(띠 · 4단계) → `#visit` → 푸터 + 모바일 `.quick`.

## 규칙
- 색: 바탕 #F3F2F0 · 띠 #E7E5E1 · 잉크 #1E1D1B · 우드 #7E5F43(라벨 · 번호 · 선택 칩).
- 영문 Space Grotesk 500 · 한글 제목 Pretendard 700(R-58 범위 안) · `p:not([class])`(R-62/64) · 헤더 불투명(R-61) · 앵커 112/78(R-60) · `.snav`(R-59) · `is-in`(R-57) · R-25 앵커(R-68) · 메뉴 nowrap + clamp 간격 · 899.98(R-70) · 카드 수 열 맞춤(R-69: 사진 16 · 진행 4) · 모서리 2px.
- 지역 칩: `data-f` ↔ 사례 `data-a` · aria-pressed · 「시공 사례 N곳」 aria-live.

## 링크
- 톡톡 talk.naver.com/w4wkup · 전화 010-2882-6161 · 블로그 blog.naver.com/jaesun_p · 인스타 @designbogo.in · 네이버 지도 1362683180
