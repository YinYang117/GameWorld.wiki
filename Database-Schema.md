# Database Schema

## Users
| column name    | data type     | details     |
|----------------|---------------|-------------|
| id            | integer      | not null, primary key |
| username | string(4-60) | not null |
| email | string(6-256) | not null, unique |
| hashed_password | string.binary | not null |
| created_at | datetime | not null|
| updated_at | datetime | not null|


## Products
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| user_id | integer | not null |
| mainImage | string(4-256) | not null |
| mainImageAlt | string(2-256) | not null |
| description | string | |
| price | string(1-256) | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |


## Reviews
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| user_id | integer | not null |
| product_id | integer | not null |
| title | string | not null |
| description | string | not null |
| rating | integer | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |