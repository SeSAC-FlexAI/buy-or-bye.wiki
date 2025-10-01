## 깃허브란?

- 깃허브는 파일 공유 + 간단한 편집 기능 있는 사이트입니다.


## 깃(깃 배시)이란?

- 깃은 깃허브랑 자신 개인 컴퓨터랑 연결해서 파일 올리거나 다운받거나 하는 프로그램입니다.


## 파일 공유/다운 흐름
```mermaid
---
config:
  layout: elk
  theme: default
---
flowchart TB
    orgRepo["조직 리포지토리
    (SeSAC-FlexAI)"] -- Fork/Sync fork --> personalRepo["개인 리포지토리"]
    personalRepo -- Clone/Pull --> localRepo["로컬 리포지토리"]
    localRepo -- Push --> personalRepo
    personalRepo -- Pull Request --> orgRepo

```

- Fork/Sync fork/Pull Request는 자신의 깃허브 저장소에 있는 버튼으로 해주시면 되고
- Clone/Pull/Push는 깃 배시를 다운 받아서 명령어로 해주시면 됩니다.
- 깃 배시는 .git 파일이 있는 폴더에서 마우스 오른쪽 클릭 - Open Git Bash Here 로 여시면 됩니다.


## 깃 초기 환경설정

- 깃 배시를 처음 사용하시면 환경 설정을 해줘야 합니다.
- 깃 환경설정:
  ```
  git config --global user.name <자신 깃허브 id>
  ```
  ```
  git config --global user.email <자신 이메일>
  ```
  ```
  git config --global core.editor "code --wait"
  ```


## 깃 명령어

- Clone 명령어:
  ```
  git clone <개인 리포지토리 주소>
  ```
- Pull 명령어:
  ```
  git pull <개인 리포지토리 주소>
  ```
- Push 명령어(3단계):
  ```
  git add .
  ```
  ```
  git commit
  ```
  - 여기서 vs code 열리면 맨 윗줄에 보내고 싶은 메세지 입력 후 저장 그리고 닫기
  ```
  git push
  ```

## 우리의 사용 기술
- javascript 기반 React: 프론트
- ngrok: 로컬 서버 공개 서버로 만들어서 모바일 반응형 테스트
- Python
- FastAPI: api 생성
- SQLite: 개인 재무 정보 저장
### 1차 확장 시 추가 기술
- supabase: 로그인 정보 저장할 db
- pinecone: 정책 문서 저장할 RAG용 벡터 db
### 2차 확장 시 추가 기술
- react native: 앱 개발

## 아키텍처 구조
```mermaid
architecture-beta
    group api(cloud)[API Backend]
        service db_supabase(database)[Supabase DB] in api
        service db_pinecone(database)[Pinecone Vector DB] in api
        service server_fastapi(server)[FastAPI Server] in api

        db_supabase:R -- L:server_fastapi
        db_pinecone:R -- L:server_fastapi
    
    group client(internet)[Client Applications]
        service frontend_react(internet)[React Frontend] in client
        service db_sqlite(database)[SQLite DB] in client
        db_sqlite:L -- R:frontend_react

        service frontend_rn(internet)[React Native App] in client
        service db_sqlite2(database)[SQLite DB] in client
        db_sqlite2:L -- R:frontend_rn
    
    frontend_react:R -- L:server_fastapi
    frontend_rn:R -- L:server_fastapi
```


### 협업 도구
- microsoft teams
- notion: 내수용
- github: 보여주기용

## 포지셔닝 맵(수정 필요)
```mermaid
---
config:
  layout: elk
  theme: default
---
quadrantChart
  title 포지셔닝 맵
  x-axis "기능 다양성 낮음" --> "기능 다양성 높음"
  y-axis "개인화 수준 낮음" --> "개인화 수준 높음"
  quadrant-1 "차별화 영역"
  quadrant-2 "프리미엄 영역"
  quadrant-3 "기본 영역"
  quadrant-4 "특화 영역"
  "꼬박 가계부": [0.3, 0.2]
  "편한 가계부": [0.35, 0.3]
  "뱅크샐러드": [0.7, 0.6]
  "토스": [0.8, 0.6]
  "바이올바이": [0.75, 0.9]
```

## 개발 일정
```mermaid
gantt
    dateFormat  YYYY-MM-DD
    title 프로젝트 개발 일정표

    section 초기 단계 및 기획
    1차 팀 구성 및 주제 결정     :a1, 2025-09-17, 1d
    운영국 팀 구성 검토          :a2, 2025-09-17, 2d
    팀 최종 확정 및 변경         :a3, 2025-09-18, 1d
    프로젝트 사전 특강 및 컨설팅 :a4, 2025-09-19, 1d
    초기 기획서 작성 및 제출     :a5, 2025-09-22, 4d
    멘토 컨설팅 (초기 기획서 기반) :a6, after a5, 1d

    section 개발 단계
    상세 설계 및 아키텍처 수립 :b1, after a6, 3d
    핵심 기능 개발             :b2, after b1, 6d
    부가 기능 개발             :b3, after b2, 3d

    section 테스트 및 완성
    통합 테스트 및 버그 수정     :c1, after b3, 3d
    최종 발표 준비 및 문서화     :c2, after c1, 2d
    프로젝트 최종 완성         :d1, 2025-10-13, 1d
```
## 백엔드 실행 방법
- 클론 후 cmd에서 실행
```
python -m venv venv
```
```
venv\Scripts\activate
```
```
pip install -r requirements.txt
```


## 프론트 엔드 실행 방법
- .env 팀즈or노션에서 받아서 프로젝트 폴더에 넣기
- 클론 후 cmd에서 환경 설정:

```
npm create vite@latest
```

```
◇  Project name:
│  vite-project
│
◇  Target directory "vite-project" is not empty. Please choose how to proceed:
│  Remove existing files and continue
│
◇  Select a framework:
│  React
│
◇  Select a variant:
│  JavaScript
│
◇  Use rolldown-vite (Experimental)?:
│  No
│
◇  Install with npm and start now?
│  No
```

```
npm install -D tailwindcss postcss autoprefixer openai express cors dotenv react-icons chartjs-plugin-datalabels papaparse
```

```
npm run dev
```

### 챗봇 테스트하려면 새로운 cmd에 명령어 입력
```
node server.cjs
```
### 경로 확인
- App.jsx 코드 확인
- /quiz
- /analysis
- /dashboard
- /ledger
- /mypage
- /asset
- 등등의 페이지가 있습니다.

## 깃 pull시 충돌이 날때
- 일단 지금까지 컴퓨터에서 작업한 내용 저장(커밋)
```
git add .
```
```
git commit
```
- 충돌이 난 사항은 FETCH_HEAD라는 브랜치에 저장됩니다.
```
git merge FETCH_HEAD
```
- 틀린그림 찾기 해서 최신 코드를 적용하면 됩니다.
```
git add .
```
```
git commit
```