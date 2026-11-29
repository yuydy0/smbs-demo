# SMBS 2027 Attendee Web App (시연용)

## GitHub Pages로 올리는 방법
1. GitHub에서 새 저장소를 만듭니다. (Public)
2. 이 폴더 안의 `index.html`, `assets/`, `.nojekyll`, `README.md`를 저장소 최상위에 올립니다. (Add file → Upload files)
3. Settings → Pages → Branch: `main` / `(root)` → Save
4. 1~2분 뒤 `https://<계정>.github.io/<저장소>/` 주소가 열립니다. 이 주소를 QR 코드로 만들면 됩니다.

## URL 넣는 곳
`index.html`을 열고 맨 위쪽 `CONFIG`의 두 줄만 바꿉니다.

    livePollUrl: "",        // Live Poll 주소
    aiTranslationUrl: "",   // AI Translation 주소

비어 있으면 버튼을 눌렀을 때 "link will be available at the event" 안내가 뜹니다.

## 시연용 주소 옵션
- `?time=session` 세션 중 (기본값)  /  `?time=reception` 입장 전  /  `?time=networking` 세션 종료 후
- `?start=home` 로그인 화면 건너뛰기
- 홈 화면의 시계(3:52 PM)를 누르면 시간대가 순서대로 바뀝니다.

## 참고
- Live Q&A로 보낸 질문은 그 사람의 브라우저 안에만 저장됩니다. (서버 없음, 시연용)
