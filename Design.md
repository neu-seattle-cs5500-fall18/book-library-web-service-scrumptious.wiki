* **Overview**

The design we are implementing is essentially three-fold: the apis, the controllers and the data access layers. The apis include all the necessary endpoints for books, uses, collections and checkouts. The controllers process the data inputs sent from apis and throw out errors if there are any and pass on the information to the data access objects. The data access objects(DAOs) interact directly with the database, making queries and committing changes to the database. The models package contains all the classes in the application. One of the interesting design is we implemented a many-to-many relationships between authors and books. We also assume that the same book can have multiple copies, hence the book copy model on top of the book model. Some places that can be improved include better coordination between different models, like checkouts and books. Also we can improve on finding a way to send reminders to users.

**Runtime Structure**
Books:
copies: List (one-to many relationship)
book_id: Integer
title: String
publish_date: Date
subject: String
genre: String 
notes: List (one-to-many relationship)
authors: List (many-to-many relationship)

Collections:
collection_id: Integer
book_ids: List
title: String

Users:
user_id: Integer
user_first_name: String
user_last_name: String
email: String

Checkouts:
checkout_id: Integer
user_id: Integer
book_id: Integer
book_copy_id': Integer
checkout_date': Date
due_date: Date
return_date: Date

**Module Structure**
The model package captures all the models in the app, including author, book, book copy, user, checkout, note and collection. The four apis include four main endpoints that users will use to interact with the database make queries and HTTP requests. The controller layer takes in the requests of users and throws detectable errors or pass the rightly formatted Json objects into a dictionary to data access layer. The DAOs then make queries to the database and extract or commit requested information into database. This design is chosen because each package deals with only one layer of data processing.
