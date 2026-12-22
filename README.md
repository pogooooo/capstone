# meet.u

같이 프로젝트를 진행할 팀원을 모집하고 참여자의 포트폴리오를 확인하는 사이트

[API 브랜치](https://github.com/pogooooo/capstone/tree/api) · [프론트엔드 브랜치](https://github.com/pogooooo/capstone/tree/front)

## 사용 방법

### 1. 로그인 및 포트폴리오 작성

Google 또는 GitHub 계정으로 로그인한 후 **포트폴리오 관리**에서 본인의 포트폴리오를 작성한다.

### 2. 프로젝트 등록 및 참여

팀원을 모집할 경우 **프로젝트 등록**에서 프로젝트 정보와 모집할 역할을 입력한다.
다른 프로젝트에 참여할 경우 **프로젝트 찾기**에서 프로젝트를 선택한 후 참여할 역할을 지정한다.

### 3. 프로젝트 관리

**프로젝트 관리**에서 등록한 프로젝트의 진행 상태를 변경하거나 참여 중인 프로젝트에서 나갈 수 있다.

## 프로젝트 참여 처리

참여 요청을 받으면 [프로젝트 API](routes/project.js)에서 로그인한 사용자의 정보와 선택한 역할을 함께 저장한다.
프론트엔드에서는 진행 상태를 변경하거나 참여를 취소한 후 React Query로 프로젝트 목록을 다시 불러온다.

## 실행 방법

`api`와 `front` 브랜치를 각각 다른 폴더에 준비한다.

1. `api` 폴더에서 [.env.example](.env.example)을 참고해 로그인과 JWT 설정을 입력한다. [Oracle DB 연결](oracle_database.js)에 필요한 테이블, 접속 정보와 Wallet을 별도로 준비한다.
2. `npm ci` 후 `npm start`를 실행한다. [Swagger UI](http://localhost:3000/api-docs)에서 API 목록을 확인할 수 있다.
3. `front` 폴더에서 `npm ci` 후 `npm run dev`를 실행한다. 로그인과 콜백 요청은 `localhost:3000`으로 보낸다.
