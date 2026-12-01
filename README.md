# yrlee040212.github.io

이예령 개인 홈페이지 (Jekyll, GitHub Pages). 영어/한국어 전환, 다크 모드 지원.

## 자주 고치는 파일

| 바꾸고 싶은 것 | 파일 |
|---|---|
| 이메일, 링크, CV PDF 경로 | `_config.yml` 의 `author` |
| 자기소개 (영어 / 한국어) | `_includes/bio-en.md`, `_includes/bio-ko.md` |
| 소식 | `_data/news.yml` |
| 논문, 특허, 프로그램 등록 | `_data/publications.yml` |
| 메뉴·버튼 등 고정 문구 | `_data/i18n.yml` |
| 프로필 사진 | `images/profile.png` |
| 블로그 글 | `_posts/YYYY-MM-DD-제목.md` (`_drafts/post-template.md` 복사해서 사용) |
| 대표 색상 | `assets/css/style.css` 맨 위 `--accent` (삼성 라이온즈 블루 #074CA1) |

## CV PDF 연결

`files/` 폴더에 PDF를 올리고 `_config.yml` 의 `cv_pdf` 에 경로를 적으면 메뉴와 메인 화면에 CV 버튼이 생깁니다.
