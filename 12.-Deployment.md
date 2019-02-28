## Heroku

[Heroku](https://www.heroku.com/) is a platform as a service (PaaS) that enables developers to build, run, and operate applications entirely in the cloud.

## Setting Up Dev Enviroment

Install the Heroku CLI. Instructions can be found [here](https://devcenter.heroku.com/articles/heroku-cli).

Once you've installed the Heroku CLI, login: `heroku login -i`

Clone the repository: `git clone https://github.com/teamnameundefined/acebook-team-name-undefined.git`

Launch the production app to ensure the connection is working: `heroku open -a acebook-team-undefined`

Now you're ready to make changes. Remember to make a new branch.

## Pushing Changes

Changes should be made on a feature branch. Once merged to `master`, Heroku will automatically deploy the updated code.


