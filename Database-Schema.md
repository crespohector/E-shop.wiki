## `users`

| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | Integer   | Not Null, Primary Key |
| username       | String    | Not Null              |
| email          | String    | Not Null, unique      |
| hashed_password| String    | Not Null              |

* unique: true`

## `products`

| Column Name | Data Type   | Details               |
|-------------|-------------|-----------------------|
| id          | Integer     | Not Null, Primary Key |
| title       | String(150) | Not Null              |
| price       | Integer     | Not Null              |
| description | String      | Not Null              |
| image       | String      | Not Null              |
| category    | String(99)  | Not Null              |


## `orders`

| Column Name | Data Type   | Details               |
|-------------|-------------|-----------------------|
| id          | Integer     | Not Null, Primary Key |
| userId      | Integer     | Not Null, Foreign Key |
| date        | DateTime    | Not Null              |

* `user_id` references `users` table

## `orders_products`

| Column Name | Data Type   | Details               |
|-------------|-------------|-----------------------|
| orderId     | Integer     | Not Null, Primary Key |
| productId   | Integer     | Not Null, Foreign Key |
| quantity    | DateTime    | Not Null              |

* `orderId` references `orders` table
* `productId` references `products` table

