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
        text description "N"
        point location ""
        varchar(255) picture "N"
    }
```