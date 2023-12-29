### Ecto-Migrationstypen für PostgreSQL-Datenbank

#### Event-Tabelle
| Attribut           | Ecto-Datentyp      | Primärschlüssel | Fremdschlüssel |
|--------------------|--------------------|-----------------|----------------|
| id                 | :uuid              | Ja              | Nein           |
| title              | :string            | Nein            | Nein           |
| description        | :text              | Nein            | Nein           |
| location           | :string            | Nein            | Nein           |
| creation_date      | :naive_datetime    | Nein            | Nein           |
| image_urls         | :text              | Nein            | Nein           |
| additional_info    | :text              | Nein            | Nein           |

#### Ticket-Tabelle
| Attribut            | Ecto-Datentyp      | Primärschlüssel | Fremdschlüssel |
|---------------------|--------------------|-----------------|----------------|
| id                  | :uuid              | Ja              | Nein           |
| event_id            | :uuid              | Nein            | Ja             |
| buyer_wallet_address| :string            | Nein            | Nein           |
| purchase_date       | :naive_datetime    | Nein            | Nein           |
| purchase_order      | :integer           | Nein            | Nein           |

#### Benutzer-Tabelle (Optional)
| Attribut            | Ecto-Datentyp      | Primärschlüssel | Fremdschlüssel |
|---------------------|--------------------|-----------------|----------------|
| id                  | :uuid              | Ja              | Nein           |
| wallet_address      | :string            | Nein            | Nein           |
| name                | :string            | Nein            | Nein           |
| email               | :string            | Nein            | Nein           |
| registration_date   | :naive_datetime    | Nein            | Nein           |
| nonce               | :string            | Nein            | Nein           |

### Solidity-Datentypen für Smart Contracts

#### Event-Struct
| Attribut              | Solidity-Datentyp |
|-----------------------|-------------------|
| eventID               | uint256           |
| ticketAnzahl          | uint256           |
| ticketPreis           | uint256           |
| erstellerAdresse      | address           |
| verkaufterTickets     | uint256           |

#### Ticket-Struct
| Attribut              | Solidity-Datentyp |
|-----------------------|-------------------|
| ticketID              | uint256           |
| eventID               | uint256           |
| käuferAdresse         | address           |
| status                | bool              |
