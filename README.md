# LearningPlaywright4x

A collection of Playwright and TypeScript examples for learning browser automation. The examples cover basic tests, test annotations, code generation, browser/context/page usage, and locator/navigation commands.

## Requirements

- Node.js and npm
- The browsers used by the Playwright projects (Chromium, Firefox, and WebKit)

## Setup

Install the project dependencies and browser binaries:

```bash
npm ci
npx playwright install
```

## Run the tests

Run all tests:

```bash
npx playwright test
```

Run tests in one browser project:

```bash
npx playwright test --project=chromium
```

Run tests with visible browser windows:

```bash
npx playwright test --headed
```

The configured browser projects are Chromium, Firefox, and WebKit. Test results are reported with Playwright's HTML reporter. To open the report after a run:

```bash
npx playwright show-report
```

Some examples visit external websites, so those tests require an internet connection.

## Selected examples

The navigation example, `tests/05_Locator_Commands/10_TC_Navigation.spec.ts`, opens the Testing Academy multiple-element-filter page. It uses a 4.5-second navigation timeout, waits for the page's `load` event, and sends `https://google.com` as the referrer.

```bash
npx playwright test tests/05_Locator_Commands/10_TC_Navigation.spec.ts --project=chromium
```

The code-generation example, `tests/03_Playwright_Codegen/05_TTA_Cart_Codegen.spec.ts`, interacts with the Testing Academy cart page and checks the invalid-login error. The VWO locator example, `tests/05_Locator_Commands/11_Project_VWO.spec.ts`, submits sample login values and logs the page's notification message.

Run either example individually:

```bash
npx playwright test tests/03_Playwright_Codegen/05_TTA_Cart_Codegen.spec.ts --project=chromium
npx playwright test tests/05_Locator_Commands/11_Project_VWO.spec.ts --project=chromium
```

The additional locator examples cover VWO's free-trial form, Wingify sign-in, and the Cura appointment form. The cart examples under `tests/06_Playwright_Locators/` exercise accessible locators and a locked-out login response.

## Session storage

The examples in `tests/07_Session_Storage/` demonstrate saving and reusing a Wingify login session. Set `VWO_USER` and `VWO_PASS` in your local environment before running `SessionStorage.ts`; the dashboard tests expect the generated `user-session.json` file and a valid account session. Keep credentials and session state local—`.env` and `user-session.json` are excluded from Git.

## Screenshots and reports

`tests/08_CustomReporter/17_TTACart_CurtomReporter.spec.ts` attaches a screenshot after each test step, including steps that fail. Open the HTML report after running it to inspect the step attachments:

```bash
npx playwright test tests/08_CustomReporter/17_TTACart_CurtomReporter.spec.ts --project=chromium
npx playwright show-report
```

The companion `17_TTACart_CurtomReporter.ts` demonstrates enabling screenshots, video, and traces. Since it does not match Playwright's default `*.spec.ts`/`*.test.ts` discovery pattern, run the `.spec.ts` file above to execute the example. Playwright's configured reporter remains the built-in HTML reporter.

## Project layout

```text
tests/
  01_Playwright_Basic/                       # Basic test and page examples
  02_Test_Annotations/                       # Playwright test annotations
  03_Playwright_Codegen/                     # Codegen examples
  04_BCP_Browser_BrowserContext_Page/        # Browser, context, and page examples
  05_Locator_Commands/                       # Locator, navigation, and VWO examples
  06_Playwright_Locators/                    # Locator examples for VWO, Cura, and TTA
  07_Session_Storage/                        # Save and reuse authenticated browser state
  08_CustomReporter/                         # Per-step screenshot attachments and artifacts
playwright.config.ts                         # Test discovery and browser projects
```
