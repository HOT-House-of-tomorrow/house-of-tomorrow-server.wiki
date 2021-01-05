# Team 🔥

## Client 🎨


#### **박준형**
- [GitHub](https://github.com/NomadHash)
- **Position** : Front-end 🎨
- **Stack** : 
    - **Development -** React, React-Hooks, Redux, Redux-saga, styled-components 
    - **Deploy -** AWS S3, AWS Route 53
- **Contributions** : 
  - **Basic_design ⚙️**
    - 리액트  디자인 패턴 선정 및 코드 스타일 가이드 규정
    - git-flow를 이용한 커밋 및 브랜치 관리 및 메시지 네이밍 규정
    - '**Figma**'를 이용한 화면 설계
    - Redux 및 Redux-saga를 이용한 프로젝트 내 전반적인 상태 흐름 설계
    - useEffect(Hooks)를 이용한 프로젝트 내 라이프 사이클 관리
    - 리액트 Presentational and Container Components 디자인 패턴에 의한 
      컴포넌트, 컨테이너 분리 
  - **User_authorization 🔐**
    - 카카오 및 페이스북 로그인 구현
    - 유저 인증을 위한 리덕스 및 리덕스 사가 로직 작성
  - **Filter_bar 🔍**
    - Redux를 이용하여 여러 필터링 조건에 따른 다중 요청 쿼리 생성 및 요청 로직 작성 
     - css 작성
  - **Lobby 🏫**
    - 서비스 내 통합 게시물 관련 reducer 생성 및 Redux-saga를 이용한 비동기 처리 
    및 상태 관리
    - 좋아요 기능 및 컴포넌트 렌더링 시 유저의 좋아요 여부에 따른 조건부 렌더링 구현
     - css 작성
  - **Post detail page 🕺**
    - 우측 side bar를 통한 포스트 작성 유저의 최근 게시물 미리보기 기능 구현
    - Redux-saga를 이용한 비동기 요청 및 상태 관리 로직 작성 및 reducer 생성
    - 댓글 피드 생성 및 댓글 작성 및 삭제 구현
    - 좋아요 기능 및 컴포넌트 렌더링 시 유저의 좋아요 여부에 따른 조건부 렌더링 구현
    - css 작성
  - **User page 🕺**
    - Redux-saga를 이용한 비동기 요청 및 상태 관리 로직 작성 및 reducer 생성
  - **Post write page ✏️**
    - Redux-saga를 이용한 비동기 요청 및 상태 관리 로직 작성 및 reducer 생성
   - **Deploy 💾**
      - AWS s3를 이용한 정적 파일 호스팅
      - 무료 도메인 발급 후 AWS Route53 를 이용한 도메인 연결

#### 우현호
- [GitHub](https://github.com/woo6794)
- Position: Front-end
- **Stack** : 
    - **Development -** React, React-Hooks, Redux, Redux-saga, styled-components 
    - **Deploy -** AWS S3, AWS Route 53 
- **Contributions** : 
  - **Header**
    - Edit Page를 제외한 모든 페이지에 고정되어 보이게 작성
    - 버튼을 누르면 해당 위치에 드롭다운 목록이 생성될 수 있게 기능추가
  - **User Page**
    - NAV 버튼을 누를시 일부 화면만 변할 수 있도록 작성
    - css 작성
  - **Write Page**
    - 글 작성할 때 필요한 드롭다운 작성
    - 이미지 업로드 할 수 있도록 사진 추가 기능 추가
    - css 작성
  - **Edit Page**
    - 회원 정보를 받아 수정할 수 있도록 작성
    - css 작성


---
## Server ⚙️

#### 강민구
- [GitHub](https://github.com/min-gukang)
- **Position** : **Back-end**
- **Stack** : Node js, Express, Mysql, sequeilize, multer-s3, JSON-Web-Token, EC2, RDS
- **Contributions** :
  - **API 및 DB스키마 설계**
  - **MYSql-Sequelize-CLI 구성**
     - DB스키마를 토대로 model생성
  - **메인화면 컨트롤러(lobby)**
      - 모든포스트(getposts) 요청 컨트롤
      - filter(filter) 요청 컨트롤 
      - 좋아요(likepost) 요청 컨트롤
  - **게시판 컨트롤러(Post)**
      - 게시판생성(write) 요청 
      - 게시판조회(read) 요청 
      - 게시판수정(update) 요청, 
      - 게시판삭제(delete) 요청
  - **이미지 업로드(utils)**
      - multer를 통한 s3버킷으로 이미지 저장(uploadimg)
  - **배포**
     - 서버 배포(EC2 instance 생성 및 배포)
     - rds 생성 및 환경설정


#### 차혜연
- [GitHub](https://github.com/HyeYeonCha)
- **Position** : **Back-end**
- **Stack** : Node.js, express.js, mysql, JSON-Web-Token, EC2
- **Contributions** :
  - **DB 설계 및 API 설계**
  - **Routing 작업**
  - **AWS EC2로 배포**
  - **인증 관련 API 작업**
    - 회원 가입
    - 로그인
    - 유저 정보 가져오기
    - 유저 정보 수정
    - 회원탈퇴
  - **myPage 관련 API 작업**
    - 좋아요 누른 게시물들 가져오기
    - 특정 유저가 작성하나 게시물들 가져오기
  - **댓글 관련 API 작업**
    - 댓글 작성
    - 댓글 수정
    - 댓글 삭제