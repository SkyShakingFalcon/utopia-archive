# 유토피아 대륙 공식 설정집 V1.0
GitHub Pages용 정적 사이트. `index.html`이 시작 페이지입니다. 서버, 빌드, DB 없이 작동합니다.

## 배포
1. GitHub에서 새 공개 저장소를 만듭니다(예: `utopia-archive`). 기존 과제 사이트를 덮어쓰지 마세요.
2. ZIP을 풀고 **index.html과 assets 폴더가 저장소 최상위에 오도록** 내부 파일 전체를 업로드합니다. Commit changes.
3. Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save.
4. Pages가 알려 주는 URL로 접속하여 홈페이지, 인물 슬라이드, 검색, 지도, 국가 문서를 확인합니다. 공개 링크는 실제 배포 후 젠잇 설명에 연결합니다.

## 방문자 집계 (실제 연결 필요)
1. https://www.goatcounter.com/ 에서 사이트를 등록하고 자신의 사이트 코드(서브도메인)를 확인합니다.
2. `assets/config.js`의 `goatcounterCode:""`에 해당 코드만 넣습니다. 예시: `goatcounterCode:"my-archive"` (예시 자체를 사용하지 마세요.)
3. Commit 후 HTTPS 배포 URL을 방문합니다. GoatCounter 관리자 화면에서 페이지별 조회와 방문 추정치를 확인합니다. 광고 차단기, 방문자 설정 및 집계 방식에 따라 일부 방문은 집계되지 않을 수 있습니다.
4. 공개 숫자를 표시하려면 GoatCounter 설정에서 visitor counts 공개 옵션을 켜고 공식 안내에 따라 카운터를 추가하세요. 기본 V1.0은 관리자 확인용이며 가짜 숫자를 표시하지 않습니다.
- https://www.goatcounter.com/help/start
- https://www.goatcounter.com/help/visitor-counter
- API 토큰·비밀번호를 저장소에 올리지 마세요. 실제 가입/계정 연결은 제작자가 해야 합니다.

## 이미지
공식 지도는 `assets/map.webp`에 포함. 국가/기술/하늘섬 이미지와 인물 프로필은 최신 공개 HTML과 실등록 AFTER의 CDN 주소를 그대로 사용합니다. 아르카나 v=15 포함. 외부 CDN이 접근을 제한하거나 경로를 변경하면 표시되지 않을 수 있습니다. 배포 URL에서 실제 로딩을 확인하고, 필요한 경우 제작자가 소유한 이미지 파일을 assets에 추가해 src를 상대 경로로 바꾸세요.

## 공개 내용 기준
V16.4.45 바이블, V16.4.35 실등록 AFTER, 제작자 적용 확인된 V16.4.39 공개 설명을 기반으로 한 공개용 편집본. 1650-03-01 시작 기준. 성장 시험의 임시 사건·수치, 숨겨진 AI 지시문, 장부 코드, 편집 주소, 내부 등록 데이터는 배포하지 않습니다. 개발자 후기는 제작자가 요청한 내용으로 작성한 문안입니다. 단편집은 준비 중. 사이트 디자인/글 분류는 초안이므로 제작자 검토 후 공개하세요.
