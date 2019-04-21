This wiki is a good starting place.

## Entity Model Diagram
An entity-model relationship diagram (erd) can be automatically generated from the database schema files, and output as a pdf.

```
bundle exec erd
```

## Annotate Schema Information into Source Files
Information about the current database schema can be automatically added as comments to the top of relevant source files. 

Navigate to the project's root folder.

```
cd share-the-food
```

Install all dependencies.

```
bundle install
```

Run the annotate command.

```
annotate
```