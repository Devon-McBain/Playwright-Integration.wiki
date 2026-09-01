- Locally: install dependencies, then run the Playwright test runner. Example:
  - npm ci
  - npm test
- Run only that file:
  - npx playwright test tests/api/slow-responses.spec.ts
- Run a single test by title:
  - npx playwright test -g "handles a deliberately slow request with an explicit timeout"
- Override the API base URL if you want to point tests at a local server:
  - API_BASE_URL=http://localhost:3000 npm test
  - (Windows PowerShell) $env:API_BASE_URL = 'http://localhost:3000'; npm test

Step-by-step
1. Clone the repo and enter it:
   - git clone https://github.com/Devon-McBain/Playwright-Integration.git
   - cd Playwright-Integration
2. Install dependencies:
   - npm ci
3. (Optional) If you plan to run browser tests as well, install Playwright browsers:
   - npx playwright install
   The API-only tests in this repo use Playwright’s request fixture and don’t need browsers, but installing them is harmless.
4. Run the tests:
   - Run the whole suite: npm test
   - Run only the slow-responses file: npx playwright test tests/api/slow-responses.spec.ts
   - Run a single test by title: npx playwright test -g "handles a deliberately slow request with an explicit timeout"
   - Run headed (if you want UI / browser visibility): npm run test:headed
   - Debug interactively: npm run test:debug or npx playwright test --debug

Important environment notes
- The test runner’s base URL is set in playwright.config.ts from API_BASE_URL, defaulting to https://restful-booker.herokuapp.com. To run against a local instance set API_BASE_URL to your local server (see examples above).
- The first test in slow-responses.spec.ts explicitly sets request timeout to 15_000 ms, and the file calls test.slow() to indicate it’s expected to take longer than normal.
- The second test deliberately creates a request context with baseURL http://127.0.0.1:1 and asserts the request fails; running this requires no external service, but network/firewall behavior could affect the failure mode.

CI considerations
- The Playwright config reads process.env.CI to adjust retries/workers. In CI, set API_BASE_URL to the server you want tested and ensure network access to that URL.
- On Windows CI, set environment variables with the CI system’s syntax (e.g., GitHub Actions: env: API_BASE_URL: http://localhost:3000).

Troubleshooting tips
- If tests fail with network errors, confirm API_BASE_URL and that the service is reachable.
- Use --reporter or npm run test:report (playwright show-report) to inspect failures.
- For interactive debugging use npx playwright test --debug or set PWDEBUG=1 for Playwright’s debug inspector.

Summary
- tests/api/bookings.spec.ts instantiates BookerApi with Playwright's APIRequestContext fixture and uses its methods to exercise the booking API:
  - new BookerApi(request) — (tests/api/bookings.spec.ts:12) constructs the helper using the Playwright request context.
  - await api.authenticate() — (tests/api/bookings.spec.ts:13 → src/api-client.ts:10–18) posts credentials to /auth, asserts a 200 response, and stores the returned token on the BookerApi instance.
  - await api.createBooking(...) — (tests/api/bookings.spec.ts:14 → src/api-client.ts:25–29) posts a booking to /booking, asserts 200, and returns the created booking payload (CreateBookingResponse).
  - The test validates the create response and booking schema (lines 17–19), then:
    - GET /booking/{id} via request.get to fetch the booking and assert 200 (lines 21–24).
    - PUT /booking/{id} via request.put (not via BookerApi) to update the booking; the test uses the token returned by authenticate to set the Cookie header: headers: { Cookie: `token=${auth.token}` } (lines 26–29). It asserts the update returned 200 and the firstname changed (lines 30–31).
  - Finally (in finally block) the test calls await api.deleteBooking(created.bookingid) — (src/api-client.ts:31–36) which calls DELETE /booking/{id} with authHeaders() (Cookie based on the token saved by authenticate) and asserts the delete returned status 201. Then the test verifies a subsequent GET returns 404 (lines 33–35).

Key implementation details / notes
- BookerApi stores the token in a private field token?: string (src/api-client.ts:6) after authenticate(). authHeaders() throws if token is not set (src/api-client.ts:20–23).
- createBooking does not use authentication (POST /booking) — the test creates without a Cookie.
- The test updates the booking by calling request.put directly and supplies the Cookie header using the token returned by authenticate(), rather than adding an update method to BookerApi.
- deleteBooking sends the Cookie header via authHeaders() and expects a 201 status for successful deletion (src/api-client.ts:31–36).
- Types referenced: AuthResponse, Booking, CreateBookingResponse (src/api-client.ts:3); validBooking helper used for default/new booking payloads.

`export class BookerApi {` (src/api-client.ts:L5)

Summary
- This line declares and exports the `BookerApi` class from `src/api-client.ts`, making a reusable API helper available to other modules.
- The class groups Playwright API-request helper methods for authenticating, creating, and deleting bookings, and it holds an authentication token for protected requests.

Key ideas
- The class is exported so other files can `import { BookerApi } from './api-client'`.
- The constructor accepts a Playwright `APIRequestContext` instance (`request`) and stores it for making HTTP calls.
- `authenticate()` posts credentials to `/auth`, asserts a `200` response, stores the returned token, and returns the `AuthResponse`.
- `authHeaders()` builds the `Cookie` header using the stored token and throws if `authenticate()` was not called first.
- `createBooking()` and `deleteBooking()` wrap POST and DELETE calls to `/booking` endpoints, asserting expected response statuses and returning parsed JSON where appropriate.

How this snippet is used within the provided file
- The `export class BookerApi` declaration at `src/api-client.ts:L5` is the container for the methods shown below it in the same file: `authenticate()`, `authHeaders()`, `createBooking()`, and `deleteBooking()`. The constructor (`constructor(private readonly request: APIRequestContext)`) initializes the instance with a Playwright `request` context used by those methods to make HTTP requests, and the instance-level `token` property is used to attach authentication for protected operations.

Calling functions / code path to reach this snippet
- The provided context does not show any callers of `BookerApi`. If you provide the test files or other modules that instantiate `BookerApi` (for example, a test that does `new BookerApi(request)` and then calls `authenticate()`), I can trace and summarize the exact code path that reaches the class and its methods.