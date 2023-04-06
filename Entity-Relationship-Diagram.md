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
  }

  TAG_CATEGORY {
    string name
  }

  ALBUM {
    string title
    date created
  }

    IMAGE }|--o{ TAG : contains
    TAG_CATEGORY }o--o{ TAG : has
    ALBUM }o--o{ IMAGE : contains
```