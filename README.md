# cucumber-playwright-ts

BDD test automation framework in **TypeScript** that drives **Playwright** from **Cucumber.js** (Gherkin feature
files), with per-scenario tracing, video, screenshots, logging and an HTML report, run in GitHub Actions.

The sample scenario logs into the public demo banking app
[zero.webappsecurity.com](http://zero.webappsecurity.com/) and checks that the transfer-funds page opens.

## Structure

```
src/
  test/
    features/        Gherkin feature files (login.feature)
    steps/           step definitions (loginSteps.ts)
    pages/           page objects (AbstractPage, LoginPage)
    hooks/           Cucumber hooks and the shared page fixture
  helper/
    browsers/        browser launcher: chromium / firefox / webkit
    env/             .env.<ENV> files and the loader
    auth/            saved storage states for authenticated scenarios
    factories/       PageFactory that builds page objects for the current page
    wrapper/         Playwright action wrappers and assertion helpers
    report/          report folder setup and the HTML report generator
    util/            winston logger options, test data
cucumber.json        Cucumber profile: features, steps, ts-node, report formats
```

## How it works

- **Environments:** `npm test` sets `ENV=prod`; `getEnv()` loads `src/helper/env/.env.<ENV>` (`prod` or `staging`).
- **Browser selection:** `browserManager.ts` launches Chromium by default, or Firefox/WebKit via the
  `BROWSER` npm config value.
- **Hooks:** each scenario gets a fresh browser context with video recording and Playwright tracing (screenshots,
  snapshots, sources). Scenarios tagged `@auth` start from a saved `storageState` instead of logging in through
  the UI. A trace zip is saved per scenario, and a screenshot is taken for passing scenarios.
- **Page objects:** steps get page objects from a `PageFactory` bound to the scenario's page.
- **Logging:** a winston logger per scenario.
- **Reporting:** `pretest` prepares `test-results/`; Cucumber writes HTML and JSON reports; `posttest` turns the
  JSON into a `multiple-cucumber-html-reporter` report under `test-results/reports/`. Failed scenarios are
  written to `@rerun.txt`.

## Running

Requires Node.js 18+.

```bash
npm ci
npx playwright install --with-deps
npm test
```

## CI

`.github/workflows/playwright.yml` installs dependencies and browsers, runs `npm test` on pushes and pull
requests to `main`/`master`, and uploads `test-results/` (reports, traces, videos) as an artifact.

## Built with

- [@cucumber/cucumber](https://github.com/cucumber/cucumber-js)
- [@playwright/test](https://github.com/microsoft/playwright)
- [TypeScript](https://www.typescriptlang.org/) via ts-node
- winston, multiple-cucumber-html-reporter, dotenv, cross-env
