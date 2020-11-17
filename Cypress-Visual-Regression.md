Сontents
- [Installing Cypress](#installing-cypress)
- [Cypress Image Snapshot](#cypress-image-snapshot)
- [Sample project](#sample-project)
- [Additional info](#additional-info)
- [Presentation](#presentation)

# # Why Cypress?

# In a nutshell

Cypress is a next generation front end testing tool built for the modern web. We address the key pain points developers and QA engineers face when testing modern applications.
-   [Set up tests](https://docs.cypress.io/guides/overview/why-cypress.html#Setting-up-tests)
-   [Write tests](https://docs.cypress.io/guides/overview/why-cypress.html#Writing-tests)
-   [Run tests](https://docs.cypress.io/guides/overview/why-cypress.html#Running-tests)
-   [Debug Tests](https://docs.cypress.io/guides/overview/why-cypress.html#Debugging-tests)

Cypress is most often compared to Selenium; however Cypress is both fundamentally and architecturally different. Cypress is not constrained by the same restrictions as Selenium.

This enables you to  **write faster**,  **easier**  and  **more reliable**  tests.

# Who uses Cypress?
Our users are typically developers or QA engineers building web applications using modern JavaScript frameworks.

Cypress enables you to write all types of tests:

-   End-to-end tests
-   Integration tests
-   Unit tests

Cypress can test anything that runs in a browser.

# Installing Cypress
## `npm install`

Install Cypress via  `npm`:

```bash
cd /your/project/path
```

```bash
npm install cypress --save-dev
```
This will install Cypress locally as a dev dependency for your project.

Add commands to `package.json`
```json
"cy:test": "cypress run",
"cy:open": "cypress open"
```
# Cypress Image Snapshot

Cypress Image Snapshot binds  [jest-image-snapshot](https://github.com/americanexpress/jest-image-snapshot)'s image diffing logic to  [Cypress.io](https://cypress.io/)  commands.  **The goal is to catch visual regressions during integration tests.**

## Installation

Install from npm
```bash
npm install --save-dev cypress-image-snapshot
```

then add the following in your project's  `<rootDir>/cypress/plugins/index.js`:
```javascript
import { addMatchImageSnapshotPlugin } from  'cypress-image-snapshot/plugin';

const  plugin  = (on, config) => {
	// `on` is used to hook into various events Cypress emits
	// `config` is the resolved Cypress config
	addMatchImageSnapshotPlugin(on, config);
};
export  default  plugin;
```
and in  `<rootDir>/cypress/support/commands.js`  add:
```javascript
import { addMatchImageSnapshotCommand } from 'cypress-image-snapshot/command';

addMatchImageSnapshotCommand();
```
# Sample project
Github repo - [link](https://github.com/Gtes/testcypress)
## Installation
1. Clone repo 
```bash
git clone git@github.com:Gtes/testcypress.git
```
2. Navigate to the  the project folder
```bash
cd testcypress/
```
3. Install dependencies
```bash
npm i
```
4. Run project (URL should be the same as in the `cypress.json`, check it before testing)
```bash
npm run start
```
5. Run first test, to get reference screenshots
```bash
npm run cy:test
```
By running this command you will get reference screenshots. 
Screenshots will be stored in the `/testcypress/cypress/snapshots/screenshot.spec.js` folder.

![screenshots folder](https://i.imgur.com/0tqEtpP.png)

All tests will be passed.

6. Failing tests
- Open `testcypress/src/components/Navbar.tsx`.
- comment this line
```jsx
<ul  className="right hide-on-small-only"  id="nav-mobile">
```
- uncomment this line
```jsx
{/* <ul className="right hide-on-med-and-down" id="nav-mobile"> */}
```
![file after all steps](https://i.imgur.com/SEpWFyC.png)
- save file

7. Run first test
```bash
npm run cy:test
```
You will get two failed tests
```bash
1) / should match previous screenshot when '990,800' resolution
2) /about should match previous screenshot when '990,800' resolution
```
Navigate to `testcypress/cypress/snapshots/screenshot.spec.js/__diff_output__` to compare difference screenshots. [Screenshot link](https://i.imgur.com/0hqREvW.png).
![diff screenshot example](https://i.imgur.com/0hqREvW.png)

### Additional info
All tests stored in the `testcypress/cypress/integration/`, feel free to add new tests to this folder.

You can run separate tests with this command 
```bash
npx cypress run --spec "cypress/integration/screenshot.spec.js"
```
You can update reference screenshots with this command
```bash
npx cypress run --spec "cypress/integration/screenshot.spec.js" --env updateSnapshots=true
```
### Presentation
[Presentation](https://drive.google.com/file/d/1Qsc4zkskRKPgbBUyuBfyLNV4lAE83iHe/view?usp=sharing)