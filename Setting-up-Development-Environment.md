These instructions will get you a copy of the project up and running on your local machine for development and testing purposes. See deployment for notes on the production environment.

### Prerequisites

You will need:
* Git.
* Ruby, or a Ruby language version manager such as rbenv.
* Ruby on Rails.

### Cloning the Project

First, clone the repository onto your local machine.

```
git clone https://github.com/addisonmartin/share-the-food.git
```

Navigate into the project's root folder.

```
cd share-the-food/
```

Next, checkout a branch other than master, as it is protected.

```
git checkout development
```

## Installation

Install all the project's dependencies (Rubygems) using Bundler.

```
bundle install
```

Create the database on your local machine.

```
bundle exec rake db:create
```

Migrate the database schema into the newly created database.

```
bundle exec rake db:migrate
```

Seed some sample data into the newly created database.

```
bundle exec rake db:seed
```

### Launching the Server

Navigate into the project's root folder.

```
cd share-the-food/
```

Start the server.

```
rails server
```

Open your web browser, and visit the site.

```
localhost:3000
```

Press crtl+c to stop the server.
