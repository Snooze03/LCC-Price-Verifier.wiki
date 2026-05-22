This page outlines the database schema and relationships for `central_server`.

---

The diagram below represents the current database structure. If you modify the Prisma schema, update this diagram accordingly.

## Entity Relationship Diagram
![erd](https://raw.githubusercontent.com/Snooze03/LCC-Price-Verifier/master/.github/wiki-images/ERD.png)

## Stores Model
| Field | Type | Modifiers | Description |
| :--- | :--- | :--- | :--- |
| `store_id` | `Int` | `PK` | Unique identifier for the store. Primary key. |
| `id` | `Int` | `Unique`, `Autoincrement` | Unique auto-incrementing surrogate identifier. |
| `password` | `String` | `VarChar(255)` | Password for the store account. |
| `location` | `String` | `VarChar(255)` | Physical location, city, or branch name descriptor. |
| `endpoint` | `String` | `VarChar(255)`, `default("10.0.3.46:3306")` | The endpoint the `local_client` uses to fetch requests. |

## Config Model
| Field | Type | Modifiers | Description |
| :--- | :--- | :--- | :--- |
| `id` | `Int` | `PK`, `Autoincrement` | Primary key identifier for the configuration. |
| `store_id` | `Int` | `FK`, `Indexed` | Foreign key referencing `stores.store_id`. |
| `connection_type` | `Enum` | `config_connection_type` | Database connection type (`mysql`, `mariadb`, `postgres`). |
| `db_user` | `String` | `VarChar(255)` | Database `user` in the local store. |
| `db_password` | `String` | `VarChar(255)` | Password for the database `user`. |
| `host` | `String` | `VarChar(255)` | Host of Database. |
| `port` | `String` | `VarChar(255)` | Port of database. |
| `db_name` | `String` | `VarChar(255)` | Database instance name. |
| `image_path` | `String` | `VarChar(255)` | Storage path directory in the `local_server` instance. |