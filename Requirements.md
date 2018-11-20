# Requirements
## Background:
SCRUMptious library web service is an answer to the problem of maintaining a large collection of books by keeping them organized and by implementing a checkout system where people can borrow books and return them.
## Specification:
The original specification for the library web service was that a user could:
1. Add, remove, and update books in a library.
2. Find books by a particular author.
3. Find all books published in a given date range.
4. Find books on a certain subject or genre.
5. Group books together into lists.
6. Combine the above specifications into a complex query.
7. Mark a book as "loaned out" to an individual.
8. Remind an individual who borrowed a book that it needs to be returned by a specified data.
9. Add, remove or update notes about a particular book for later reference.
10. See which books are loaned out and to whom; also see whether they have returned the books on time or not.

## Assumptions
1. There are potentially multiple copies of a book.
2. Books can have potentially multiple authors.
3. Books can have multiple notes attached to them.
4. There is no limit to the number of books an individual can check out.
5. Only one user is interacting with the web-service.

## Additional Functionality:
1. Functionality to add, remove or update copies of books.
2. Ability to add, remove or update individuals who borrow books.

## User Manual
The SCRUMptious libarary web service is a REST-ful service that allows users to interact with the underlying library information via HTTP methods. The SCRUMptious web service follows the Swagger specification for API documentation. The complete API documentation can be found [here.](https://library-webservice.herokuapp.com/)

## Resources:
The Webservice uses the following resources upon which to make restful API calls:
1. books (/books)
2. checkouts (/checkouts)
3. users (/users)

Each resource is the entry point for an HTTP request to make changes to the library's records.

## Allowed HTTP Methods:
Only the following HTTP request methods can be performed on the library web-service's resources.
1. GET
2. POST
3. PUT
4. DELETE
Not all resources will accept all of these methods, consult the API for which methods can be performed on a given resource.

## URL structure
The web service strives to have a consistent and intuitive URL structure
where a resource is named and is followed by the identifier of a member of that resource that will be affected by the CRUD command.  

For Example:

Calling PUT on /books/{book_id}, where /books is the resource that contains the item to be updated, /{book_id} is a member of the books resource that will be impacted by the PUT command.

Similarly, calling DELETE on /books/{book_id} follows the same logic: /books is the resource that contains the item to be deleted, /{book_id} is the item that should be deleted from books.

This extends to more complex URL structures, for example:
Calling PUT on /books/{book_id}/notes/{note_title} would look like this:

https://library-web-service/books/10/notes/Inspirational

In the above example, we want to edit a specific note about a book.  Therefore we visit the /books resource, identify /{book_id} of the book to be changed, visit the /notes of that book and lastly edit the note by its identifier: /{note_title}.

## Editing record information with JSON objects
Records can be edited via a PUT HTTP request that includes a valid JSON object in the request body.  The JSON object includes the information to be amended in a given resource. In this case the URL syntax is the same as outlined previously, and the HTTP request will include a JSON object.

Going back to our example from above.
Calling PUT on https://library-web-service/books/10/notes/Inspirational
would also include the following JSON in the request body:
{"note_title":"Inspirational",
"note":"Updating this note about a great book"
}

The structure and name keys of a valid JSON are handled via models, which are defined in the API.

## Models
In order to take the guesswork out of what information should be sent or received in a JSON, the library web service enforces JSON integrity through the use of models. Models can be found in the API Swagger documentation. Models define the valid JSON structures which the API will either accept in the body of an HTTP request, or will return in the body of the system's response.  
By default all field elements defined in the model are required, so an HTTP request with a JSON that does not adhere to the Model specifications will return an error.
