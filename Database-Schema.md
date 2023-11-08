
<img width="1205" alt="Craftsy_DB_Schema" src="https://github.com/wtorresjr/Craftsy-Etsy-Clone/assets/122242426/c4436723-7a89-4e63-b6f9-46c9c92745b1">

### Users Table

column name | data type | details
-- | -- | --
id | integer | not null, primary key
username | string | not null, unique
email | string | not null, unique
first_name | string | not null
last_name | string | not null
password | string | not null
created_at | datetime | not null
updated_at | datetime | not null

### Products Table

column name | data type | details
-- | -- | --
id | integer | not null, primary key
name | string | not null
description | string | not null
quantity | integer | not null
price | decimal | not null
preview_image_url | string | not null
user_id | integer | not null, foreign key( users.id )
created_at | datetime | not null
updated_at | datetime | not null

* `user_id` references `users` table

### Reviews Table

column name | data type | details
-- | -- | --
id | integer | not null, primary key
review | string | not null
user_id | integer | not null, foreign key( users.id )
product_id | integer | not null, foreign key( products.id )
created_at | datetime | not null
updated_at | datetime | not null

* `user_id` references `users` table
* `product_id` references `products` table

### Favorites Table

column name | data type | details
-- | -- | --
id | integer | not null, primary key
product_id | integer | not null, foreign key( products.id )
user_id | integer | not null, foreign key ( users.id )
created_at | datetime | not null
updated_at | datetime | not null

* `product_id` references `products` table
* `user_id` references `users` table

### Cart Table

column name | data type | details
-- | -- | --
id | integer | not null, primary key
product_id | integer | not null, foreign key( products.id )
user_id | integer | not null, foreign key ( users.id )
order_id | integer 
is_purchased | boolean | not null
created_at | datetime | not null
updated_at | datetime | not null

* `product_id` references `products` table
* `user_id` references `users` table

### Product_Images Table

column name | data type | details
-- | -- | --
id | integer | not null, primary key
product_id | integer | not null, foreign key( products.id )
image_url | string| not null
preview | boolean | not null
created_at | datetime | not null
updated_at | datetime | not null

* `product_id` references `products` table

### Review_Images Table

column name | data type | details
-- | -- | --
id | integer | not null, primary key
review_id | integer | not null, foreign key( reviews.id )
image_url | string| not null
created_at | datetime | not null
updated_at | datetime | not null

* `review_id` references `reviews` table