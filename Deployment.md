[Make sure you have setup your development environment first, and installed the Heroku CLI.](https://github.com/addisonmartin/share-the-food/wiki/Setting-up-Development-Environment#heroku-optional)

[**If you encounter any errors with this wiki, or the project in general, please submit a new issue!**](https://github.com/addisonmartin/share-the-food/issues/new)

# Overview
[The Heroku dashboard.](https://dashboard.heroku.com/apps/share-the-food)

This project is deployed on a Heroku dyno. Deployment happens after each push to the master branch, where the Travis CI tests also all passed. As such, branch protections have been setup for master (no one can push directly to master). Instead, checkout a new branch, make your changes, and submit a pull request into master. If all tests pass and your changes are approved, then your pull request will be approved. Then it will automatically deploy to Heroku, if the tests all pass.

# Connecting to the Heroku Server
```
heroku run bash
```

Note, if you get the error:
```
Error: Missing required flag:
-a, --app APP  app to run command against
```
Run the following command from the project's root directory:

```
heroku git:remote --app share-the-food
```

# Viewing the Logs

Run the command

```
heroku logs
```
or, for a continuous view of the logs

```
heroku logs --tail
``` 

# Analytics

[Website analytics are captured by Google Analytics](https://analytics.google.com/analytics/web/#/report-home/a139559800w200373423p194617633)

# Resetting the Database

When first deploying to Heroku, or when making database schema changes, you may need to drop and recreate the database.

Reset the Heroku database

```
heroku pg:reset
```

Migrate the database schema.

```
heroku run bundle exec rake db:migrate
```

Seed the database with sample data.

```
heroku run bundle exec rake db:seed
```

# Checking the Health of Database
You can run a diagnostic test on the production database.

```
heroku pg:diagnose
```

# Releases
[Releases are tagged in the Github repository here.](https://github.com/addisonmartin/share-the-food/releases)

Releases are numbered according to x.y.z, where x: major release, y: minor release, z: bug fix, etc. 

# Environment Variables

Are stored locally, and not tracked by git, in the share-the-food/.env file (and the dotenv gem). If you add a new environment variable, make sure to add it on both Travis CI and Heroku, so it can be properly accessed during CI and deployment. 
