# Week 1: 9/10 - 9/15/2018
## Items need to be developed:
Web API for a book catalogue system.
* REST server to accept JSON object
* To be written in Python
* Mapping layer between Web API and database.
* Constructor for JSON objects.
* API handles querying db for relevant info, rather than query happening on client side.
## Backburner Features:
* Max number of objects to return at given time, mitigate denial of service attacks
* Max number of fields to return for each item, reduce system burden
* HATEOAS ? Collection is fully navigable, return parameters to allow user to navigate.
* Status codes that conform to HTTP
* Asynchronous operations to help with large requests.
## Functionality needed:
* Add, remove update books in library
* Query by: author, title, publish date range, genre/subject
* Group books into list
* Combine any of above functionality into more complex query
* Mark book as loaned out to an individaul
* Send reminders
* Add remove update notes about a book for later reference
* Query loaned out books
* Send reminders
## Goals for week 1:
* Each team member to orient to Python and how to implement Database API
## Questions
* Does DB ship with API? or is API setup to interface with a Client DB?
* Will there be multiple users?
## Resources:
* Python to import Postgres API. Instructions [here](https://wiki.python.org/moin/UsingDbApiWithPostgres#psycopg2)
* Database - Postgres. Postgres python interface info [here](https://www.postgresql.org/docs/7.3/static/pygresql.html)
* API design guidance [here](https://docs.microsoft.com/en-us/azure/architecture/best-practices/api-design)
* Open API specifications[here](https://swagger.io/specification/)


