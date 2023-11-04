
<img width="1220" alt="Craftsy_DB_schema" src="https://github.com/wtorresjr/Craftsy-Etsy-Clone/assets/122242426/84fc7ed8-c487-42f8-8b60-284d43c49fee">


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
price | decimal | not null
user_id | integer | not null, foreign key( users.id )
created_at | datetime | not null
updated_at | datetime | not null

* `user_id` references `users` table

### Reviews Table

column name | data type | details
-- | -- | --
id | integer | not null, primary key
review | string | not null
reviewer_id | integer | not null, foreign key( users.id )
reviewed_product_id | integer | not null, foreign key( products.id )
created_at | datetime | not null
updated_at | datetime | not null

* `reviewer` references `users` table
* `reviewed_product` references `products` table

### Favorites Table

column name | data type | details
-- | -- | --
id | integer | not null, primary key
fav_product_id | integer | not null, foreign key( products.id )
favorited_by | integer | not null, foreign key ( users.id )
created_at | datetime | not null
updated_at | datetime | not null

* `fav_product_id` references `products` table
* `favorited_by` references `users` table

### Orders Table

column name | data type | details
-- | -- | --
id | integer | not null, primary key
product_ordered_id | integer | not null, foreign key( products.id )
buyer_id | integer | not null, foreign key ( users.id )
created_at | datetime | not null
updated_at | datetime | not null

* `product_ordered_id` references `products` table
* `buyer_id` references `users` table



