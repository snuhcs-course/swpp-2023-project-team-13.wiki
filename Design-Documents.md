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

#### Rev. 2023/11/19 ver 1.4
- Update View

#### Rev. 2023/12/03 ver 1.5
- Update Frontend testing
- Update typos and details

#### Rev. 2023/12/07 ver 1.6
- Update View spec
- Move UAT to requirements doc

#### Rev. 2023/12/10 ver 1.7
- Update Model diagram and Android class diagram
- Update Api documentation
- Update backend test
- updated system architecture

# System Architecture
<img width="1008" alt="KakaoTalk_Photo_2023-12-10-22-28-50" src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/58476210/8a5a2980-0527-4787-baf5-eb1b08851ab1">

# View

### 1. Sign up screen 
<img src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/44695614/2bef42bc-6578-477f-8e25-fd4acd355624" width="200" height="400"/>

- Sign up
- If the user inputs “name”, “id”, “password”, ”password confirm” and clicks on “sign up” button, the user is registered and redirected to “Login page”.

### 2. Login screen
<img src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/44695614/07f723dc-59b2-47b1-a883-fc08bccc2743" width="200" height="400"/>


- Log in (for the registered user only)
- If the user inputs the valid ‘id’, ‘password’ and clicks on ‘login’ button, the user is redirected “Home” page.

### 3. Home screen
<img src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/44695614/26f4bad1-5ff7-4162-87e4-5f6acc90b5a1" width="200" height="400"/>
<img src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/44695614/11bb061f-aa24-45bf-9859-10940f402dcc" width="200" height="400"/>


- When you click on the restaurant name that pops up when you click on the pin, you will be taken to the 'restaurant detail screen'
- If you click on a place that is not a restaurant, a toast will be displayed that says "음식점에 대한 정보만 접근 가능합니다."
- If a restaurant has at least one review, a pin will be displayed
- This screen can be accessed by clicking on the 'Home' tab, which is the leftmost item in the bottom navigation bar

### 4. Social screen
<img src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/44695614/273c0887-244d-4cd5-a820-f1c4587dc9e1" width="200" height="400"/>
<img src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/44695614/414861e7-c185-4fea-b126-cbb3bc599c3b" width="200" height="400"/>
<img src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/44695614/b4d96e2f-3e81-4b23-8d49-6c8e6b1df4b9" width="200" height="400"/>

- If you do not enter anything in the search bar, review photos will be displayed randomly
- If you click on a review photo, you will be taken to the corresponding 'Review detail screen'
- Enter the Fooriend's name in the top bar to search
- A list of names with the word you entered as a substring will be displayed on the screen
- If you click on the corresponding name, you will be taken to the 'Fooriend screen'

### 5. Review detail screen
<img src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/44695614/f2b0f7c4-c676-401d-a5d8-6fbfeca3cf41" width="200" height="400"/>
<img src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/44695614/ecdf1698-3035-4e9b-b31d-a8dc3a05575e" width="200" height="400"/>

- You can view reviews with photos and text
- If you wrote a review, you can delete it by clicking the trash can icon in the upper right corner
- You can go to the author's fooriend screen by clicking the author's profile icon
- You can go to the restaurant detail screen by clicking the restaurant name 

### 6. Restaurant detail screen
<img src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/44695614/0d4bcf6b-5471-4926-972a-494948fcd5a3" width="200" height="400"/>
<img src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/44695614/542dbbf8-4d89-47a0-a4d1-236e5ca5f010" width="200" height="400"/>
<img src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/44695614/1c8a18b0-b174-4402-9825-2e8cf92fc0dc" width="200" height="400"/>


- Restaurant name and reviews about the restaurant can be viewed
- Clicking on the "좋아요" or "싫어요" tab will display only the reviews that correspond to the positive or negative
- Clicking on "리뷰 작성하러 가기" will take you to the 'Posting review screen'
- This screen can be accessed by clicking on a specific restaurant pin on the Home screen tab or clicking on the restaurant name button on the Review detail screen

### 6. MyPage screen
<img src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/44695614/c0ebc3ce-58b3-4152-988c-110358951f7c" width="200" height="400"/>
<img src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/44695614/fa594f65-f88a-477c-a39f-9ccd1d294763" width="200" height="400"/>
<img src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/44695614/85ab44f8-4adc-4b3e-9dde-db98d78a4fb2" width="200" height="400"/>

- View a collection of your reviews
- View your information (number of reviews, number of followers/following)
- Click on the review photo to go to the corresponding Review detail screen
- Click on the trash can icon in the upper right corner of the corresponding review detail screen to delete the review
- This screen can be accessed by clicking on the "MyPage" tab, which is the rightmost item in the bottom navigation bar
- Click on the Setting icon button in the upper right corner to go to the My information screen where you can view your information or logout button

### 7. Posting review screen
<img src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/44695614/99947e33-b27c-4a27-b7f2-c49f50b37b8f" width="200" height="400"/>

- Click on the text box and enter your review text
- Click on "+" button in "사진 등록" and select the review photo you want to upload
- Click on "+" button in "영수증을 등록하여 리뷰 인증" and select the receipt photo you want to upload
- Click on the "리뷰 등록" button to register the review -> you will be taken back to the previous screen.
- This screen can be accessed by clicking on the "리뷰 작성하러 가기" button on the restaurant detail screen

### 8. fooriend screen
<img src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/44695614/e38fbeea-d4f5-4fb6-9b7d-2b7ed34f571e" width="200" height="400"/>
<img src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/44695614/39c2d0aa-cbbd-40b0-a755-c4cb7539ca4f" width="200" height="400"/>


- View friend information (friend name, number of followers/following)
- View a collection of friend reviews
- If you click on the review photo, you will be taken to the corresponding review detail screen
- If the user is following the friend, the "Unfollow" button will appear. If the user is not following the friend, the "Follow" button will appear
- Clicking the "Follow/Unfollow" button will change the status to "Follow" or "Unfollow"
- This page can be be accessed by clicking on the friend name in the social search bar or by clicking on the review author profile in the restaurant detail screen.

### 9. My information screen
<img src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/44695614/2fe983a0-5909-49e2-86db-92a556973d40" width="200" height="400"/>


- View my information (name, ID)
- Click the "로그아웃" button to log out and go to the login screen.
- This screen can be accessed by clicking on the settings icon in the My information screen


# Class Diagram
## Android
![Untitled (1)](https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/58476210/780de46b-ab69-432e-b7b6-e70d31d71656)


## Backend(Nestjs)
![image](https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/30540215/530da056-d5a3-4d4a-8499-f1779a2552f7)


# Model 
![postgres@fooriend ci28qp37yhi6 ap-northeast-2 rds amazonaws](https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/58476210/f335701e-809b-4f1c-aeab-387dd0c100ea)


# API spec
[API Documentation](http://ec2-13-125-245-104.ap-northeast-2.compute.amazonaws.com/swagger)
<img width="1311" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/58476210/e8f5fb50-51c6-48f8-90fa-dc30c4f4541a">
<img width="1311" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/58476210/1f54c5ea-8846-4d7b-b367-becbb9c70be7">



# Testing Plan
Testing
 
Since we are adopting Test-Driven-Development(TDD) for this project, the objective of the testing is to ensure the functionality, usability, responsiveness, and reliability of our code.
 
### Frontend
The testing will cover user interface components, navigation, state management, user interactions, and integration with backend APIs.
Due to the characteristics of Jetpack Compose, unit tests are not suitable, so they are replaced by UI tests

- Tools
Jetpack Compose UI Testing tool, JUnit and Android Emulator / Samsung Galaxy S22, S23 Ultra devices will be used.
 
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
 - backend API responses and test UI components' behavior based on different responses.
 - Validate the integration between frontend and backend, ensuring proper data binding and error handling.
 
 
#### Test result
![image](https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/44695614/63386a76-c1cb-4005-9e2d-d69614d5d3e5)
 - 62 UI Test success
 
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

c. Business Logic Testing
 - Test whether busniess logic works as exepected
 - Use unit test and e2e test.
 
d. Data Validation Testing
 - Validate input data formats.
 - Test handling of missing or invalid input data.
 
e. Security Testing
 - Test for common security vulnerabilities.
 - Ensure sensitive data is not exposed in API responses.
 
### Test coverage
We are planning to configure github actions and jest coverage to monitor the code coverages for backend development. Due to the characteristics of Jetpack Compose, unit tests are not suitable, so they are replaced by 62 UI tests in the integration test phase 

### Test Result
<img width="754" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/58476210/5a10b319-119f-40a7-ae00-af9a974cf23d">
<img width="287" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/58476210/3cc4a2c9-79c1-4e3f-9c03-b6c1de369ac8">


