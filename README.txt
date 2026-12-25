밤의 대장간 - 내 웹사이트(GitHub Pages)로 옮기기

이 폴더에는 세 개의 파일이 있어요.
- index.html : 게임 전체
- config.js  : 카카오 JavaScript 키와 게임 주소를 넣는 파일
- thumb.png  : 링크 미리보기 그림

1. 게임 올리기 (GitHub Pages)
 1) github.com에서 가입하고 로그인해요.
 2) 오른쪽 위 + 버튼 > New repository를 누르고, 이름은 night-forge, 공개(Public)로 만들어요.
 3) 새 저장소 화면에서 "uploading an existing file"을 눌러 세 파일을 끌어다 놓고 Commit changes를 눌러요.
 4) 저장소의 Settings > Pages에서 Branch를 main, 폴더를 / (root)로 고르고 Save를 눌러요.
 5) 1~2분 뒤 https://내아이디.github.io/night-forge/ 에서 게임이 열려요.

2. 링크 미리보기 주소 고치기
 index.html 맨 위쪽에 있는 YOUR-GITHUB-ID 두 군데를 내 GitHub 아이디로 바꿔요.
 (GitHub에서 index.html을 열고 연필 모양 버튼을 누르면 바로 고칠 수 있어요.)

3. 카카오톡 공유 카드 연결하기
 1) developers.kakao.com에 카카오 계정으로 로그인해요.
 2) 내 애플리케이션 > 애플리케이션 추가하기로 앱을 하나 만들어요. 앱 이름은 밤의 대장간처럼 아무거나 괜찮아요.
 3) 앱 설정에서 웹 플랫폼(웹 도메인 또는 사이트 도메인) 항목에 https://내아이디.github.io 를 등록해요.
 4) 앱 키 화면에서 "JavaScript 키"를 복사해요. (REST API 키, Admin 키가 아니에요. Admin 키는 절대 넣지 마세요.)
 5) config.js를 열어 kakaoKey의 따옴표 안에 키를, siteUrl의 따옴표 안에 게임 주소를 넣고 저장해요.
 이제 게임의 "친구한테 자랑하기"를 누르면 카카오톡이 열리고, 단톡방에 무기 사진과 "게임하기" 버튼이 든 카드가 가요.
 키를 비워 두거나 연결이 안 되면 예전처럼 사진 공유로 자랑해요.

4. 지금 기록 옮기기
 Claude에서 하던 게임의 맨 위 "기록 코드"를 눌러 코드를 복사하고,
 새 주소의 게임에서 "기록 코드" > 기록 코드 붙여넣기에 넣으면 그대로 이어서 할 수 있어요.

알아 두기
- 공개 저장소라서 누구나 게임 파일을 볼 수 있어요. JavaScript 키는 원래 웹페이지에 공개되는 키라 괜찮지만, 다른 키는 넣지 마세요.
- 카카오에 올린 자랑 사진은 카카오 서버에 최대 100일 보관된 뒤 지워져요.
