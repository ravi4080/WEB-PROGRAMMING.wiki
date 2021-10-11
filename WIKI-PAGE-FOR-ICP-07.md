## ICP 7

*  ICP Group 32
* Name : Ravi Krishna Teja Dachepalli
* Email : rdbgm@umsystem.edu

## My partner 

* Partner Name : Manoj Desetty
* Partner Email: mdkmy@umsystem.edu
* Partner Repository:https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty

## My Report ,Source code and video links :

* Github Link: [PRIVATE REPO](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-ravi4080)

* Video Link: [VIDEO](https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=b22c4d4d-ad40-498e-ac19-adbd01191658)

* Wiki Link: [WIKI FOR ICP-07](https://github.com/ravi4080/WEB-PROGRAMMING/wiki/WIKI-PAGE-FOR-ICP-07)

### Topic: MEAN Stack
In this ICP, there is a task that we have to add two functionalities DELETE and UPDATE functions in the Library Management System.

### MongoDB
Install the latest version of MongoDB and set the path in the environment variables. Then connect to the MongoDB Compass. Using MongoDB Compass, we can access the data and also apply CRUD operations directly from there. <br><br>
![ENV](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-ravi4080/blob/main/Documentation/ENV.png)

**Steps to SetUp MongoDB: <br>**
Install MongoDB using https://www.mongodb.com/try/download/community
1. Follow the default steps to install
1. Open the MongoDB folder > Server > 5.0 > bin  **->**
1. Double click on mongod.exe to connect to the database 
1. Open the MongoDB Compass and enter the connection path that we use in our node(app.js).
1. Click on connect and then we can see the DB and the collections.<br><br>
![APPJS](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-ravi4080/blob/main/Documentation/InkedAPPJSURLCONNECTION_LI.jpg) <br><br>
![DB](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-ravi4080/blob/main/Documentation/DBNODATA.png)

_**MongoDB Compass with established connection**_

**Book.js** <br>
The node is used to connect to the database and accepts all the requests one-by-one from a client and based on the path, the response is sent to the client.

The following screenshot shows the book.js code where I have added the code part for DELETE and UPDATE functions.<br>
Book.js can be found in the module routes

![APPJS](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-ravi4080/blob/main/Documentation/APPJSCODE.png)

**Output before adding a book to the system**
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-ravi4080/blob/main/Documentation/MAINOP.png)


### Following are the code snippets for the main components in the Library Management System. These are: book, book-edit, and book-delete

### book component
In this component, we can add a book to the database and save it through the HTML for submission by the user. After user submission, there will be an API call and this data will be saved in the database.
![BOOKHTML](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-ravi4080/blob/main/Documentation/BOOKHTML.png)<br><br><br>

**Output**
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-ravi4080/blob/main/Documentation/ADDSCREEN.png)
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-ravi4080/blob/main/Documentation/CREATEBOOK.png)
![BOOK](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-ravi4080/blob/main/Documentation/BOOKSAVED1.png)

### book-edit component
Once saving a book into the database, the user is able to edit the details of the book by clicking on the edit button. This functionality is attached with the book-edit component.

![bookedithtml](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-ravi4080/blob/main/Documentation/BOOKEDITHTML.png)<br><br>
![bookeditts](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-ravi4080/blob/main/Documentation/BOOKEDITTS.png)
**Output**
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-ravi4080/blob/main/Documentation/BOOKDETAILS.png)

### book-details component
This component enables the user to delete a book from the database. This deletion is done with the unique id matching in the datbse and user required record.<br><br>
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-ravi4080/blob/main/Documentation/BOOKDETAILSHTML.png)<br><br>
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-ravi4080/blob/main/Documentation/BOOKDETAILTS.png)

### UI CHANGES
![UI](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-ravi4080/blob/main/Documentation/UICHANGE.png)
![CSS](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-ravi4080/blob/main/Documentation/CSSINCREATE.png)
![OP](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-ravi4080/blob/main/Documentation/MAINOP.png)
***
# THE END