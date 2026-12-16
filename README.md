# 사진 A4 스캔 편집기

사진을 스캔한 문서처럼 정리하는 웹앱입니다. 사진은 기기 밖으로 전송되지 않고 브라우저 안에서만 처리됩니다.

- 사진·ZIP·폴더를 화면에 끌어다 놓아 불러오기
- 4점 영역 지정 + 원근 보정 → 자동 수평 맞춤 · 영역 복사/붙여넣기(Ctrl+C/V, 길게 누르기)
- 흑백 · 순수 흑백 · 밝기 · 대비 · 배경 정리(그림자 제거) · 선명도
- 전체 ZIP(JPG/PNG), A4 PDF 저장
- 설치형(PWA): 홈 화면에 추가하면 오프라인에서도 실행

## GitHub Pages로 올리기

1. GitHub에서 새 저장소를 만든 뒤(예: `photo-a4-scanner`), 이 폴더의 **모든 파일**(`.nojekyll`, `icons/` 포함)을 저장소 맨 위에 업로드합니다.
2. 저장소 **Settings → Pages → Build and deployment**에서 Source를 `Deploy from a branch`, Branch를 `main` / `/ (root)`로 지정하고 저장합니다.
3. 1~2분 뒤 `https://<내계정>.github.io/<저장소이름>/` 주소로 접속됩니다.

명령어로 올릴 경우:

```bash
git init && git add -A && git commit -m "init"
git branch -M main
git remote add origin https://github.com/<내계정>/<저장소이름>.git
git push -u origin main
```

## 설치

- **Android Chrome**: 주소 접속 → 상단 `앱 설치` 버튼 또는 메뉴(⋮) → 앱 설치
- **iPhone/iPad Safari**: 주소 접속 → 공유 버튼 → 홈 화면에 추가
- **PC Chrome/Edge**: 주소창 오른쪽 설치 아이콘

## 수정 후 다시 올릴 때

`sw.js` 맨 위의 `VERSION = 'v1'`을 `'v2'`로 올려서 올리세요. 그러면 설치된 앱도 새 버전으로 갱신됩니다.

## 파일 구성

| 파일 | 역할 |
|---|---|
| `index.html` | 앱 본체 (단일 파일) |
| `manifest.webmanifest` | 설치 정보(이름·아이콘·색) |
| `sw.js` | 오프라인 캐시 |
| `icons/` | 앱 아이콘 (192, 512, maskable, apple-touch) |
| `.nojekyll` | GitHub Pages 처리 방식 지정 |

※ 서비스워커와 설치 기능은 `https://` 주소(GitHub Pages)나 `localhost`에서만 동작합니다. `index.html`을 파일로 직접 열면 앱 자체는 쓸 수 있지만 설치는 되지 않습니다.
