# WIKI FOR ICP 10

* ICP Group 32
* Name: Ravi Krishna Teja Dachepalli
* Email: rdbgm@umsystem.edu

## My partner 

* Partner Name : Manoj Desetty
* Partner Email: mdkmy@umsystem.edu
* Partner Repository: 


## My Report ,Source code and video links :

* Github Link: [PRIVATE REPO](https://github.com/UMKC-APL-WebMobileProgramming/ICP10-ravi4080.git)

* Video Link: [VIDEO LINK]()

* Wiki Link: [WIKI PAGE FOR ICP 09](https://github.com/ravi4080/WEB-PROGRAMMING/wiki/WIKI-PAGE-FOR-ICP-10)

### Programming Elements:
RESTful Services, ListView, Adapter, Recycling, Multi-Threading, and Async Task
### Task-01
**Earthquake Info App:** 
* Create a mobile application with the following requirements.1.The main activity should be a list of earthquakes with information as shown below
* On clicking any item Earthquake, the user must be directed to the USGS web page, which contains further information about the selected earthquake. 
* Follow all the three TODO instructions in the QueryUtils.java file and two more TODO instructions in the EarthquakeActivity.javafile and AndroidManifest.xml to complete the functionality

Following are the code snippets extracted after making the necessary changes.<br>
**Code Snippets:** <br>
## We have followed the steps in the lesson plan and source code for completing the ICP.

Following Code Snippets will explain clearly.
## Code Snippets:

Following Code, Snippets refers to the QueryUtils.java, which contains the logic for **TODO1, TODO2, TODO3**<br>
**TODO1:** Following is the code snippet to create a URL from the requestUrl string and make a GET request to it.
```
`url = new URL(requestUrl);`
`HttpURLConnection connection = (HttpURLConnection) url.openConnection();`
`connection.setRequestMethod("GET");`
```
**TODO2:** Following is the code snippet to read from the URL connection and store it as a string.<br>
 `connection.setRequestProperty("Accept", "application/json");`<br>

**TODO3:** Following is the code snippet to parse the jsonResponse string obtained from step 2 as per the requirement.
```
`try (InputStream stream = connection.getInputStream();`
                 `InputStreamReader reader = new InputStreamReader(stream);`
                 `BufferedReader buffer = new BufferedReader(reader)) {`
                `StringBuilder builder = new StringBuilder();`

                `String line;`
                `while ((line = buffer.readLine()) != null){`
                    `builder.append(line).append(System.lineSeparator());`
                `}`

                `JSONArray array = new JSONObject(builder.toString()).getJSONArray("features");`
                `for (int i = 0; i != array.length(); i++) {`
                    `JSONObject object = array.getJSONObject(i).getJSONObject("properties");`
                    `earthquakes.add(new Earthquake(object.getDouble("mag"),`
                            `object.getString("place"),`
                            `object.getLong("time"),`
                            `object.getString("url")));`
                `}`
            `}`
```
![query](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/MOBILE-2021/ICP-10/Documentation/queryjava1.png)
![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/MOBILE-2021/ICP-10/Documentation/queryjava2.png)

The following Code Snippet refers to EarthquakeActivity.java, which contains the logic i.e., to create a new intent that views the earthquake URI. Here, we send the intent to launch a new activity.
```
`Intent intent = new Intent(Intent.ACTION_VIEW);`
                `intent.setData(earthquakeUri);`
                `startActivity(intent);`
```
![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/MOBILE-2021/ICP-10/Documentation/activityjava1.png)
![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/MOBILE-2021/ICP-10/Documentation/activitjava2.png)
![java3](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/MOBILE-2021/ICP-10/Documentation/activityjava3.png)

Following code, the snippet displays the layout design of the main page(Order Page). As this task belongs to the order activity, we will have an option to select the "Empty Activity" page layout while creating a new application. Here, we can add and edit all the properties of the HTML components like buttons, textbox, text fields, checkboxes in the layout. However, there will be available only a few default page layouts that are generally used in android applications.

![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/MOBILE-2021/ICP-09/Documentation/design1.png)
![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/MOBILE-2021/ICP-09/Documentation/design2.png)

1. The following page is related to the "activity_summary" page where we have set up for viewing the List of Order and buttons for Placing an Order(Which redirects it for sending an Email with Order Summary) and Go To Order(which navigates to it the main screen i.e., Order Page).

![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/MOBILE-2021/ICP-09/Documentation/summarydesign1.png)
![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/MOBILE-2021/ICP-09/Documentation/summarydesign2.png)

## Output Screens of Mobile Application

1. The following image displays the Main Screen(Order Page) of an Application(Get Pizza).

![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/MOBILE-2021/ICP-09/Documentation/outputpic1.png)

1. The following image displays how the user can add toppings(checkboxes).

![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/MOBILE-2021/ICP-09/Documentation/outputpic2.png)

1. The following image displays the Email which contains the order summary when clicked on the Place Order button.

![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/MOBILE-2021/ICP-09/Documentation/outputpic3.png)

1. The following images display the Order Page which is redirected when the user clicked on the Go To Order button.

![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/MOBILE-2021/ICP-09/Documentation/outputpic3.png)