See the testing section for the static code analyzer.

SQL Inject. when using filters https://guides.rubyonrails.org/security.html#sql-injection

[**If you encounter any errors with this wiki, or the project in general, please submit a new issue!**](https://github.com/addisonmartin/share-the-food/issues/new)


# Bundler Audit
Navigate to the project's root folder.

```
cd share-the-food/
```

Run the audit command on the Rails dependency manager.

```
bundle audit
```

Update any package versions that are insecure.