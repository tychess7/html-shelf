# HTML Shelf

[내 문서함 열기](https://tychess7.github.io/html-shelf/)　·　[문서 추가](https://tychess7.github.io/html-shelf/tools/prepare.html)　·　[GitHub 업로드](https://github.com/tychess7/html-shelf/upload/gh-pages/docs)

제목과 설명으로 HTML을 검색하고, 카드를 눌러 브라우저에서 바로 읽을 수 있습니다. 책갈피는 현재 브라우저에 저장됩니다.

## 문서 추가

1. **문서 추가**에서 UTF-8 HTML을 선택하고 제목, 한 줄 설명, 분류를 입력합니다.
2. 등록용 사본을 다운로드하고 **GitHub 업로드 화면 열기**를 눌러 `docs`에 올립니다.
3. **Commit changes**로 저장합니다. Pages 배포가 끝나면 문서함을 새로고침합니다.

원하는 제목과 설명이 이미 있는 문서는 그대로 올려도 됩니다. 여러 페이지를 묶은 문서는 `docs/폴더명/index.html`을 첫 화면으로 정하고 폴더 구조를 유지하세요. 파일명 첫 글자에는 점이나 밑줄을 쓰지 마세요.

## 공개 범위

모든 파일과 커밋 기록이 공개됩니다. 개인정보, 인증 정보, 업무상 기밀은 넣지 마세요. HTML 안의 스크립트가 실행될 수 있으므로 신뢰하는 문서만 올리세요.

## 게시 설정

GitHub **Settings → Pages**에서 **Deploy from a branch**, **gh-pages**, **/ (root)**를 선택합니다. Jekyll이 `catalog.json`에 목록을 생성합니다. 이 목록을 읽을 수 없으면 공개 GitHub API에서 파일 목록을 확인합니다. 제목은 `title`, 나머지 정보는 `description`, `archive-category`, `archive-date` 메타 태그로 읽습니다.
