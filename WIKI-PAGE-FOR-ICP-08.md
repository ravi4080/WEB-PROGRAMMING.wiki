## WIKI FOR ICP 8

* ICP Group 32
* Name : Ravi Krishna Teja Dachepalli
* Email : rdbgm@umsystem.edu

## My partner 

* Partner Name : Manoj Desetty
* Partner Email: mdkmy@umsystem.edu
* Partner Repository:https://github.com/UMKC-APL-WebMobileProgramming/ICP8-Manojdesetty.git


## My Report ,Source code and video links :

* Github Link: [PRIVATE REPO](https://github.com/UMKC-APL-WebMobileProgramming/ICP8-Manojdesetty.git)

* Video Link: [VIDEO LINK](https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=fb3a1062-6577-4565-80ef-adcc0067a1b8)

* Wiki Link: [WIKI PAGE FOR ICP 08](https://github.com/ravi4080/WEB-PROGRAMMING/wiki/WIKI-PAGE-FOR-ICP-08)
<br>
<br>

### Developing simple login applications for android
<br>
Following URL works as guide for installing Android Studio <br>
Install Android Studio [Android Studio](https://developer.android.com/studio/index.html)
<br>


### Task-01
* Create a basic login application
* Create the 'Login' button on the login screen
* When clicked on the 'Login' button, the screen should navigate to the welcome screen if the login credentials are valid. 
* Otherwise, the app should display an appropriate message to the user
* Create the 'LOGOUT' button on the welcome screen
* When clicked on the 'LOGOUT' button, the screen should navigate to the login screen 

**We have followed the steps given in the Lesson plan to complete this ICP.**<br>


Following are the code snippets extracted after making the necessary changes.<br>
**Code Snippets:** <br>

1. Following snippet shows where to give permissions to enable internet in AndroidManifest.xml and also to link up the navigation page to the main page.
![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/MOBILE-2021/ICP-08/Screen%20Shot%202021-10-23%20at%201.03.10%20AM.png)
1. Following code snippet refers to the MainActivity.java where the we have written the logic. i.e, to navigate to the next page when Login button is clicked after entering the correct credentials.![main](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/MOBILE-2021/ICP-08/Screen%20Shot%202021-10-23%20at%201.02.25%20AM.png)

1. Following code snippet refers to the NewActivity.java where this contains the logic for the second page which will be navigated by user once after clicking login page. This contains logic to logout from the account.![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/MOBILE-2021/ICP-08/Screen%20Shot%202021-10-23%20at%201.02.10%20AM.png)

1. Following code snippet displays the layout design of the main page. Here, we can edit all the properties of the html components like button, textbox, textfield, etc., As this task belongs to login activity, we will have an option to select the "Login Activity" page layout while creating new application. However, there will be only few default page layouts which are generally used in android applications.![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/MOBILE-2021/ICP-08/Screen%20Shot%202021-10-23%20at%201.02.51%20AM.png)

1. Following page is related to "new_activity" page where we have setup for navigation when user logins with correct credentials.![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/MOBILE-2021/ICP-08/Screen%20Shot%202021-10-23%20at%201.03.01%20AM.png) 

### Output Screens of Mobile Application
1. Following image displays the initial login page without credentials
![one](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/MOBILE-2021/ICP-08/Screen%20Shot%202021-10-23%20at%201.04.23%20AM.png)
1. Following image displays the login page when credentials entered
![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/MOBILE-2021/ICP-08/Screen%20Shot%202021-10-23%20at%201.04.38%20AM.png)
1. Following image displays the navigated page once after entering correct login credentials and clicking LOGIN button. This page displays **Login Successful** message.
![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/MOBILE-2021/ICP-08/Screen%20Shot%202021-10-23%20at%201.04.42%20AM.png)
1. Following image displays the error message if wrong credentials are entered
![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/MOBILE-2021/ICP-08/ERRORMSG.png)
5. Following page displays the initial login page when LOGOUT button is clicked.
![one](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/MOBILE-2021/ICP-08/Screen%20Shot%202021-10-23%20at%201.04.23%20AM.png)


