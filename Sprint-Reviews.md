# Week 1: 9/10 - 9/15/2018
## Items need to be developed:
Web API for a book catalogue system.
<br>REST server to accept JSON object
<br>To be written in Python
<br>Mapping layer between Web API and database.
<br>Constructor for JSON objects.
<br>API handles querying db for relevant info, rather than query happening on client side.
## Backburner Features:
Max number of objects to return at given time, mitigate denial of service attacks
<br>field to return for each item, reduce system burden
<br>HATEOAS ? Collection is fully navigable, return parameters to allow user to navigate.
<br>Status codes that conform to HTTP
<br>Asynchronous operations to help with large requests.
## Functionality needed:
Add, remove update books in library
<br>Query by: author, title, publish date range, genre/subject
<br>Group books into list
<br>Combine any of above functionality into more complext query
<br>Mark book as loaned out to an individaul
<br>Send reminders
<br>Add remove update notes about a book for later reference
<br>Query loaned out books
## Goals for week 1:
Each team member to orient to Python and how to implement Database API
## Resources:
<br>Python to import Postgres API. Instructions [here](https://wiki.python.org/moin/UsingDbApiWithPostgres#psycopg2)
<br>Database - Postgres. Postgres python interface info [here](https://www.postgresql.org/docs/7.3/static/pygresql.html)
<br>API design guidance [here](https://docs.microsoft.com/en-us/azure/architecture/best-practices/api-design)
<br> Open API initiative [here](https://www.openapis.org/)
<br>


