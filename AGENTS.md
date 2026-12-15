# ViewFinder 웹

사진의 촬영값·보정값·촬영지를 공유하는 서비스의 웹. Next.js가 화면과 BFF를 맡는다. 핵심 API는 `../backend`(Artiffect/viewfinder-backend).

## 읽을 것
- 이슈를 시작할 때: `../backend/docs/spec.md`와 링크된 백엔드 이슈
- 화면을 만들 때: 옵시디언 `ViewFinder/2 기술/2-7 화면과 디자인.md`와 시안 `../prototype/index.html`의 "합친 안". 시안은 모양만 참고하고 코드는 새로 쓴다
- 기능 규칙이 궁금할 때: 옵시디언 `ViewFinder/00 ViewFinder 트리.md`에서 해당 가지. qmd 컬렉션은 `viewfinder`

## 결정 기록
- 기능 규칙은 백엔드 이슈에서 정해 노트에 적혀 있다. 여기서는 화면에 관한 것만 정하고 해당 가지에 이어 적는다.
- ✅ 사용자가 고름, 🔸 제안대로 둠, ❓ 정할 것. 사용자가 직접 고른 것만 ✅로 적는다.

## 코드
- 권한과 공개 여부는 핵심 API가 판단한다. 웹은 받은 값만 보여 준다.
- 로그인 토큰은 BFF가 httpOnly 쿠키로 다룬다.
- API 타입은 백엔드 `dev`의 `openapi.json`에서 `openapi-typescript`로 만든다.
- API 타입, 입력 검사, 계산 코드는 화면과 다른 폴더에 둔다. 나중에 앱과 나눠 쓴다.

## 백엔드와 맞추기
- 필요한 API가 백엔드 `dev`에 합쳐진 뒤에 화면 이슈를 시작한다.
- 이 저장소에는 웹 이슈만 만들고, 같은 기능의 백엔드 이슈와 서로 링크한다.

## 브랜치, 커밋, PR
- `dev`에 모으고 `main`은 배포한다. 작업 브랜치는 최신 `dev`에서 만들고 PR도 `dev`로 올린다
- 이슈 하나에 브랜치 하나, PR 하나. 브랜치 이름은 `유형/이슈번호-영어-이름` (예: `feat/12-photo-upload`)
- 유형: feat 기능, fix 오류, refactor 구조, perf 성능, test 테스트, docs 문서, chore 설정
- PR 제목도 커밋과 같은 형식(`유형: 한글 제목`). `dev`에는 스쿼시로 합치고, 합친 커밋에는 본문을 넣지 않는다. 합친 브랜치는 지운다
- 배포는 `dev → main` PR을 머지 커밋으로 합친다. 배포 순서는 백엔드 → 웹
- 배포된 서비스의 급한 오류는 `main`에서 `fix/` 브랜치를 만들어 `main`에 합치고, 바로 `main`을 `dev`에 merge한다
- PR 본문은 `.github/pull_request_template.md`를 따르고, 해당 없는 항목은 지운다
