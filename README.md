# 자격잇다 홈 화면 입구 페이지

이 폴더의 파일을 GitHub Pages에 올리면, 그 주소를 휴대폰 홈 화면에 추가했을 때 **자격잇다** 이름과 로고가 뜹니다.

앱 자체는 지금처럼 Streamlit 주소에서 열립니다.

- 앱 주소: https://jagyeokitda2-bevu6yug9ddizsownqg5ml.streamlit.app/
- 이 입구 페이지 주소(저장소 이름을 `jagyeokitda`로 만들었을 때): https://sjm-7086.github.io/jagyeokitda/

비밀키나 데이터베이스 주소는 이 파일들에 넣지 마세요.

## 올리는 방법

1. [GitHub](https://github.com)에 로그인합니다.
2. 오른쪽 위 **+** 를 누른 다음 **New repository** 를 고릅니다. (한글 화면이면 **새 저장소**)
3. Repository name 에 `jagyeokitda` 를 입력합니다.
4. **Public**(공개) 을 고릅니다. 무료 계정에서 GitHub Pages를 쓰려면 저장소가 공개여야 합니다.
5. **Add a README file** 같은 항목은 체크하지 않습니다. 빈 저장소로 만듭니다.
6. **Create repository** 를 누릅니다.
7. 빈 저장소 안내 화면에서 **uploading an existing file** 링크를 누릅니다. (위쪽 **Add file** 버튼이 안 보일 수 있습니다.)
8. 이 압축 파일을 풀어 나온 파일들을 모두 끌어다 놓습니다. `index.html`, `manifest.webmanifest`, `sw.js`, 아이콘 파일들, `logo.svg`, `README.md` 가 저장소 **맨 위(루트)** 에 있어야 합니다. 안쪽 폴더 채로 올리지 마세요.
9. 아래쪽 Commit 칸에 짧은 설명을 적고 커밋(Commit changes)을 누릅니다.
10. 위쪽 탭에서 **Settings** 를 엽니다.
11. 왼쪽 메뉴에서 **Pages** 를 누릅니다.
12. Build and deployment 의 Source 에서 **Deploy from a branch** 를 고릅니다.
13. Branch 는 **main**, 폴더는 **/ (root)** 로 두고 **Save** 를 누릅니다.
14. 1–2분 정도 기다립니다. 같은 Pages 화면에 공개 주소가 나타납니다. 주소는 `https://sjm-7086.github.io/jagyeokitda/` 형태입니다.

## 홈 화면에 추가하는 방법 (Android Chrome)

1. 휴대폰 **Chrome** 으로 `https://sjm-7086.github.io/jagyeokitda/` 를 엽니다. (다른 브라우저에서는 메뉴 이름이 다를 수 있습니다.)
2. 예전에 넣어 둔 Streamlit 아이콘이 있으면, 홈 화면에서 그 아이콘을 길게 눌러 지웁니다.
3. Chrome 오른쪽 위 메뉴(점 세 개)를 연 다음 **홈 화면에 추가** 를 누릅니다. 기기에 따라 **앱 설치** 로 보일 수도 있습니다.
4. 이름을 **자격잇다** 로 확인한 뒤 추가합니다.

## 알아 두면 좋은 점


- 홈 화면 아이콘을 누르면 먼저 이 입구 페이지가 열린 뒤, 바로 앱(Streamlit)으로 이동합니다.
- 앱이 열릴 때 주소 창이 잠깐 보이거나, 주소가 `streamlit.app` 으로 보일 수 있습니다. 앱 서버가 Streamlit 주소에 있기 때문입니다.
- 아이콘을 바꿨는데도 예전 그림이 보이면, 휴대폰이 옛 아이콘을 기억하고 있을 수 있습니다. 홈 화면 아이콘을 지운 다음, Chrome에서 페이지를 새로고침하고 다시 추가해 보세요.
- 저장소 이름을 `jagyeokitda` 가 아닌 다른 이름으로 만들면, 주소의 마지막 부분만 그 이름으로 바꾸면 됩니다.
