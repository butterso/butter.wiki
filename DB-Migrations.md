Whenever you make changes to a model, the database needs to be kept in sync.

```
> docker-compose run api python manage.py makemigrations
> docker-compose run api python manage.py migrate
```

See [Django Migrations Worflow](https://docs.djangoproject.com/en/2.0/topics/migrations/#workflow) for more info.

To deploy new database changes in production, run a new ECS `db_migrate` task.