This section will show you how to run all the system tests, as well as how to add new tests.

## Running the Tests

Navigate into the project's root folder.

```
cd share-the-food/
```

Run the unit tests.

```
rails test
```

Run the system, i.e. feature, tests.

```
rails test:system
```

## Continuous Integration

Each commit and pull request has all tests automatically run by [Travis CI.](https://travis-ci.org/addisonmartin/share-the-food) The master branch is protected, you cannot commit directly into it. Instead, create another branch, make your changes, then create a pull request into master. Only once all tests have passed can the pull request be merged.
