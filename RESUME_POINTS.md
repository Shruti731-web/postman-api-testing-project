# Resume / CV Content: API Testing Project

## Project entry

**API Testing with Postman and Newman** | Postman, Newman, JavaScript, REST APIs, JSON Schema, GitHub Actions

- Designed an API test suite of 20 requests across 5 folders (health, authentication, booking CRUD, negative and security, data-driven) for a REST booking service.
- Wrote automated assertions in Postman test scripts for status codes, response time, headers, body values and JSON schema, with request chaining of tokens and resource ids.
- Built dynamic test data with pre-request scripts and environment, collection and iteration variables; ran data-driven tests from CSV.
- Validated security behaviour: access without token, invalid token and non-existent resources.
- Automated execution with Newman and GitHub Actions, publishing HTML and JUnit reports on every push and nightly.

## Short version

API testing project using Postman and Newman: CRUD, auth, negative and data-driven tests with schema validation, automated in CI with HTML reports.

## Skills keywords

Postman, Newman, REST API Testing, JSON, JSON Schema, Pre-request Scripts, Chai Assertions, Environment Variables, Data-Driven Testing, Request Chaining, HTTP Methods and Status Codes, Authentication, GitHub Actions, CI/CD

## Interview talking points

1. **Difference between PUT and PATCH?** PUT replaces the whole resource; PATCH changes only the fields sent. The PATCH test checks that untouched fields stay the same.
2. **How do you pass data between requests?** Save values with `pm.environment.set()` in a test script and use them as `{{variable}}` in later requests.
3. **How do you test authentication?** Valid token works; no token and invalid token return 403; wrong credentials issue no token.
4. **What did you find about the API?** Some responses differ from REST convention (200 for bad credentials, 201 for delete, 500 for missing fields).
5. **How is it automated?** Newman runs the collection in GitHub Actions with environment and data files, and reports are uploaded as artifacts.