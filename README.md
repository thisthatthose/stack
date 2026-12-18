# stack editor (PWA)

사진 스택 원근 보정 · 스캔 수평 보정 · 크롭 · 출력(PNG / PDF / ICO) 웹 앱입니다.

## 포함된 파일
- `index.html` — 메인 앱 (자동 수평 보정, 선명도 언샤프 마스크, 미리보기 하단 대량 불러오기 진행률 바, PDF/PNG/ICO 출력 포함)
- `manifest.webmanifest` — PWA 설치 메타데이터
- `sw.js` — 오프라인 캐싱용 Service Worker
- `icons/` — 앱 아이콘 (`favicon-32.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`)
- `vendor/` — PDF/ZIP 지원용 외부 라이브러리(`pdf.min.js`, `pdf.worker.min.js`, `jszip.min.js`)를 넣는 폴더

## GitHub Pages 배포 방법
1. GitHub에서 새 저장소(Repository)를 생성합니다.
2. 압축을 푼 파일들을 저장소 최상위(root)에 그대로 업로드합니다.
3. 저장소 **Settings → Pages → Build and deployment**에서 Branch를 `main` / `/ (root)`로 설정하고 저장합니다.
4. 발급된 `https://<아이디>.github.io/<저장소명>/` 주소로 접속해 브라우저의 **앱 설치(홈 화면에 추가)**를 눌러 PWA로 사용합니다.
