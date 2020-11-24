# CI/CD

A CI/CD pipeline automates your software delivery process. The pipeline builds code, runs tests (CI), and safely deploys a new version of the application (CD).

Automated pipelines remove manual errors, provide standardized feedback loops to developers, and enable fast product iterations.

## Steps to setup pipeline using Docker and Github Actions(CI)/Heroku(CD):

I assume that you have an existing github repo with your project:

1. Create account on [Heroku](https://www.heroku.com/home)
2. On a dashboard click New -> Create new app -> write some meaningful name for your app and choose region
3. Go to the Account Settings -> API Key -> Reveal -> copy API key
4. Go to your repo on github and click Settings tab -> Secrets -> New repository secret -> write secret name HEROKU_API_KEY and paste copied key into value field.
5. Create another secret called HEROKU_EMAIL and paste an email of your heroku account.
6. 

 