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
