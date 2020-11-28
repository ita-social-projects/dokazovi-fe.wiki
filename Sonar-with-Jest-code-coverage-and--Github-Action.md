# Sonar + Jest code coverage + Github Action

Sonarcloud - is a cloud-based code analysis service designed to detect code quality issues in 25 different programming languages, continuously ensuring the maintainability, reliability and security of your code.

Jest - is a delightful JavaScript Testing Framework with a focus on simplicity that available out of the box in React applications.

### How to setup sonar scan and jest code coverage  on react application:

* Add to the **package.json** next script to setup collect coverage:

![collect coverage script](https://i.imgur.com/byEDgvy.png)

* After running ```npm run coverage``` it run tests and collect coverage to the next directiory:

![coverage folder](https://i.imgur.com/lgNlwiO.png)

* Also you can setup coverage folder and coverage thresholds in **package.json**:

![setup lines](https://i.imgur.com/X4b1jq6.png)

* Than create **sonar-project.properties** file in your root directory - necessary - for Sonarcloud, pay attention to **line 17** it must be correct path to coverage report:

![sonar settings](https://i.imgur.com/SXjWTpl.png)

* After all settings create next action in your **root/workflows** directiory (e.g **build.yml**):

![action file](https://i.imgur.com/QSSkUCU.png)

* Pay attention that **GITHUB_TOKEN** generates automatically when action runs on github, as for **SONAR_TOKEN** you have to attend [sonarcloud.io](https://sonarcloud.io/):
  * Create account and link your github
  * Add repo with your project
  * Enter overview pane of your project and click Administration -> Analysis Method -> **Turn off** Automatic analysis and click Github actions **Follow the tutorial**

![analysis method](https://i.imgur.com/6sJjzgr.png)

  * Copy **SONAR_TOKEN** and paste it in your repo (on github in your repo click **Settings** -> **Secrets** -> **New repository secret** -> enter copied **name:value**)

![sonar_token](https://i.imgur.com/5cTxotN.png)

### If you follow tutorial step-by-step than after push to the master you will trigger an action that collect coverage and update an overview pane on sonarcloud.io

![Updated overview](https://i.imgur.com/30VRbae.png)