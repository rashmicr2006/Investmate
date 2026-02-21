# ER Diagram for Investmate Project

```mermaid
erDiagram
    User ||--o{ PortfolioItem : owns

    User {
        string id PK
        string name
        string email UK
        string password
    }

    PortfolioItem {
        string symbol
        number quantity
        number buyPrice
        date buyDate
    }
