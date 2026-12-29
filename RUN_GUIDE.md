# Run guide

## You need
- JDK 17 or newer
- [Maven](https://maven.apache.org/install.html), which downloads JavaFX and the PostgreSQL driver for you
- PostgreSQL running on `localhost:5432`

## Set up the database
```
psql -U postgres -c "CREATE DATABASE student_performance_db;"
psql -U postgres -d student_performance_db -f database/schema.sql
```

The app reads its database settings from these environment variables:

| Variable | Default |
|----------|---------|
| `DB_URL` | `jdbc:postgresql://localhost:5432/student_performance_db` |
| `DB_USER` | `postgres` |
| `DB_PASSWORD` | none, you must set it |

In PowerShell: `$env:DB_PASSWORD = "your password"`

## Run
```
mvn compile exec:java     # checks the database connection and adds test data
mvn compile javafx:run    # opens the app
```

On Windows you can use `test_db.bat` and `run.bat` instead.
