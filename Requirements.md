# Requirements
## Overview:
The SCRUMptious library web-service is a solution to the problem of maintaining a large collection books through providing clients with an API that accepts basic HTTP requests to manage the underlying records.  With this API, developers can easily create a front-end to interact with the API in order to maintain the book records, as well as track the lending of books to individuals and the due dates of those loans.
Similar systems most likely already exist, for example for public library systems.  Ours is a scaled-down service that would likely be used by an individual who wants to track their books and loan them out.
  
## Specification:
The original specifications for the library web-service was that a user could:
1. Add, remove, and update books in a library.
2. Find books by a particular author.
3. Find all books published in a given date range.
4. Find books on a certain subject or genre.
5. Group books together into lists.
6. Combine the above specifications into a complex query, for example: all books by Terry Pratchett published between 1970 and 1988.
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
6. Books can have only one Genre and One subject, however the user is free to enter whatever value for either of these.

## Additional Functionality:
Based on the above assumptions, the SCRUMptious library web-service also includes the following functionality not specified in the original problem statement:
1. Functionality to add, remove or update copies of books.
2. Ability to add, remove or update individuals who borrow books. 

# User Manual
The SCRUMptious library web-service is a RESTful API that allows users to interact with the underlying library implementation through HTTP requests. The API follows the Swagger specification for API documentation. 
<br>The complete API documentation can be found [here.](https://library-webservice.herokuapp.com/)

## Resources:
The web-service uses the following resources upon which to make restful HTTP requests:
1. books </books>
2. checkouts </checkouts>
3. users </users>

Each resource is the entry point for an HTTP request to make changes to the library's records.

## Allowed HTTP Methods:
Only the following HTTP request methods can be performed on the library web-service's resources.
1. GET
2. POST
3. PUT
4. DELETE

Not all resources will accept all of these methods, consult the API for which methods can be performed on a given resource.

## URL structure
The web-service strives to have a consistent and intuitive URL structure.  Therefore each URL follows a pattern where a resource is named and is followed by the identifier for a member of that resource.  For example, to get a specific book via an HTTP GET request the URL would be: 

library-webservice.herokuapp.com/books/{book_id}

Where </books> is the end point that contains the resource to be retrieved, </{book_id}> is a member of the books resource that will be impacted by the GET request. So the actual URL to get, for example, book id number 10 would look like this:

library-webservice.herokuapp.com/books/10

Similarly, calling DELETE on /books/{book_id} follows the same logic: </books> is the resource that contains the item to be deleted, </{book_id}> is the item that should be deleted from books. The actual URL would look like this:

library-webservice.herokuapp.com/books/10

They both share the same URL, however the difference is in the HTTP request and its impact on the resource identified.
This extends to more complex URL structures. For example, to update a book via a PUT request would look like this:
 
library-web-service/books/{book_id}/notes/{note_title}

So if one wanted to change the note entitled "Inspirational" for book record 10 in the collection the URL parameters would be as follows:

library-web-service/books/10/notes/Inspirational

In the above example, we want to edit a specific note about a book.  Therefore we visit the </books> resource, identify </{book_id}> of the book to be changed, visit the </notes> of that book and lastly edit the note by its identifier: </{note_title}>.

The URL in this example only identifies the resource that will be updated by the PUT request.  The actual contents of that PUT request are included in a JSON object in the body of the HTTP request.

In the case of all URL routes for the library web-service, the URL is only used to identify a resource. The URL itself does not contain the information needed to create or update a resource.

## Creating and Editing record information with JSON objects
Records can be created or edited via a POST or PUT request (respectively).  These requests must include a valid JSON object in the request body.  

### Creating a new resource:
because there is nothing with which to identify a new resource such as a book, the POST request is performed on the endpoint /books.  

For example by calling POST on:

library-webservice.herokuapp.com/books

The body of the HTTP request will include a JSON object of the new book to be created in books.

### Editing Existing Records
In the case of a PUT request, a JSON object includes the information to be amended for a given resource. In this case the URL syntax is the same as outlined previously, with identifiers included in the URL so that we can identify the correct resource and the HTTP request with a JSON object of the updated information.
For example, calling PUT on: 

library-webservice.herokuapp.com/books/10/notes/Inspirational

The above URL identifies the book-id we want to edit and the title of the note we want to change.  With the resource identified, the HTTP request would also include the following JSON in the request body:

{
"note":"Updating this note about a great book"
}

All json objects for POST and Put requests have a pre-defined structure for a valid request.
The key names and values of a valid JSON object are handled via models, which are defined in the API.

## JSON Models
In order to take the guesswork out of what information should be sent or received in a JSON, the library web-service enforces JSON object integrity through the use of models. Models can be found in the API Swagger documentation. Models define the valid JSON structures which the API will either accept in the body of an HTTP request, or will return in the body of the system's response.  
By default all field elements defined in the model are required, so an HTTP request with a JSON that does not adhere to the Model specifications will return an error.

## Querying Books
The </books> endpoint is the only resource that allows query strings to be included, in order to facilitate the complex querying outlined in the system specifications.  The following are valid arguments to include in the query string. Any arguments that do not match these are disregarded.

### Valid Query Arguments
* title : The title of the book to search for.
* first_name : The first name of the author to search for.
* last_name : The last name of the author to search for.
* middle_name : The middle name of the author to search for.
* publish_date_start : A lower bound for a publish date. Will return values greater than this date.
* publish_date_end : An upper bound for a publish date.  Will return values less than this date.
* subject : The subject of a book.
* genre : The genre of a book.
