# WIKI FOR ICP 9

* ICP Group 32
* Name: Ravi Krishna Teja Dachepalli
* Email: rdbgm@umsystem.edu

## My partner 

* Partner Name : Manoj Desetty
* Partner Email: mdkmy@umsystem.edu
* Partner Repository:


## My Report ,Source code and video links :

* Github Link: [PRIVATE REPO]()

* Video Link: [VIDEO LINK]()

* Wiki Link: [WIKI PAGE FOR ICP 08]()

### Developing food ordering applications for Android
### Task-01
Understand the starter code for ordering coffee and make a simple mobile application to order a pizza with the following requirements.
* The main activity should look as below (make suitable changes for the pizza ordering app!).
* Add two more options for the toppings. 
* Create the 'ORDER' and 'SUMMARY' buttons beside each other
* When clicked on the 'SUMMARY' button, the summary should display in a new activity in a List View
* When clicked on the 'GO TO ORDER' button, the screen should navigate back to the order screen.
* When clicked on the 'ORDER' button, the option to send an email with the summary of the order should be displayed as follows 

**We have followed the steps given in the Lesson plan to complete this ICP.**<br>


Following are the code snippets extracted after making the necessary changes.<br>
**Code Snippets:** <br>

1. Following snippet shows were to give permissions to enable internet in AndroidManifest.xml and also to link up the navigation page to the main page.
![]()
1. Following code snippet refers to the MainActivity.java where the we have written the logic. i.e, to navigate to the next page when Login button is clicked after entering the correct credentials.![main]()

1. Following code snippet refers to the NewActivity.java where contains the logic for the second page which will be navigated by user once after clicking login page. This contains logic to logout from the account.![]()

1. Following code snippet displays the layout design of the main page. Here, we can edit all the properties of the html components like button, textbox, textfield, etc., As this task belongs to login activity, we will have an option to select the "Login Activity" page layout while creating new application. However, there will be only few default page layouts which are generally used in android applications.![]()

1. Following page is related to "new_activity" page where we have setup for navigation when user logins with correct credentials.![]() 

### Output Screens of Mobile Application
1. Following image displays the initial login page without credentials
![one]()
1. Following image displays the login page when credentials entered
![]()
1. Following image displays the navigated page once after entering correct login credentials and clicking LOGIN button. This page displays **Login Successful** message.
![]()
1. Following image displays the error message if wrong credentials are entered
![]()
5. Following page displays the initial login page when LOGOUT button is clicked.
![one]()


