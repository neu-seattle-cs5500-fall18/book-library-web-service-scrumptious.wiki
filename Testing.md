# Testing

## Overview
To ensure that our software behaves as expected, we conducted a thorough testing analysis utilizing unit tests for isolated component performance, functional tests for combined component performance, integration tests for client-service compatibility performance, and end-to-end tests for systemwide performance. Unit and functional tests comprised the majority of the tests carried out. Robustness of tests was ensured by testing service behavior given expected input, known failure conditions, and edge cases. Our testing process is outlined in greater detail below.

## Detailed Methods
**Unit/Functional Tests:**
Performed using pytest, relying on sqlite to built and break down tests. Performed on individual classes and their functions that don't make network calls. Contained within a "tests" package.

**Integration Tests:**
Performed using pytest on classes and functions that make network calls. Mock objects created for tests. API calls tested in this layer for both client and service performance. Database additions and modifications also tested this layer.

**End-to-End Tests:**
Simulated an entire transaction to assess performance, from searching for books and viewing any notes or lists pertaining to the books to checking the books out.