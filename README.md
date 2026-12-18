# stack editor (PWA)

사진/PDF 스택 원근 보정 · 크롭 · 출력(PNG/PDF/ICO) 편집기. 설치형 웹앱(PWA)이며 오프라인에서도 동작합니다.

## GitHub Pages 배포
1. 이 폴더의 모든 파일을 저장소 루트에 업로드 (폴더 구조 유지)
2. 저장소 **Settings → Pages → Branch: main / (root)** 저장
3. `https://<계정>.github.io/<저장소>/` 접속
4. 설치: 안드로이드/PC 크롬 → 주소창의 설치 아이콘 또는 메뉴 → "앱 설치", iOS 사파리 → 공유 → "홈 화면에 추가"

## 구성
- index.html — 앱 본체
- manifest.webmanifest — 앱 이름·아이콘·표시 설정
- sw.js — 오프라인 캐시 (수정 배포 시 `CACHE` 버전 문자열을 올릴 것)
- vendor/ — pdf.js 3.11.174 (오프라인 PDF 지원)
- icons/ — 192 / 512 / maskable 512 / apple-touch 180 / favicon 32

※ 서비스 워커는 https 또는 localhost에서만 동작합니다. 파일을 직접 열면(file://) 일반 웹페이지로만 작동합니다.
