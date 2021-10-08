# Welcome to ICP-07 
### Topic: MEAN Stack
In this ICP, there is a task that we have to add two functionalities DELETE and UPDATE functions in the Library Management System.

DataBase: Connecting to MongoDB
First, install MongoDB on my local system and create a database where you want to store the data for your application. I have used the default local folder for storing the data.

Using MongoDB Compass, we can access the data and also apply CRUD operations directly from there. Steps to Connect:

Install MongoDB using https://www.mongodb.com/try/download/community
Follow the default steps to install
Open the MongoDB folder > Server > 4.4 > bin
Double click on mongod.exe to connect to the database -> Open the MongoDB Compass and enter the connection path that we use in our node(app.js). -> Click on connect and then we can see the DB and the collections.








Node js
Node js is a server-side scripting language and it provides a run time environment for the javascript. It is built using the Google chrome v8 engine, and it's powerful for server-side scripting.

The node is used to connect to the database and accepts all the requests one-by-one from a client and based on the path, the response is sent to the client.

Javascript is single-threaded and is asynchronous. It sends the data in chunks and the user will not wait for the complete data to get displayed.





Angular Code
Books
Adding books is done using the details taken from the user and making an API call to add the book to the database.





OUTPUT Screens:


Edit the Details of the Book
The details of the book are fetched on ngOnInit() lifecycle method and shown to the user and the user can edit the details and hit on save to update the details of that book.







Output of Edit screen for books




Delete a book
Deleting a book is done using the id that is fetched from the URL by matching the params. As id is unique the book is deleted using it.







Thank you!!!