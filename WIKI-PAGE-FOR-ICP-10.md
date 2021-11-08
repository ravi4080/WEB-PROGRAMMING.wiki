# WIKI FOR ICP 10

* ICP Group 32
* Name: Ravi Krishna Teja Dachepalli
* Email: rdbgm@umsystem.edu

## My partner 

* Partner Name : Manoj Desetty
* Partner Email: mdkmy@umsystem.edu
* Partner Repository: [PRIVATE REPO](https://github.com/UMKC-APL-WebMobileProgramming/ICP10-Manojdesetty)


## My Report ,Source code and video links :

* Github Link: [PRIVATE REPO](https://github.com/UMKC-APL-WebMobileProgramming/ICP10-ravi4080.git)

* Video Link: [VIDEO LINK](https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=8f7c0f55-00e7-43f8-8e5d-adda00154618)

* Wiki Link: [WIKI PAGE FOR ICP 10](https://github.com/ravi4080/WEB-PROGRAMMING/wiki/WIKI-PAGE-FOR-ICP-10)

### Programming Elements:
RESTful Services, ListView, Adapter, Recycling, Multi-Threading, and Async Task
### Task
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

The following Code Snippet refers to **TODO4** EarthquakeActivity.java, which contains the logic i.e., to create a new intent that views the earthquake URI. Here, we send the intent to launch a new activity.
```
`Intent intent = new Intent(Intent.ACTION_VIEW);`
                `intent.setData(earthquakeUri);`
                `startActivity(intent);`
```
![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/MOBILE-2021/ICP-10/Documentation/activityjava1.png)
![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/MOBILE-2021/ICP-10/Documentation/activitjava2.png)
![java3](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/MOBILE-2021/ICP-10/Documentation/activityjava3.png)

The following image displays the **TODO5** in AndroidManifest.xml where we add internet permissions.
![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/MOBILE-2021/ICP-10/Documentation/manifesttodo.png)

## Output Screens of Mobile Application

1. The following image displays the Main Screen of the application which gives a list of earthquakes.

![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/MOBILE-2021/ICP-10/Documentation/OP1.png)

1. The following image displays the screen when clicked on the Earthquake and is directed to the USGS web page, which contains further information about the selected earthquake. 

![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/MOBILE-2021/ICP-10/Documentation/OP2.png)

1. The following image displays further information on the selected Earthquake.

![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/MOBILE-2021/ICP-10/Documentation/OP3.png)

