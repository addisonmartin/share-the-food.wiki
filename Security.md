See the testing section for the static code analyzer.

SQL Inject. when using filters https://guides.rubyonrails.org/security.html#sql-injection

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