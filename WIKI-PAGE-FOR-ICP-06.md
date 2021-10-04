Github Link: [GIT PRIVATE REPO](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-ravi4080.git)

Video Link: [VIDEO](https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=645d2d1f-7362-49e8-bd03-adb7005f2acb)

Wiki Link: [WIKI PAGE](https://github.com/ravi4080/WEB-PROGRAMMING/wiki/WIKI-PAGE-FOR-ICP-06)

***


In this ICP6, 
 
We learn introduction to routers, services, HTTP, and RESTful APIs in Angular. We will be using 2 APIs called Foursquare and EDAMAM in our application.

* Foursquare API: 

  Sign-up an account to use API (https://foursquare.com/developers/apps)
  
  Use the client id and client secret for the API request that you make.
  
  The following screenshot displays the id and secret key of a user after creating the respective account.
![FOURSQAURE](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-ravi4080/blob/main/DOCUMENTATION/Screenshot%20(433)_LI.jpg)




* EDAMAM API: 

  Sign-up an account to use API (https://developer.edamam.com/edamam-docs-recipe-api)

  Use Recipe Search API
  
  Use the App id and Application Keys for the API request that you make.

  The following screenshot displays the id and secret key of a user after creating the respective account.
![EDAMAM](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-ravi4080/blob/main/DOCUMENTATION/Screenshot%20(431)_LI.jpg)



* To run the application, navigate through the source folder in command prompt and run "ng-serve --open"

* This command will redirect to the output page and you can go for manual testing.
![CMD](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/WEB-2021/WEB-ICP-06/DOCUMENTATION/Screenshot%20(435).png)


***
**Task 1**

* Create an application in Angular using EDAMAM API to search and display recipes

* UI displays recipes name, serving size, calories, diet type, and list of ingredients

**Task 2**

* Create an application in Angular using Foursquare API to display nearby restaurants

* UI displays restaurant name, location, and link to map

***

Code: <br>
Changes made in UI
![UI](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/WEB-2021/WEB-ICP-06/DOCUMENTATION/Screenshot%20(427).png)<br><br><br>

![UI](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/WEB-2021/WEB-ICP-06/DOCUMENTATION/Screenshot%20(428).png)

Changes made in Search recipe component
![code](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/WEB-2021/WEB-ICP-06/DOCUMENTATION/Screenshot%20(429).png)<br><br><br>

Following are the two if statements where I have inserted the code part that is required to bridge API calls from the respective API's
![if](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/WEB-2021/WEB-ICP-06/DOCUMENTATION/Screenshot%20(430).png)


**Output:**
![OUT](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/WEB-2021/WEB-ICP-06/DOCUMENTATION/Screenshot%20(422).png)<br><br><br>
**Output displayed when both location and recipe are given as input.**<br><br>
![OUT](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/WEB-2021/WEB-ICP-06/DOCUMENTATION/Screenshot%20(424).png)<br><br><br>
![OUT](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/WEB-2021/WEB-ICP-06/DOCUMENTATION/Screenshot%20(425).png)<br><br><br>
**Output displayed when recipe is given as input**<br><br>
![OUT](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/WEB-2021/WEB-ICP-06/DOCUMENTATION/Screenshot%20(426).png)<br><br><br>


**The user can navigate by clicking on the link to view the recipe.**<br><br>
![recipe](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/WEB-2021/WEB-ICP-06/DOCUMENTATION/Screenshot%20(436).png)
![recipe](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/WEB-2021/WEB-ICP-06/DOCUMENTATION/Screenshot%20(437).png)

**The user can navigate directly to the maps on click to view the distance.**<br><br>
![maps](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/WEB-2021/WEB-ICP-06/DOCUMENTATION/Screenshot%20(434).png)





