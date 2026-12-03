# 라이언니랑 사진찍기

브라우저에서 카메라로 사진을 찍고, 프레임을 고른 뒤 꾸며서 이미지 또는 GIF로 저장하는 웹 사진 부스입니다.

## 실행 및 배포

### GitHub Pages로 배포하기

1. GitHub에서 새 저장소(repository)를 만들어요. 예: `photobooth`
2. 이 폴더 안의 파일과 폴더 전체를 저장소 최상위(root)에 업로드해요. `index.html`이 저장소 첫 화면에 바로 보여야 해요.
3. 저장소의 **Settings → Pages**로 이동해요.
4. **Build and deployment**에서 `Deploy from a branch`를 선택해요.
5. Branch는 `main`, 폴더는 `/(root)`로 선택하고 **Save**를 눌러요.
6. 배포가 끝나면 같은 Pages 화면에 표시되는 주소로 접속해요.

### 로컬에서 테스트하기

카메라 권한은 보안 연결(HTTPS) 또는 `localhost`에서만 정상적으로 허용돼요. 파일을 직접 더블클릭하는 방식(`file://`) 대신 로컬 개발 서버나 GitHub Pages 주소를 이용해 주세요.

## 프레임 추가하기

- 투명한 영역에 사진이 들어가는 PNG 프레임을 준비해요.
- `frames` 폴더에 `frame1.png`, `frame2.png`, `frame3.png`처럼 이름을 붙여 넣어요.
- 최대 `frame20.png`까지 자동으로 확인해요.
- 프레임의 사진 칸 위치와 개수는 투명한 영역을 기준으로 자동 감지해요.
- 프레임이 정상적으로 감지되지 않으면 컷 선택 화면에 표시되지 않을 수 있어요.

## 폴더 구조

```text
photobooth/
├── index.html
├── README.md
├── .nojekyll
├── fonts/
│   └── LeeSeoyun.woff2
├── frames/
│   ├── frame1.png
│   ├── frame2.png
│   └── ...
└── lib/
    ├── gifenc.esm.js
    └── LICENSE.md
```

## 참고

- 카메라 사용 시 브라우저에서 카메라 권한을 허용해야 해요.
- 촬영과 사진 처리는 브라우저에서 진행돼요. 저장 기능은 사용자의 기기에 파일을 내려받는 방식이에요.
- GitHub Pages는 정적 웹사이트 호스팅이므로 별도의 백엔드 서버는 제공하지 않아요.
