![Screenshot 2025-02-18 150926](https://github.com/user-attachments/assets/aaee7efe-7bf1-410d-909d-19fd7f603069)









# Database Schema

## Users
| Column Name     | Data Type | Details                   |
|----------------|-----------|---------------------------|
| id             | Integer   | Primary Key               |
| username       | String    | Not Null, Unique         |
| email          | String    | Not Null, Unique         |
| hashed_password| String    | Not Null                 |
| created_at     | DateTime  | Not Null                 |
| updated_at     | DateTime  | Not Null                 |

## Transactions
| Column Name      | Data Type | Details                    |
|-----------------|-----------|----------------------------|
| id              | Integer   | Primary Key                |
| user_id         | Integer   | Foreign Key (Users)        |
| category_id     | Integer   | Foreign Key (Categories)   |
| amount          | Decimal   | Not Null                  |
| description     | String    | Not Null                  |
| type            | Enum      | 'income'/'expense'        |
| transaction_date| Date      | Not Null                  |
| created_at      | DateTime  | Not Null                  |
| updated_at      | DateTime  | Not Null                  |

## Categories
| Column Name | Data Type | Details                    |
|------------|-----------|----------------------------|
| id         | Integer   | Primary Key                |
| user_id    | Integer   | Foreign Key (Users)        |
| name       | String    | Not Null                  |
| description| String    |                           |
| created_at | DateTime  | Not Null                  |
| updated_at | DateTime  | Not Null                  |