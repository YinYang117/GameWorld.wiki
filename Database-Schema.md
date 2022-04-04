# Database Schema

## Users
| column name    | data type     | details     |
|----------------|---------------|-------------|
| id            | integer      | not null, primary key |
| username | string(3-60) | not null |
| email | string(6-256) | not null, unique |
| firstname | string(2-60) | not null |
| lastname | string(2-100) | not null |
| title | string(3-30) | allows null |
| hashed_password | string.binary | not null |
| created_at | datetime | not null|
| updated_at | datetime | not null|


## Products
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| ownerId | integer | not null |
| productTitle | string(4-40) | not null |
| mainImage | string(4-256) | not null |
| mainImageAlt | string(2-256) | not null |
| description | text(min:40) | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

ownerId references user.id

## Discussion
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| userId | integer | not null |
| productId | integer | not null |
| message | text | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

userId references user.id
productId references product.id

## Tags
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| tags | string(3-30) | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

## Product Tags
| column name | data type | details |
|-------------|-----------|---------|
| productId | integer | not null |
| tagId | integer | not null |

Joins products to tags in many to many

