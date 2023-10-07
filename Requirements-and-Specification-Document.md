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
|service|Mangoplate|Foodinko|Kakaomap|Fooriend|
|---|---|---|---|---|
|Reliability of Reviews|△|O|X|O|
|Own Map |△|X|O|O|
|Writing/Sharing reviews|△|X|△|O|

(service)                   	Mangoplate           Foodinko           Kakaomap            Fooriend
reliability of reviews              △                   O                  X                   O
own map                  	    △                   X                  O                   O
writing/sharing reviews             △                   X                  △                   O

# Funcitional Requirements
## Use Cases
### Sign up page
* Feature: Sign up
* Actor: Who wants to see a reliable restaurant review of an acquaintance.
* Precondition: The user is not registered.
* Trigger: The user clicks on “Sign up” button.
* Scenario: 
1. The user fills up ‘nickname’, ‘ID’, ‘password’, ‘password confirm’ fields and clicks on “next” button.
2. The user fills up ‘phonenumber’ field to find friends on Fooriend and clicks on “Sign up” button.
* Exceptions:
1. ID already exists.
2. Password and password confirm fields do not match.
3. Phone number field is not written in the right format.
4. The user clicks on “next” or “Sign up” button without filling all the fields.
* Acceptance Test:
1. When the user fills all the fields correctly and clicks on “Sign up” button, a toast message “sign up success” is displayed and the user is redirected to “Login page”.


### Login page
* Feature: Log in
* Actor:  Who wants to see a reliable restaurant review of an acquaintance.
* Precondition: The user is registered.
* Trigger: The user enters ID, password and clicks on “Login” button. 
* Scenario:
1. The user fills in ID and password fields.
2. The user clicks on “Login” button.
* Exceptions:
1. The user enters an unregistered ID.
2. Password input does not match with the registered password of the input ID.
3. The user enters invalid password repeatedly.
* Acceptance Test:
1. When the user enters the correct ID, password and clicks on “Login” button, a toast message “login success” is displayed and the user is redirected to “Home page”.


### Home page
* Feature: Map search
* Actor: Who wants to move the area on the map or wants to search for restaurants.
* Precondition: The restaurant is on (Naver) map.
* Trigger: The user clicks on the Home tab on the bottom or is on the Home page, and clicks on the search tab at the top.
* Scenario:
1. The user clicks on the search bar at the top and enters a name or an address of a restaurant.
2. A pin of the corresponding restaurant or address is created on the map and the map moves so that the pin is on the center of the map.
* Exceptions:
1. The user enters the name of the restaurant which is not on the map.
2. Map api does not work.
3. The name of the restaurant is English or ambiguous.
* Acceptance Test:
1. The pin is created first on the map and then the map moves so that the pin is placed on the center of the map.


### Feature: Friend checklist
* Actor: Who wants to overlay maps of fooriends’ on one’s map
* Precondition: There is a fooriend on the user’s fooriend list.
* Trigger: The user clicks on “fooriend” icon on the bottom right.
* Scenario:
1. When the user clicks on “fooriend” icon, list of all fooriend is poped up.
2. On the list, the names of fooriends and a square checkbox are displayed next to each of them.
3. When the user checks each box, that fooriend’s reviews are overlaid/un-overlaid as a pin on the user’s map in the Home page. 
4. The user can search the name of a fooriend by using the search box at the top of the list.
5. When the user clicks on the pin, the user is redirected to the “Restaurant detail page” of that restaurant.
* Exception:
1. The user searched for the name which is not registered as fooriend.
* Acceptance Test:
1. When the user checks a box, that fooriend’s reviews are overlaid on the user’s map as a pin.


### Search Page 
* Feature: See reviews of fooriend
* Actor: Who wants to see reviews of fooriend
* Precondition: There is a fooriend on the user’s fooriend list.
* Trigger: The user clicks on “Search” tab on the bottom. 
* Scenario:
1. The representative photos of the reviews made by all fooriends are arranged in the order of recent uploads in the form of a checkerboard pattern. 
2. When the user clicks a photo, the user is redirected to “Review page” of that review. 
* Exceptions: None
* Acceptance Test:
1. When the user clicks “Search” tab, he/she can see photos of reviews made by fooriend.


* Feature: Search fooriend. 
* Actor: Who wants to see a profile of a fooriend.
* Precondition: -
* Trigger: The user clicks on search bar at the top.
* Scenario:
1. The user clicks on the search bar at the top and enters a name of a fooriend.
2. When the user successfully finds the fooriend and clicks his/her name, the user is redirected to “Fooriend page”. 
* Exceptions:
1. The user enters the name of the fooriend which is not registered.
* Acceptance Test:
1. When the user clicks on the search bar and enters the name of a fooriend correctly, the user can see the profile of that fooriend.


### Restaurant detail page
* Feature: Show information about a restaurant(operating hours, menus, photos, reviews, etc.)
* Actor: Who wants to see detailed information about a restaurant.
* Precondition: The restaurant and its information is on the map.
* Trigger: The user clicks the name of the restaurant on the “Review page” or clicks on a pin of a particular restaurant on the map.
* Scenario:
1. The page displays the information of a restaurant such as operating hours, address, menus, photos, and reviews.
2. Photos are displayed at the top of the center and other information is displayed in the middle.
3. Reviews are divided into positive and negative reviews about the restaurant, and by default, positive reviews are displayed on the screen.
4. The total number of reviews of each type is also displayed on the tab.
5. When the user clicks either a positive or a negative review tab, that type of reviews are displayed as a list.
6. When the user clicks the “리뷰 남기기" button, the user is redirected to “Write review page”.
7. When the user clicks on a profile of another user who wrote a review, the user is redirected to “Fooriend page”.
* Exceptions:
1. The information about the restaurant is invalid.
* Acceptance Test:
1. The user should see detailed information about the restaurant and see reviews which are divided into positive/negative reviews. 


### Review page
* Feature: Show a review
* Actor: Who wants to see a review.
* Precondition: There is a review.
* Trigger: The user clicks the photo of a particular review on “Search page” or on “My page” or “Fooriend page”.
* Scenario:
1. Photos of the review are displayed in the center.
2. Texts of the review are displayed at the bottom.
3. When the user clicks the name of the restaurant, the user is redirected to the “Restaurant detail page”.
4. When the user clicks the left arrow button on the top-left, the user is redirected to the previous page.
* Exceptions: None
* Acceptance Test:
1. The user should see photos and texts of the review.


### Write review page
* Feature: Write a review
* Actor: Who wants to write a review.
* Precondition: -
* Trigger: The user clicks on “리뷰등록” button.
* Scenario:
1. The user can add photos of the food.
2. The user can enter the review text with a maximum of 140 characters.
3. If a user adds a photo of a receipt, he/she can receive a “Verified Review” badge.
4. The user can register a review by clicking the “리뷰등록" button.
5. When the user clicks the “x” button on the top-right, the content disappears and the user is redirected to the previous page.
* Exceptions:
1. The user clicks on “리뷰등록" button without entering the review text.
* Acceptance Test:
1. When the user fill the text field and click “리뷰등록" button, the review is registered. 


### Fooriend page
* Feature: Fooriend review
* Actor: Who wants to see reviews of a fooriend.
* Precondition: -
* Trigger: The user clicks the profile of a fooriend.
* Scenario:
1. The profile photo and short information(total number of reviews that the fooriend made, total number of followers) about a fooriend and a “follow” button are displayed at the top. 
2. The representative photos of the review made by the fooriend are arranged in the order of recent uploads in a checkerboard pattern.
3. When the user clicks “follow” button, the fooriend is added to the fooriend list of the user. 
4. When the user clicks a photo, the user is redirected to “Review page” of that review. 
* Exceptions: None
* Acceptance Test:
1. The user should see representative photos of reviews made by the fooriend.

9. My page
* Feature: My reviews
* Actor: Who wants to see one’s reviews
* Precondition: The user is logged in.
* Trigger: The user clicks on "My" tab on the bottom.
* Scenario:
1. The profile photo and short information(total number of reviews that the user made, total number of followers) about the user is displayed at the top. 
2. The representative photos of the reviews made by the user are arranged in the order of recent uploads in a checkerboard pattern.
3. When the user clicks a photo, the user is redirected to “Review page” of that review. 
* Exceptions: None
* Acceptance Test:
1. The user should see photos of all reviews made by oneself.


* Feature: My information
* Actor: Who wants to edit information about oneself.
* Precondition: The user is logged in.
* Trigger: The user clicks on setting icon on "My page".
* Scenario:
1. The page displays the information of the user (name, phonenumber)
2. When the user clicks on "Edit" button, the user can update his/her information.
3. When the user clicks on "Change Password" button, the user can change his/her password.
* Exceptions: None
* Acceptance Test:
1. When the user updates his/her information, then the user should see the updated information on "My information" page.
2. When the user updates the password, the user should log in with the changed password, and should not log in with the previous one.

# User Stories
* Anyone looking for a nearby restaurant would like to see a reliable review. And hope the restaurant choice doesn't fail.
Given I am logged into the Fooriend,
When I open the home tab
Then I should see pins representing my friends' reviewed restaurants.
* Hungry people will want to see a summary of the restaurant reviews so that they can chekc the information about the restaurant quickly. 
Given I am on a restaurant's page in the Fooriend,
When I look at the review section,
Then I should see a summarized view indicating the overall sentiment about the restaurant.
* Those who post reviews will want to show that their reviews are reliable by authenticating with a receipt that they have been to the restaurant themselves.
Given I am writing a review for a restaurant in the Fooriend,
When I attach a photo of my receipt or other proof of my visit,
Then my review should be posted with a verified badge indicating my authenticity.
* People who enjoy eating will want to share their list of good restaurants. So they will want to communicate with their friends and have a good experience through their recommendation.
Given I am on my 'My Reviewed Restaurants' map in the Fooriend,
When I click on the 'Share' button,
Then I should be able to send a link or invite friends directly to view my recommendations.
* Those who enjoy eating will want to create their own collection of reviews of good restaurants. So they will want to make a list of restaurants that they have good memories of.
Given I am on the Fooriend and have previously written multiple reviews,
When I go to My Tab,
Then I should see a compilation of all the restaurants I have reviewed, allowing me to reminisce and revisit my favorite dining experiences.


# Non-Funcitional Requirements
<img width="468" alt="1" src="https://github.com/snuhcs-course/swpp-2023-project-team-13/assets/91879211/3220937d-4553-4597-8dc3-47462f39a41b">
