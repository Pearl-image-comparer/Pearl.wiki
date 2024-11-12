During development you will need a PostgreSQL database for storing observations. You can simply set it up using Docker like so: `docker run -p 5432:5432 -e POSTGRES_PASSWORD=postgres postgres:latest`. You may use another password if you'd like, but the database is running on your local computer so that's not critical. After that add this to your `.env` file:
```env
POSTGRES_URI="postgres://postgres:postgres@localhost:5432/postgres"
```
The format is something like this:
```env
POSTGRES_URI="postgres://<username>:<password>@<host>:<port>/<dbname>"
```

### Database design

PK = primary key  
N = nullable

```mermaid
---
title: Observations
---
erDiagram
    OBSERVATION {
        int id "PK"
        varchar(255) title ""
        text description ""
        point location ""
        varchar(255) picture "N"
        timestamp date ""
    }
```