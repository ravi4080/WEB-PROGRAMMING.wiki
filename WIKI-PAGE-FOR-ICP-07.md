Github Link: [GIT PRIVATE REPO](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-ravi4080.git)

Video Link: [VIDEO](https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=645d2d1f-7362-49e8-bd03-adb7005f2acb)

Wiki Link: [WIKI PAGE](https://github.com/ravi4080/WEB-PROGRAMMING/wiki/WIKI-PAGE-FOR-ICP-06)

### Topic: MEAN Stack
In this ICP, there is a task that we have to add two functionalities DELETE and UPDATE functions in the Library Management System.

### DataBase: Connecting to MongoDB
Install the latest version of MongoDB and set the path in the environment variables. Then connect to the MongoDB Compass. Using MongoDB Compass, we can access the data and also apply CRUD operations directly from there. <br><br>
![ENV](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-ravi4080/blob/main/Documentation/ENV.png)

**Steps to Connect: <br>**
1. Install MongoDB using https://www.mongodb.com/try/download/community
1. Follow the default steps to install
1. Open the MongoDB folder > Server > 5.0 > bin  **->**
1. Double click on mongod.exe to connect to the database **->** Open the MongoDB Compass and enter the connection path that we use in our node(app.js).
**->** Click on connect and then we can see the DB and the collections.<br><br>
![APPJS](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-ravi4080/blob/main/Documentation/InkedAPPJSURLCONNECTION_LI.jpg) <br><br>
![DB](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-ravi4080/blob/main/Documentation/DBNODATA.png)

_**MongoDB Compass with established connection**_

**Node js** <br>
Node.js is a free, open-sourced, cross-platform JavaScript run-time environment that lets developers write command-line tools and server-side scripts outside of a browser.<br>
The node is used to connect to the database and accepts all the requests one-by-one from a client and based on the path, the response is sent to the client.


Angular Code
Books
Adding books is done using the details taken from the user and making an API call to add the book to the database.<br>
![dbdata](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-ravi4080/blob/main/Documentation/DBDATA.png)
_**MongoDB Compass with a database and saved data**_






Output


Edit the Details of the Book
The details of the book are fetched on ngOnInit() lifecycle method and shown to the user and the user can edit the details and hit on save to update the details of that book.







Output of Edit screen for books




Delete a book
Deleting a book is done using the id that is fetched from the URL by matching the params. As id is unique the book is deleted using it.







Thank you!!!