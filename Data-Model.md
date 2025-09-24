```mermaid
---
config:
  theme: redux-dark
  layout: elk
---
erDiagram
    SNAPPMAP ||--o{ SNAPP : contains
    GROUP ||--|{ SNAPPMAP : has
    GROUP ||--o{ USER : includes
    USER ||--o{ GROUP : creates
    SNAPP ||--|| USER : belongs_to
    USER {
        string id
        string username
        string password
        string email
        string gender
        string usecase
        string birthyear
        array snapps
        array stars
    }
    SNAPP {
        string uuid
        date date_created
        string location
        string author
        array likes
        array stars
        array tomatoes
    }
    SNAPPMAP {
        string id
        string name
        date time_start
        date time_end
        array snapps
        bool allow_roll
    }
    GROUP {
        string id
        string name
        array members
        array snappmaps
        array admins
        string creator
    }
```