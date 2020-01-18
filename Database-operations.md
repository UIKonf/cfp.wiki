## Download a snapshot of the database

```bash
heroku pg:backups:capture
heroku pg:backups:download
```

## Load backup in a local database

```bash
pg_restore --verbose --clean --no-acl --no-owner \
  -h localhost \
  -U <username> \
  -d cfp_development latest.dump
```

:warning: Be mindful.

[Documentation](https://devcenter.heroku.com/articles/heroku-postgres-import-export).