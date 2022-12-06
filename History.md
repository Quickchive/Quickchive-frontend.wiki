# v0.1.0
## 개발 기간
2022.09 - 2022.11

## 팀구성
FE 1, BE 1, PM 1

## 사용 기술
- **Frontend**
    - `Vue.js` `scss` `Chrome Extension`
- **Backend**
    - `typescript` `redis` `typeorm` `nest.js` `postgresql`
- **Communication**
    - `Notion` `Slack`

## 배포

- 상용 서버와 테스트 서버를 운영 중이며 테스트 서버에서 팀원 전원의 승인을 받은 경우 상용 서버로 배포됩니다.
- 서버는 aws, 클라이언트는 heroku로 배포하여 테스트를 진행하였습니다.
- 테스트를 통해 Quickchive v1.0 안정성 검토 후 [[SWYG](https://www.swygbro.com/)](https://www.swygbro.com/)의 지원을 받아 클라이언트를 상용 서버에 배포하였습니다.
- 현재 netlify로 클라이언트 테스트 서버를 이동하였습니다.


## 개발 / 협업 방식

- **git flow** 방식으로 브랜치를 관리했습니다.
    1. develop 브랜치에서 feature 브랜치로 분기해 기능 개발 후 병합합니다.
    2. develop 브랜치에 병합이 완료되면 테스트 서버로 자동 배포됩니다.
    3. develop → main 으로 pull request를 진행합니다.
    4. 테스트 서버에서 충분한 테스트를 진행한 후 안정성이 확인되면 팀원 전원의 approve를 받은 후 main 브랜치로 병합되어 상용 서버로 배포합니다.
    5. 버그를 발견하면 github의 issue에 등록한 후, develop 브랜치에서 hotfix-issue 번호의 브랜치를 분기하여 버그를 수정한 후, develop 브랜치로 병합합니다.

## 기능
|구분|기능|
|------|---|
|회원|카카오, 구글 로그인/회원가입|
|회원|일반 이메일 로그인/회원가입|
|회원|로그인 상태 유지|
|회원|마이 페이지|
|콘텐츠|나중에 볼 링크와 관련 정보(이름, 읽을 기한, 카테고리 등)저장/수정/삭제하는 기능|
|콜렉션|여러 링크를 하나의 주제로 한 번에 저장/수정/삭제하는 기능|
|공통|카테고리 추가 기능|
|카테고리 별 상세 페이지|콘텐츠, 콜렉션 조회 및 정렬(최신순, 즐겨찾기 순, 읽을 기한 순)기능|
|카테고리 별 



## 시연 영상
[퀵카이브 시연](https://www.youtube.com/watch?v=dWIkvFihI6k)