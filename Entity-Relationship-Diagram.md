A work in progress.

```mermaid
erDiagram
  IMAGE {
    number id
    string source
  }

  TAG {
    number id
    string name
    created_at date
    updated_at date
  }

  TAG_CATEGORY {
    string name
    string color
    created_at date
    updated_at date
  }

  ALBUM {
    string title
    date created
  }

  COLLECTION {
    string title
  }

    IMAGE }|--o{ TAG : contains
    TAG_CATEGORY |o--o{ TAG : has
    ALBUM }o--o{ IMAGE : contains
    ALBUM }o--o{ TAG : has
    COLLECTION }o--|{ TAG : has
```