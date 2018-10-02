The SCRUMptious Book Catalogue API is a RESTful web API allowing the client to interact with a catalogue of books, query based on book field as well as maintain users who wish to borrow books.
The API accepts JSON objects with standard HTTP requests.
The book catalogue API can interact with Postgres server/ database that has the required fields.

## Technologies to be used:
The API will be built using Python.
The API will be able to take JSON objects via HTTP commands.
The API will use psycopg2 API to interface with a Postgres server. Postgres will be the server/database in order to house book and user records.  

-Our team need to learn about all of these.

## Basic API functionality Overview:
The consumer of the API will need to be able to:
* Query base on any database attribute and combination thereof.
* Check out books to users.
* Query users/ checked out books
* Send reminders to users based on the due date of books.
* Group books into lists.
* create and update notes for books.

## Functions
<br>The API will strive to be compliant with HTTP REST requests.
* Get
* Post
* Patch
* Delete

## Resources
<br>The API will have the following resources available for HTTP requests to interact with.
* Books
* Users
* Book_Collections

## Resource Attributes
### Books
* Book_ID - Integer
* Author_First_Name - String
* Author_Last_Name - String
* Book_Title - String
* Publish_Date - Date
* Genre - Enum
* Subject - Enum
* Loaned_Out - Boolean
### Users
* User_ID - String
* User_First_Name - String
* User_Last_Name - String
### Collection_Names
* Collection_ID
* Collection_Name (String, Unique)
### Book_Collections
* ID
* Collection_ID - Integer
* Book_ID - Integer
### Book_Notes
* Note_ID - Integer
* Book (foreign key (Book_Title, Author_First_Name, Author_Last_Name))
* Note - String
### Check_Outs
* checkout_ID
* User_ID (Foreign Key)
* Book_ID (Foreign Key)
* Checkout_Date - DateTime
* Due_Date - DateTime
## Questions
* Will API accept database from customer?  Or is the database/server implicit in its implementation?
* Will there be multiple users, concurrency issues? Admin versus borrower status?
* Will there be copies of the same book?
* Do users get multiple books to check out?
* Are notes for a book, or for instances of the book (i.e. this copy is damaged?)
* Will there be records with multiple authorship?
* What is a notification?/reminder?  is it an email?
* is checkout a specific functionality of api, or does client need the ability to access?



