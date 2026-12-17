# 사진 일괄 변형 · A4 스캔 편집기 (PWA)

## GitHub Pages 배포
1. GitHub에서 새 저장소를 만듭니다. (무료 계정은 Public)
2. 압축을 푼 뒤 **안의 파일과 `icons` 폴더**를 저장소 최상위에 업로드합니다.
   (Add file → Upload files → 끌어다 놓기 → Commit changes)
3. Settings → Pages → Source: **Deploy from a branch** → `main` / `(root)` → Save
4. 잠시 후 `https://<아이디>.github.io/<저장소이름>/` 으로 접속합니다.

## 설치
- PC Chrome·Edge: 주소창의 설치 아이콘 클릭
- Android Chrome: 메뉴(⋮) → 앱 설치 또는 홈 화면에 추가
- iPhone·iPad Safari: 공유 → 홈 화면에 추가

## 업데이트
`index.html`을 바꾸면 `sw.js`의 `v1`을 `v2`처럼 올려서 함께 커밋합니다.

## 참고
- 처음 한 번은 인터넷 연결 상태에서 열어야 합니다.
- 일부 PDF의 글꼴 데이터는 CDN에서 받으며, 한 번 받은 것만 오프라인에서 쓸 수 있습니다.
