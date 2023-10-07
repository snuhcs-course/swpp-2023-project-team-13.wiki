# View

### 1. Sign up page(‘/signup’)
<img width="149" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/58476210/a5cde123-64a3-412d-9c0f-e7f253569a10">

- Sign up
- If the user inputs “nickname”, “id”, “password”, ”password confirm” and clicks on “sign up” button, the user is registered and redirected to “Login page”.

### 2. Login page(‘/login’)
<img width="122" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/58476210/32a213c4-1a84-4cc4-b3e3-be63495f05f3">

- Log in (for the registered user only)
- If the user inputs the valid ‘ID’, ‘PASSWORD’ and clicks on ‘LOGIN’ button, the user is redirected “Home” page.

### 3. Home page(‘/home’)
<img width="133" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/58476210/c34ccfeb-f9b5-4a02-ae16-fb1d57feea9a">

- 검색바 누르면 식당이름/주소 검색가능->해당 식당/주소에 핀 생성, 맵 이동
- 핀 누르면 식당 디테일 페이지로 이동
- 이 페이지는 하단의 홈 탭을 누르면 접근됨
3-2. Home pop-up page
<img width="185" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/58476210/9ea3314a-5863-49e0-94ac-dcac485e7b9c">


- 우측하단의 사람이 그려진 (아직 이미지에서는 사람 모양 X) 원 버튼을 누르면 친구리스트가 표시
- 친구 아이디 좌측에 있는 체크리스트를 체크하면 home page 위의 해당 친구들의 리뷰들이 overriding
- 기본적으로 친구들 아이디를 알파벳 순서로 띠운다.
- 옵션 1: 카카오톡처럼 우측에 빠르게 넘어갈 수 있는 툴팁을 만든다.
- 옵션 2: 어디까지 스크롤을 했는지 저장이 된다. (예를 들어 h까지 봤다면 다시 팝업창을 열었을 때 a부터 뜨는 것이 아닌 h부터 뜬다.)

### 4. Search page
<img width="272" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/58476210/c6f2d865-07e6-45c8-acd1-dd4119cb3377">

- 검색창에 아무것도 입력하지 않으면 리뷰 사진들이 랜덤하게 표시
- 리뷰 사진을 클릭하면 해당 리뷰 페이지로 이동
- fooriend의 아이디를 상단 바에 입력하여 검색
- 입력한 word를 substring으로 가지는 아이디 리스트들을 화면에 표시
- 해당 아이디를 클릭하면 Fooriend page로 이동

### 5. Restaurant detail page
<img width="206" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/58476210/b8110be5-2a86-4411-8051-a0acf436e946">

- 식당 정보와 식당에 관한 긍/부정 리뷰 보기+리뷰남기기
- 긍정/부정 탭 누르면 해당 리뷰들 보임
- 리뷰 남기기 누르면 리뷰 작성 페이지로 이동
- 이 페이지는 홈 탭에서 특정 레스토랑 핀을 누르거나 리뷰 페이지에서 식당이름 버튼을 누른 경우 접근됨


### 6. My review page
<img width="181" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/58476210/b0b9fb82-28d2-4435-99d7-aa065889382f">

- 나의 리뷰 모음 보기
- 나의 정보 보기(리뷰수, 팔로워/잉 수)
- 리뷰 사진 누르면 해당 리뷰 페이지로 이동
- 이 페이지는 하단의 my 탭을 누르면 접근됨
- 우측 상단에 환경설정 버튼을 누르면 자신의 정보를 보거나 변경할 수 있는 My information page로 이동

### 7. Write review page
<img width="88" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/58476210/8808a701-b295-460b-bdc2-ae356a3bdb7c">

- 리뷰 남기기
- 텍스트박스 누르면 리뷰 텍스트 작성
- 사진+버튼 누르면 리뷰 사진 업로드
- 영수증사진+버튼 누르면 영수증 사진 업로드
- 리뷰등록 버튼 누르면 리뷰 등록됨->이전 페이지로 이동
- 이 페이지는 식당 디테일 페이지에서 리뷰 남기기 버튼을 누르면 접근됨 

### 8. Fooriend page
<img width="196" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/58476210/698ce441-38aa-4c9d-909b-74769ccfbe64">

- 친구 정보(리뷰수, 팔로워/잉 수) 보기
- 친구 리뷰 모음 보기
- 리뷰 사진 누르면 해당 리뷰 페이지로 이동
- 유저가 팔로우중인 친구라면 ‘팔로우중'버튼이, 팔로우중이지 않은 친구라면 ‘팔로우'버튼이 뜸.
- 팔로우중/팔로우 버튼을 누르면 팔로우/팔로우중 버튼으로 상태 변경됨
- 이 페이지는 search 탭에서 친구 프로필을 누르거나 식당 디테일 페이지에서 리뷰작성자 프로필을 누른 경우 접근됨

### 9. My information page(‘/@:username/info’)
<img width="191" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/58476210/d3b2e4d2-8e25-40f3-bfb6-aac2a2046895">

- 나의 정보 아이디, 닉네임, 비밀번호 보기
- ’change pwd’ 버튼 누르면 pw 수정 페이지로 이동됨
- 이 페이지는 my 탭에 있는 설정 아이콘을 누른 경우 접근됨


### 10. Edit my password page
<img width="161" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/58476210/2f488e58-d64b-4dd7-8d97-38a5ea50b667">

- 나의 pw 수정
- 각 정보에 해당하는 입력칸에 값을 넣으면 수정됨
- 이 페이지는 my information page에서 change pwd 버튼을 누른 경우 접근됨

# System Architecture

# Class Diagram
### Android
![swpp team 13-Page-2 drawio](https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/58476210/bf972234-7fb1-44f6-950e-5b427726e5cd)

### Backend(Django with Drf)
![swpp team 13-Page-3 drawio (1)](https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/58476210/6a6c4af9-4c7d-4467-ac3e-0b8ea81bc4b0)


# Model 
<img width="615" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/58476210/3e10c3df-1b36-4805-82cf-ff7367934e9a">

# API spec
<img width="1080" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/58476210/b9587eff-6982-4585-887d-9a03e124f33b">
<img width="1087" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/58476210/18c70f1e-a801-4e33-be6b-1e0391482aa6">


