
# V4A GitHub Pages Package

## 배포 방법 (프로젝트 페이지 기준: https://username.github.io/저장소이름/)
1. 이 폴더의 모든 파일(`index.html`, `sw.js`, `manifest.webmanifest`, `404.html`, `icons/`)을 저장소 **루트**에 업로드
2. 저장소 → **Settings → Pages** → Source: **Deploy from a branch**, Branch: **main / root** → Save
3. 생성된 주소로 접속 (예: https://username.github.io/저장소이름/)
4. 아이폰 Safari → 공유 → **홈 화면에 추가**

## 주의
- 모든 경로를 **상대경로(./)** 로 설정했으므로 서브경로에서도 동작합니다.
- 오프라인 캐시 버전 변경은 `sw.js`에서 `CACHE_NAME` 문자열을 바꾸면 됩니다.
