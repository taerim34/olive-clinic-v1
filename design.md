# 올리브성형외과 디자인 규칙

AI 가 새 섹션·페이지를 만들 때 이 규칙과 기존 클래스를 따릅니다.

## 색
- 바탕 `--bg` #ffffff · 글 `--ink` #333333 · 줄 `--line` #e1e4dc
- 강조(대표색) `--green` #264A31 — 링크 hover · 현재 메뉴 · 버튼

## 글꼴 · 크기
- 한글 `--ko` Pretendard · 영문 제목 `--en` Cormorant Garamond
- 영문 제목 44px · 한글 제목 32px · 소제목 h2 24px / h3 19px · 본문 16px / 15px · 보조 13px

## 모양
- 하위 페이지: `main.nose-page.sub-page` > `section.sv`(상단 띠) > `section.sec` > `.wrap`
- 목록은 줄형(`.board`) 또는 카드형(`.cards`, 3열→2열→1열), 사진 모서리 12px
- 버튼 `.btn .btn-point`(대표색)

## 문장 톤
- 차분하고 친절한 존댓말. «부작용 없이», «100%», «최고의» 같은 표현은 쓰지 않습니다.

## 병원이 칸으로 관리하는 자리 (고치지 마세요)
`data-slot` (banner · notice · event · blog · ba, 글 페이지는 notice-view · event-view · blog-view)
와 그 안의 `data-card` · `data-field` 는 지우거나 옮기지 않습니다. 자리 바깥은 고쳐도 됩니다.

## 메뉴
- 머리말(`<header>`)과 전체 메뉴(`#mnav`)는 모든 페이지가 같은 마크업입니다. 현재 메뉴는 `body.page-파일이름` 으로 CSS 가 표시합니다.
- 메뉴 글은 HTML 에서 고칩니다(스크립트는 열고 닫기만).
