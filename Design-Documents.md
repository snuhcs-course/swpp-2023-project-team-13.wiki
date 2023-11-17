### Document Revision History
#### Rev. 2023/10/08 ver 1.0
- Initial creation

#### Rev. 2023/10/21 ver 1.1
- Update Architecture
- Update API spec
- Update Class Diagram(backend)

#### Rev. 2023/11/05 ver 1.2
- Update API spec
- Update View

#### Rev. 2023/11/12 ver 1.3
- Update User Stories & Acceptance Testing

# System Architecture
![image](https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/30540215/d2641010-9bec-471b-8e04-2a0d2d987763)

# View

### 1. Sign up page(‘/signup’)
<img width="130" alt="Screenshot 2023-11-05 at 5 31 24 PM" src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/91879211/90d1e102-5ba1-4abd-9757-696515c62df1">

- Sign up
- If the user inputs “nickname”, “id”, “password”, ”password confirm” and clicks on “sign up” button, the user is registered and redirected to “Login page”.

### 2. Login page(‘/login’)
<img width="125" alt="Screenshot 2023-11-05 at 5 31 51 PM" src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/91879211/e44be3c9-f09b-462a-8bda-5dcbc6aa5f29">

- Log in (for the registered user only)
- If the user inputs the valid ‘id’, ‘password’ and clicks on ‘login’ button, the user is redirected “Home” page.

### 3. Home page(‘/home’)
<img width="232" alt="Screenshot 2023-11-05 at 5 32 45 PM" src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/91879211/3abd4d73-a547-4c2f-a3f5-2c568106bb03">

- 검색바 누르면 식당이름/주소 검색가능->해당 식당/주소에 핀 생성, 맵 이동
- 핀 누르면 식당 디테일 페이지로 이동
- 이 페이지는 하단의 홈 탭을 누르면 접근됨

### 3-2. Home pop-up page
![Untitled-2023-10-07-2030](https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/58476210/4f9d575f-341f-4869-9655-9718cd8e76bb)

- 우측하단의 사람이 그려진 (아직 이미지에서는 사람 모양 X) 원 버튼을 누르면 친구리스트가 표시
- 친구 아이디 좌측에 있는 체크리스트를 체크하면 home page 위의 해당 친구들의 리뷰들이 overriding
- 기본적으로 친구들 아이디를 알파벳 순서로 띠운다.
- 옵션 1: 카카오톡처럼 우측에 빠르게 넘어갈 수 있는 툴팁을 만든다.
- 옵션 2: 어디까지 스크롤을 했는지 저장이 된다. (예를 들어 h까지 봤다면 다시 팝업창을 열었을 때 a부터 뜨는 것이 아닌 h부터 뜬다.)

### 4. Search page
<img width="227" alt="Screenshot 2023-11-05 at 5 33 25 PM" src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/91879211/2a12f9db-6a9c-4956-9c0d-2c1cbea356f4">

- 검색창에 아무것도 입력하지 않으면 리뷰 사진들이 랜덤하게 표시
- 리뷰 사진을 클릭하면 해당 리뷰 페이지로 이동
- fooriend의 아이디를 상단 바에 입력하여 검색
- 입력한 word를 substring으로 가지는 아이디 리스트들을 화면에 표시
- 해당 아이디를 클릭하면 Fooriend page로 이동

### 5. Restaurant detail page
<img width="231" alt="Screenshot 2023-11-05 at 5 33 48 PM" src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/91879211/9cb85c49-8477-4216-b2d7-c64d7e5cca2e">

- 식당 정보와 식당에 관한 긍/부정 리뷰 보기+리뷰남기기
- 긍정/부정 탭 누르면 해당 리뷰들 보임
- 리뷰 남기기 누르면 리뷰 작성 페이지로 이동
- 이 페이지는 홈 탭에서 특정 레스토랑 핀을 누르거나 리뷰 페이지에서 식당이름 버튼을 누른 경우 접근됨

### 6. My page
<img width="216" alt="Screenshot 2023-11-05 at 5 37 25 PM" src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/91879211/f720cd85-8f5e-48d2-9c55-23e0a87be260">

- 나의 리뷰 모음 보기
- 나의 정보 보기(리뷰수, 팔로워/잉 수)
- 리뷰 사진 누르면 해당 리뷰 페이지로 이동
- 이 페이지는 하단의 my 탭을 누르면 접근됨
- 우측 상단에 환경설정 버튼을 누르면 자신의 정보를 보거나 변경할 수 있는 My information page로 이동

### 7. Write review page
<img width="164" alt="Screenshot 2023-11-05 at 5 35 11 PM" src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/91879211/3f904d35-e6b6-4788-9f34-b34c40d97743">

- 리뷰 남기기
- 텍스트박스 누르면 리뷰 텍스트 작성
- 사진+버튼 누르면 리뷰 사진 업로드
- 영수증사진+버튼 누르면 영수증 사진 업로드
- 리뷰등록 버튼 누르면 리뷰 등록됨->이전 페이지로 이동
- 이 페이지는 식당 디테일 페이지에서 리뷰 남기기 버튼을 누르면 접근됨 

### 8. Fooriend page
<img width="214" alt="Screenshot 2023-11-05 at 5 36 05 PM" src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/91879211/b4daa8f9-6e53-4355-a65e-17a600777488">

- 친구 정보(리뷰수, 팔로워/잉 수) 보기
- 친구 리뷰 모음 보기
- 리뷰 사진 누르면 해당 리뷰 페이지로 이동
- 유저가 팔로우중인 친구라면 ‘팔로우중'버튼이, 팔로우중이지 않은 친구라면 ‘팔로우'버튼이 뜸.
- 팔로우중/팔로우 버튼을 누르면 팔로우/팔로우중 버튼으로 상태 변경됨
- 이 페이지는 search 탭에서 친구 프로필을 누르거나 식당 디테일 페이지에서 리뷰작성자 프로필을 누른 경우 접근됨

### 9. My information page(‘/@:username/info’)
<img width="213" alt="Screenshot 2023-11-05 at 5 36 30 PM" src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/91879211/68e76276-43f0-4197-b9ff-8c45b5c7c409">

- 나의 정보 아이디, 닉네임, 비밀번호 보기
- ’change pwd’ 버튼 누르면 pw 수정 페이지로 이동됨
- 이 페이지는 my 탭에 있는 설정 아이콘을 누른 경우 접근됨


### 10. Edit my password page
<img width="215" alt="Screenshot 2023-11-05 at 5 36 49 PM" src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/91879211/7609c52e-2c8b-48c7-9a22-c556a87ef952">

- 나의 pw 수정
- 각 정보에 해당하는 입력칸에 값을 넣으면 수정됨
- 이 페이지는 my information page에서 change pwd 버튼을 누른 경우 접근됨


# Class Diagram
## Android
![swpp team 13-Page-2 drawio](https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/58476210/bf972234-7fb1-44f6-950e-5b427726e5cd)

## Backend(Nestjs)
![image](https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/30540215/530da056-d5a3-4d4a-8499-f1779a2552f7)


# Model 
![swpp (4)](https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/58476210/57167049-632d-417f-a7c3-722d9b60d464)



# API spec
![api final](https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/91879211/115ce786-e339-4758-9e03-2c82e8fd0a75)


# Testing Plan
Testing
 
Since we are adopting Test-Driven-Development(TDD) for this project, the objective of the testing is to ensure the functionality, usability, responsiveness, and reliability of our code.
 
### Frontend
The testing will cover user interface components, navigation, state management, user interactions, and integration with backend APIs.
 
- Tools

Jetpack Compose Test Framework, JUnit and Android Emulator / Samsung Galaxy S22, S23 Ultra devices will be used.
 
- Test case
 
a. UI Component Testing
 - Verify the correct rendering and layout of UI components.
 - Check the visibility and accessibility of interactive components.
 - Validate the consistency of UI across different devices.
 
b. Navigation Testing
 - Test navigation between different screens and composables.
 - Validate the behavior of back navigation.
 - Ensure correctness of passing of data during navigation.
 
c. State Management Testing
 - Validate the UI's response to changes in state variables.
 - Test restoration of state after configuration changes.
 
d. Integration Testing
 - Mock backend API responses and test UI components' behavior based on different responses.
 - Validate the integration between frontend and backend, ensuring proper data binding and error handling.
 
e. Performance and Responsiveness Testing
 - Test the app's performance on different devices.
 - Identify any bottlenecks affecting performance.
 
 
### Backend
 The testing will cover API endpoints, data validation, authentication mechanisms, error handling, and integration with the database driven by backend services developed using Nextjs
 
- Tools

Jest, Supertest and Postman will be used.
 
- Test case
 
a. API Endpoint Testing
 - Test valid and invalid input parameters for each API including edge cases and boundary values.
 - Validate response status codes and JSON response structures.
 
b. Authentication and Authorization Testing
 - Test our token-based authentication mechanism.
 - Test unauthorized access attempts and ensure proper error responses.
 
c. Data Validation Testing
 - Validate input data formats.
 - Test handling of missing or invalid input data.
 
d. Error Handling and Logging
 - Test error responses for various scenarios.
 - Check if errors are logged correctly for debugging purposes.
 
e. Security Testing
 - Test for common security vulnerabilities.
 - Ensure sensitive data is not exposed in API responses.
 
### Test coverage
We are planning to configure github actions and jacoco/jest coverage to monitor the code coverages for frontent/backend development.

## Acceptance Testing
1. As an user looking for a nearby restaurant, I want to see a reliable restaurant, so the restaurant choice doesn't fail.

- **Acceptance Criteria**
    - Given I sign up the fooriend app,
    - When I logged into the app,
    - Then I should see pins representing my friends' reviewed restaurants.

2. As a meticulous person, I want to check overall assessment from individuals about restaurant, so that I can ensure the quality.

- **Acceptance Criteria**
    - Given I am on a restaurant's page in the Fooriend,
    - When I look at the review section,
    - Then I should see a summarized view indicating the overall sentiment about the restaurant.

3. As a food enthusiast, I want to share my opinions about restaurant, so that my friends can benefit from my experiences.

- **Acceptance Criteria**
    - Given that I have visited a restaurant, I decided to leave a post about my opinions in Fooriend,
    - When other users 'follow' me and become my friends,
    - Then my friends can check my opinions to see my recommendations.

4. As a reviewer, I want to authenticate my reviews, so that they are seen as reliable and genuine by other users.

- **Acceptance Criteria**
    - Given I am writing a review for a restaurant in Fooriend,
    - When I attach a photo of my receipt or other proof of my visit,
    - Then my review should be posted with a verified badge indicating my authenticity.

5. As a diner, I want to have a personal compilation of my restaurant reviews, so that I can easily recall and revisit my favorite dining moments.

- **Acceptance Criteria**
    - Given I am on Fooriend and have previously written multiple reviews,
    - When I go to My Tab,
    - Then I should see a list of all the restaurants I have reviewed, enabling me to reminisce and plan future visits.

