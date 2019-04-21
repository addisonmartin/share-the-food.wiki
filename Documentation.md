## Project Board
Issues and their details and status can be tracked on the [project board.](https://github.com/addisonmartin/share-the-food/projects/1)

## Entity Model Diagram
Navigate to the project's root folder.

```
cd share-the-food
```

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