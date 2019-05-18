The section gives an overview of the various project configuration files, and what they are each used for.

[**If you encounter any errors with this wiki, or the project in general, please submit a new issue!**](https://github.com/addisonmartin/share-the-food/issues/new)

# Ruby Version

The project's Ruby version is specified in share-the-food/.ruby-version. Most Ruby language managers will search for and use that file by default.

[Current Ruby version.](https://github.com/addisonmartin/share-the-food/blob/master/.ruby-version)

# Environment

Ruby on Rails runs in three different environments: development, test, and production. Specific Gems can be installed for specific versions, [see the Gemfile](https://github.com/addisonmartin/share-the-food/blob/master/Gemfile).

Environment specific configuration is handled in share-the-food/environments/development.rb, etc.

# Environment Variables

Certain environment variables are not stored directly in source code or files tracked by Git. Instead, the dotenv Gem is used. Environment variables are stored locally in share-the-food/.env. 

For Travis CI and Heroku, their web GUI is used to manually configure environment variables.

# Project Dependencies

A list of all the project's dependencies can be found in the [Gemfile](https://github.com/addisonmartin/share-the-food/blob/master/Gemfile). Dependencies are split by the environment. 

In the Gemfile, all versions are manually specified, exact for the minor version in which case the latest version is used. This means each Gem declaration in the Gemfile is followed by a version specification of the following form:
```
'~> X.X.0'
```

[The latest Gem versions can be found here.](https://rubygems.org/)

# Database

## PostgreSQL

share-the-food/config/database.yml

## Active Storage (Images)

# Routes

share-the-food/config/routes.rb

rails routes

# User Authorization

cancancan model/ability.rb

# Travis CI

share-the-food/.travis.yml

# Web Server (Puma)

share-the-food/config/puma.rb

# Heroku (Procfile)

share-the-food/Procfile

Whatever is in the config/environments/* files...

# Rubocop

share-the-food/.rubocop.yml

# Sonarqube

share-the-food/sonar-project.properties