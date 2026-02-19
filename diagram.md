```mermaid
erDiagram
    POSITIONS ||--o{ EMPLOYEES : "имеет"
    DEPARTMENT_TYPES ||--o{ DEPARTMENTS : "классифицирует"
    DEPARTMENT_TYPES ||--o{ EMPLOYEES : "принадлежит"
    DEPARTMENTS ||--o{ EMPLOYEES : "включает"
    BRANCHES ||--o{ EMPLOYEES : "расположен"
    PROJECTS ||--o{ EMPLOYEES : "выполняет"

    EMPLOYEES {
        int id PK
        varchar full_name
        decimal salary
        int position_id FK
        int department_type_id FK
        int department_id FK
        date hire_date
        int branch_id FK
        int project_id FK
    }
    POSITIONS {
        int id PK
        varchar name
    }
    DEPARTMENT_TYPES {
        int id PK
        varchar name
    }
    DEPARTMENTS {
        int id PK
        varchar name
        int type_id FK
    }
    BRANCHES {
        int id PK
        varchar code
        text address
    }
    PROJECTS {
        int id PK
        varchar name
    }
