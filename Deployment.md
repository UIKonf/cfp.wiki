The application is deployed using [Heroku](https://dashboard.heroku.com/teams/uikonf/apps).

## Deploying the application

```bash
git push heroku master
```

## Running a migration after the application is deployed

```bash
heroku run rails db:migrate
```

## Rolling back a failed deployment

Roll back to the previous version:

```bash
heroku rollback
```

You might have to also rollback the database changes:

```bash
heroku run rails db:rollback
```

Roll back to a specific version:

```bash
heroku rollback <version>
```

List all application versions:

```bash
heroku releases
```