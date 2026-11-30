# API Testing Project using Postman and Newman

An API test suite for the public **Restful Booker** hotel-booking service (`https://restful-booker.herokuapp.com`). It covers health check, authentication, full CRUD lifecycle, negative and security tests, and data-driven tests, with automated assertions, JSON schema validation, request chaining and a CI pipeline.

> Author: **Shruti Singh**, B.Sc. Computer Science, Chandigarh University. Aspiring Cloud QA Engineer.

## What is inside

```
postman-api-testing-project
|-- postman/
|   |-- Restful_Booker_API_Tests.postman_collection.json   26 scripts, 20 requests
|   `-- Restful_Booker.postman_environment.json
|-- data/bookings.csv                                       data-driven input (6 rows)
|-- package.json                                            Newman scripts
|-- .github/workflows/api-tests.yml                         CI pipeline
`-- README.md
```

## API under test

| Method | Endpoint | Purpose | Auth |
|---|---|---|---|
| GET | /ping | Health check | No |
| POST | /auth | Create token | No |
| POST | /booking | Create booking | No |
| GET | /booking | List / search booking ids | No |
| GET | /booking/{id} | Get one booking | No |
| PUT | /booking/{id} | Full update | Token cookie |
| PATCH | /booking/{id} | Partial update | Token cookie |
| DELETE | /booking/{id} | Delete | Token cookie |

## Collection structure

| Folder | Requests | What it proves |
|---|---|---|
| 01 Health Check | 1 | Service is up before testing starts |
| 02 Authentication | 3 | Valid token is issued; wrong or missing password issues no token |
| 03 Booking CRUD | 7 | Create, read, search, PUT, PATCH, delete, verify 404 after delete |
| 04 Negative and Security | 7 | Missing fields, malformed JSON, no token, invalid token, unknown id, bad id format |
| 05 Data Driven | 2 | One booking per CSV row, validated and cleaned up |

## Postman techniques used

- **Variables at three levels:** environment (`baseUrl`, `username`, `password`, `token`, `bookingId`), collection (generated test data), and iteration data (CSV).
- **Dynamic test data:** pre-request scripts use Postman faker variables (`$randomFirstName`, `$randomLastName`) and computed dates, so tests never reuse old data.
- **Request chaining:** the token and booking id returned by one request are saved and used by the next.
- **Auto-authentication:** a collection pre-request script fetches a token automatically when none exists, so any folder can be run alone.
- **Assertions (`pm.test`):** status codes, response time, headers, body values, arrays, and untouched fields after PATCH.
- **JSON schema validation:** booking responses are checked against a schema (types, required fields).
- **Collection-level test:** every request is checked against a response-time limit (`maxResponseTime`, default 3000 ms).
- **Data-driven testing:** CSV file through the Collection Runner or Newman `-d`.
- **Positive and negative coverage** with clear descriptions on every request.

## How to run in Postman

1. Open Postman, click **Import**, select both files from the `postman/` folder.
2. Choose the environment **Restful Booker - Production** (top right).
3. Right-click the collection, choose **Run collection**, and click **Run**.
4. For data-driven testing: run only folder *05 Data Driven*, select **Select File** under Data, and choose `data/bookings.csv`.

## How to run with Newman (command line)

```bash
npm install            # installs newman and the htmlextra reporter
npm test               # folders 01 to 04 with HTML and JUnit reports
npm run test:smoke     # health check and authentication only
npm run test:data      # data-driven folder with data/bookings.csv
```

Reports are written to `reports/` (`api-test-report.html`, `junit-report.xml`, `data-driven-report.html`).

## Test summary (assertions per folder)

| Folder | Main assertions |
|---|---|
| Health Check | 201 status, body "Created" |
| Authentication | 200 status, token is a non-empty string, JSON content type, "Bad credentials" reason, no token for invalid logins |
| Booking CRUD | 200 and 201 status codes, id generated, response echoes request, schema valid, search finds the booking, PUT and PATCH change correct fields, 404 after delete |
| Negative and Security | 403 without or with invalid token, 404 for unknown id, 400 or 500 for invalid body |
| Data Driven | Each CSV row is created, matches the data and schema, then deleted |

Every request also passes the collection-level response-time check.

## API behaviours recorded during testing

These are properties of the Restful Booker demo service, and the tests are written to match them:

| Observation | Expected by REST convention | Actual (tested as) |
|---|---|---|
| Wrong password on /auth | 401 Unauthorized | 200 with `{"reason":"Bad credentials"}` |
| Successful DELETE | 200 or 204 | 201 Created |
| Missing mandatory fields on create | 400 Bad Request | 500 Internal Server Error (test accepts 400 or 500) |
| /ping | 200 OK | 201 Created |

Listing these in an interview shows you tested against the API's real behaviour and noticed where it differs from best practice.

## CI/CD

`.github/workflows/api-tests.yml` runs on push, pull request, nightly schedule and manual trigger. It installs Newman, runs the functional suite and the data-driven suite, and uploads the reports as build artifacts.

## Notes

- The demo service is a shared public sandbox, so it can be slow after idle time (cold start) and other users can create data. Tests use their own generated data and clean up after themselves. If the first request times out, run again or raise `maxResponseTime` in the environment.
- The `admin / password123` credentials are the public demo credentials documented by Restful Booker. Never put real credentials in an environment file; use secret variables.

## Future enhancements

- Mock server and contract tests
- Postman Monitors for scheduled uptime checks
- Chaining with the Selenium framework (create data by API, verify in UI)
- Performance checks with Newman iterations or k6