# Restful-Booker API Tests

[![API tests](https://github.com/NellieShen/postman-api-testing-showcase/actions/workflows/api-tests.yml/badge.svg)](https://github.com/NellieShen/postman-api-testing-showcase/actions/workflows/api-tests.yml)

API tests built with Postman against the public [Restful-Booker](https://restful-booker.herokuapp.com) practice API. Test scripts are written in JavaScript using Postman's `pm` API with Chai assertions.

## What is tested

| Folder | Coverage |
|---|---|
| 01 Setup and Auth | Health check, token creation |
| 02 Booking CRUD flow | Create, read, replace, partial update, delete, verify deletion |
| 03 Negative tests | Bad password, update without authentication, missing required fields, nonexistent booking |

Techniques used: status, data and response time checks, JSON schema validation, request chaining, variables and dynamic test data.

## How to run

**Postman:** import `restful-booker.postman_collection.json`, then run the whole collection in order.

**Command line** (requires Node.js):

```bash
npm install -g newman
newman run restful-booker.postman_collection.json
```

### HTML report

```bash
npm install -g newman-reporter-htmlextra
newman run restful-booker.postman_collection.json -r "cli,htmlextra" --reporter-htmlextra-export reports/api-test-report.html
```

The report is saved to `reports/api-test-report.html`. Open it in a browser.

## Continuous integration

GitHub Actions runs the collection on every push and pull request (`.github/workflows/api-tests.yml`). The HTML report is attached to each run under **Artifacts**.

## Authentication

Replace, partial update and delete use Basic Auth, set on each request's **Authorization** tab with the `{{username}}` and `{{password}}` collection variables (the API's public demo account). Token creation is tested on its own, and one negative test sends no credentials and expects 403.

## Findings

| Request | Expected | Actual |
|---|---|---|
| `POST /booking` with missing required fields | 400 Bad Request | 500 Internal Server Error |
| `POST /auth` with a wrong password | 401 Unauthorized | 200 with `"reason": "Bad credentials"` |

The tests for these accept the API's current behaviour, so they pass while the defects are recorded here.

`POST /booking` also needs no authentication, which would be a concern in a real booking system.
