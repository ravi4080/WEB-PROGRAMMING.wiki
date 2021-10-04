Github Link: 

Video Link: 

Wiki Link:

***


In this ICP6, 
 
We learn introduction to routers, services, HTTP, and RESTful APIs in Angular. We will be using 2 APIs called Foursquare and EDAMAM in our application.

* Foursquare API: 

  Sign-up an account to use API (https://foursquare.com/developers/apps)
  
  Use the client id and client secret for the API request that you make.

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-athungathurthy/blob/main/documentation/1.PNG)

* EDAMAM API: 

  Sign-up an account to use API (https://developer.edamam.com/edamam-docs-recipe-api)

  Use Recipe Search API
  
  Use the App id and Application Keys for the API request that you make.

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-athungathurthy/blob/main/documentation/2.PNG)

* To run the application, navigate through the source folder in command prompt and run ng-serve

* Application will open the browser to http://localhost:4200/home where you can view page

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-athungathurthy/blob/main/documentation/cmd.PNG)

***
**Task 1**

* Create another application in Angular using EDAMAM API to search and display recipes

* UI displays recipes name, serving size, calories, diet type, and list of ingredients

**Task 2**

* Create an application in Angular using Foursquare API to display nearby restaurants

* UI displays restaurant name, location, and link to map

***

Code: 


Output:



**Routing Module:**

Code:

Using the Routing Module and router link the navigation is done between different pages.



**Recipe Search Page:**

HTML elements are looped over the list of data that is received as a response from the endpoint.



Output: 


The user can navigate directly to the maps on click to view the distance.



The user can navigate by clicking on the link to view the recipe.


