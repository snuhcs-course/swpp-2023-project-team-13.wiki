# Project Name : 푸렌드(Fooriend)

### Document Revision History

- 8/10/2023, Rev. 1.0

## Table Of Contents.

- Project Abstract
- Customer
- Competitive Landscape
- Functional Requirements
- Non-functional Requirements
- User Interface Requirements

# Project Abstract

In a world with meaningless 5-star restaurant ratings where restaurant recommendation apps are filled with advertisements, consumers have lost trust in reviews. However, people are willing to visit restaurants recommended by their friends. Fooriend recreates the experience of recommending restaurants to friends as a service. In Fooriend, users can check the reviews left by their friends on the map. Fooriend provides a quick summary of reviews about the restaurant by automatically dividing the reviews as positive or negative. Users can leave reviews of the restaurant they visited and can collect these reviews to create their own restaurant map. Also, when users leave reviews, they can add a photo of the receipt to certify that they have visited the restaurant. This authentication ensures the reliability of the review. Just by sharing maps of restaurants with each other, networking is possible through the daily act of recommending restaurants, and everyone can become famous restaurant-recommend influencers as in Foodinko. Fooriend wants to solve the problem of unreliable reviews caused by restaurant advertisements with the keyword “connection”.

# Customer

Specific Customer

- People who are tired of existing recommendation services(e.g. Baedal Minjok, Mangoplate, etc.) and willing to receive trustworthy restaurant recommendations based on the certain location
General Customer
- People who want to share restaurant reviews and photos with their peer group as a function of SNS

# Competitive Landscape

| service | Mangoplate | Foodinko | Kakaomap | Fooriend |
| --- | --- | --- | --- | --- |
| Reliability of Reviews | △ | O | X | O |
| Own Map | △ | X | O | O |
| Writing/Sharing reviews | △ | X | △ | O |

# Funcitional Requirements

## Use Cases

### Sign up page

| Goal | new account creation for user who does not have an account |
| --- | --- |
| Feature | Sign up |
| Actor | Who wants to see a reliable restaurant review of an acquaintance |
| Precondition | The user is not registered |
| Trigger | The user clicks on “Sign up” button |
| Scenario | 1. The user fills up ‘nickname’, ‘ID’, ‘password’, ‘password confirm’ fields and clicks on “next” button<br>2. The user fills up ‘phonenumber’ field to find friends on Fooriend and clicks on “Sign up” button<br> |
| Exceptions | 1a. ID already exists<br>1a.1. show “account already exist” & deny create a new account<br>1b. Password and password confirm fields do not match <br>1b.1 show “password and password confirm do not match” & deny create a new account<br>2a. Phone number field is not written in the right format<br>2a.1. show “The mobile phone number form is not correct & deny create a new account<br>1c. & 2b. The user clicks on “next” or “Sign up” button without filling all the fields<br>1c.1 & 2b.1 show “Fill in the required items” & deny create a new account<br> |
| Acceptance Test | When the user fills all the fields correctly and clicks on “Sign up” button, a toast message “sign up success” is displayed and the user is redirected to “Login page” |

### Login page

| Goal | Login of a user with an account |
| --- | --- |
| Feature | Log in |
| Actor | Who wants to see a reliable restaurant review of an acquaintance |
| Precondition | The user is registered |
| Trigger | The user enters ID, password and clicks on “Login” button |
| Scenario | 1. The user fills in ID and password fields<br>2. The user clicks on “Login” button |
| Extensions(error scenarios) | 1a. The user enters an unregistered <br>1a.1. ID show “Account is not registered”<br>1b. Password input does not match with the registered password of the input ID <br>1b.1. show “Please check your account or password”<br>2a. The user enters invalid password repeatedly<br>2a.1. show “Try again in a moment” and stop login option for 1 minute |
| Acceptance Test | When the user enters the correct ID, password and clicks on “Login” button, a toast message “login success” is displayed and the user is redirected to “Home page” |

### Home page

| Goal | check out the restaurants reviewed by your friends on the map |
| --- | --- |
| Feature | Map search |
| Actor | Who wants to move the area on the map or wants to search for restaurants |
| Precondition | he restaurant is on (Naver) map |
| Trigger | The user clicks on the Home tab on the bottom or is on the Home page, and clicks on the search tab at the top |
| Scenario | 1. The user clicks on the search bar at the top and enters a name or an address of a restaurant<br>2. A pin of the corresponding restaurant or address is created on the map and the map moves so that the pin is on the center of the map |
| Extensions(error scenarios) | 1a. The user enters the name of the restaurant which is not on the map<br>1a.1 new restaurant registration<br>1b. The name of the restaurant is English or ambiguous<br>1b.1 follow the api of the Naver map |
| Acceptance Test | The pin is created first on the map and then the map moves so that the pin is placed on the center of the map |

### Feature: Friend checklist

| Goal | Search users |
| --- | --- |
| Actor | Who wants to overlay maps of fooriends’ on one’s map |
| Precondition | There is a fooriend on the user’s fooriend list. |
| Trigger | The user clicks on “fooriend” icon on the bottom right. |
| Scenario | 1. When the user clicks on “fooriend” icon, list of all fooriend is poped up.<br>2. On the list, the names of fooriends and a square checkbox are displayed next to each of them.<br>3. When the user checks each box, that fooriend’s reviews are overlaid/un-overlaid as a pin on the user’s map in the Home page.<br>4. The user can search the name of a fooriend by using the search box at the top of the list.<br>5. When the user clicks on the pin, the user is redirected to the “Restaurant detail page” of that restaurant. |
| Extensions (error scenarios) | 2a. The user searched for the name which is not registered as fooriend.<br>2a.1. System shows a “please enter valid fooriend name” message to the user. |
| Acceptance Test | When the user checks a box, that fooriend’s reviews are overlaid on the user’s map as a pin. |

### Search Page

- Feature: See reviews

| Goal | See random reviews made by all users |
| --- | --- |
| Actor | Who wants to see a review. |
| Precondition | There is a review. |
| Trigger | The user clicks on “Search” tab on the bottom. |
| Scenario | 1. The representative photos of the reviews made by users are arranged randomly in the form of a checkerboard pattern.<br>2. When the user clicks a photo, the user is redirected to “Review page” of that review. |
| Extensions (error scenarios) | None |
| Acceptance Test | When the user clicks “Search” tab, he/she can see photos of randomized reviews made by users. |

- Feature: Search fooriend

| Goal | Search users |
| --- | --- |
| Actor | Who wants to see other’s profile. |
| Precondition | - |
| Trigger | The user clicks on search bar at the top. |
| Scenario | 1. The user clicks on the search bar at the top and enters a name of a user.<br>2. When the user successfully finds the user and clicks his/her name, the user is redirected to “Fooriend page”. |
| Extensions (error scenarios) | 1a. The user enters the name of the user which is not registered.<br>1a.1. System shows a “please enter valid user name” message to the user. |
| Acceptance Test | When the user clicks on the search bar and enters the name of a fooriend correctly, the user can see the profile of that fooriend. |

### Restaurant detail page

- Feature: Show information about a restaurant

| Goal | See detailed information about a restaurant |
| --- | --- |
| Actor | Who wants to see detailed information about a restaurant. |
| Precondition | The restaurant and its information is on the map. |
| Trigger | The user clicks the name of the restaurant on the “Review page” or clicks on a pin of a particular restaurant on the map. |
| Scenario | 1. The page displays the information of a restaurant such as operating hours, address, menus, photos, and reviews.<br>2. Photos are displayed at the top of the center and other information is displayed in the middle.<br>3. Reviews are divided into positive and negative reviews about the restaurant, and by default, positive reviews are displayed on the screen.<br>4. The total number of reviews of each type is also displayed on the tab.<br>5. When the user clicks either a positive or a negative review tab, that type of reviews are displayed as a list.<br>6. When the user clicks the “리뷰 남기기" button, the user is redirected to “Write review page”.<br>7. When the user clicks on a profile of another user who wrote a review, the user is redirected to “Fooriend page”. |
| Extensions (error scenarios) | None |
| Acceptance Test | The user should see detailed information about the restaurant and see reviews which are divided into positive/negative reviews. |

### Review page

- Feature: Show a review

| Goal | See detailed review |
| --- | --- |
| Actor | Who wants to see a review. |
| Precondition | There is a review. |
| Trigger | The user clicks the photo of a particular review on “Search page” or on “My page” or “Fooriend page”. |
| Scenario | 1. Photos of the review are displayed in the center.<br>2. Texts of the review are displayed at the bottom.<br>3. When the user clicks the name of the restaurant, the user is redirected to the “Restaurant detail page”.<br>4. When the user clicks the left arrow button on the top-left, the user is redirected to the previous page. |
| Extensions (error scenarios) | None |
| Acceptance Test | The user should see photos and texts of the review. |

### Write review page

- Feature: Write a review

| Goal | Write a review |
| --- | --- |
| Actor | Who wants to write a review. |
| Precondition | - |
| Trigger | The user clicks on “리뷰등록” button. |
| Scenario | 1. The user can add photos of the food.<br>2. The user can enter the review text with a maximum of 140 characters.<br>3. If a user adds a photo of a receipt, he/she can receive a “Verified Review” badge.<br>4. The user can register a review by clicking the “리뷰등록" button.<br>5. When the user clicks the “x” button on the top-right, the content disappears and the user is redirected to the previous page. |
| Extensions (error scenarios) | 4a. The user clicks on “리뷰등록" button without entering the review text.<br>4a.1. System shows a “enter text” message to the user. |
| Acceptance Test | When the user fill the text field and click “리뷰등록" button, the review is registered. |

### Fooriend page

- Feature: Fooriend review

| Goal | See reviews of fooriends |
| --- | --- |
| Actor | Who wants to see reviews of a fooriend. |
| Precondition | The user has searched a fooriend by his/her id. |
| Trigger | The user clicks the profile of a fooriend. |
| Scenario | 1. The profile photo and short information(total number of reviews that the fooriend made, total number of followers) about a fooriend and a “follow” button are displayed at the top.<br>2. The representative photos of the review made by the fooriend are arranged in the order of recent uploads in a checkerboard pattern.<br>3. When the user clicks “follow” button, the fooriend is added to the fooriend list of the user.<br>4. When the user clicks a photo, the user is redirected to “Review page” of that review. |
| Extensions (error scenarios) | None |
| Acceptance Test | 1. The user should see representative photos of reviews made by the fooriend. |

### My page

- Feature: My reviews

| Goal | See my reviews |
| --- | --- |
| Actor | Who wants to see one’s reviews |
| Precondition | The user is logged in. |
| Trigger | The user clicks on "My" tab on the bottom. |
| Scenario | 1. The profile photo and short information(total number of reviews that the user made, total number of followers) about the user is displayed at the top.<br>2. The representative photos of the reviews made by the user are arranged in the order of recent uploads in a checkerboard pattern.<br>3. When the user clicks a photo, the user is redirected to “Review page” of that review. |
| Extensions (error scenarios) | 1a. The login token has expired<br>1a.1 Redirect the user to the login page |
| Acceptance Test | 1. The user should see photos of all reviews made by oneself. |

- Feature: My information

| Goal | See/edit my information |
| --- | --- |
| Actor | Who wants to edit information about oneself. |
| Precondition | The user is logged in. |
| Trigger | The user clicks on setting icon on "My page". |
| Scenario | 1. The page displays the information of the user (name, phonenumber)<br>2. When the user clicks on "Edit" button, the user can update his/her information.<br>3. When the user clicks on "Change Password" button, the user can change his/her password. |
| Extensions (error scenarios) | 1a. The login token has expired<br>1a.1 Redirect the user to the login page<br>3a. The password does not match with the validation crietria<br>3a.1 Inform user about the validation crietria, and block from changing password until he/she satisfies the crietria |
| Acceptance Test | 1. When the user updates his/her information, then the user should see the updated information on "My information" page.<br>2. When the user updates the password, the user should log in with the changed password, and should not log in with the previous one. |

# User Stories

As an user looking for a nearby restaurant, I want to see a reliable review, so the restaurant choice doesn't fail.

- **Acceptance Criteria**
    - Given I sign up the fooriend app,
    - When I logged into the app,
    - Then I should see pins representing my friends' reviewed restaurants.

As a hungry person, I want to see a quick review or the restuarant reviews, so that I can check the information of the resturant quickly.

- **Acceptance Criteria**
    - Given I am on a restaurant's page in the Fooriend,
    - When I look at the review section
    - When I look at the review section,
    Then I should see a summarized view indicating the overall sentiment about the restaurant

As a reviewer, I want to authenticate my reviews, so that they are seen as reliable and genuine by other users.

- **Acceptance Criteria**
    - Given I am writing a review for a restaurant in Fooriend,
    - When I attach a photo of my receipt or other proof of my visit,
    - Then my review should be posted with a verified badge indicating my authenticity

As a food enthusiast, I want to share my restaurant recommendations, so that my friends can benefit from my experiences.

- **Acceptance Criteria**
    - Given I am on my 'My Reviewed Restaurants' map in Fooriend,
    - When I send a link or invite friends directly.
    - Then my friends can visit my app to see my recommendations.

As a diner, I want to have a personal compilation of my restaurant reviews, so that I can easily recall and revisit my favorite dining moments.

- **Acceptance Criteria**
    - Given I am on Fooriend and have previously written multiple reviews,
    - When I go to My Tab,
    - Then I should see a list of all the restaurants I have reviewed, enabling me to reminisce and plan future visits.

# User Interface Requirements
![Untitled-2023-10-07-2030](https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/58476210/683c986b-4771-4095-bbab-1bd502171265)

