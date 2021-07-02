## Users
| column name | datatype | details |
|---|---|---|
| id | integer | not null, primary key |
| username | string | not null, indexed, unique |
|display_name|string|not null, indexed, unique|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not_null|

* `index on username, unique: true`
* `index on session_token, unique: true`
* `index on display name, unique: true`

## Products
| column name | datatype | details |
|---|---|---|
|id|integer|not null, primary key|
|price|decimal|not null|
|seller_id|integer|not null, indexed, foreign key|
|title|string|not null|
|description|text|not null|
|created_at|datetime|not null|
|updated_at|datetime|not_null|

* `index on seller_id`
* `seller_id references users`

## Cart_items
| column name | datatype | details |
|---|---|---|
|id|integer|not null, primary key|
|product_id|integer|not null, indexed, foreign key|
|user_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not_null|

* `index on product_id`
* `index on user_id`
* `product_id references products`
* `user_id references users`

## Reviews
| column name | datatype | details |
|---|---|---|
|id|integer|not null, primary key|
|author_id|integer|not null, indexed, foreign key|
|rating|integer|not null|
|body|text|not null|
|product_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not_null|

* `index on product_id`
* `index on author_id`
* `author_id references users`
* `product_id references products`