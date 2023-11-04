### Users Table

column name | data type | details
-- | -- | --
id | integer | not null, primary key
username | string | not null, unique
email | string | not null, unique
created_at | datetime | not null
updated_at | datetime | not null

### Products Table

column name | data type | details
-- | -- | --
id | integer | not null, primary key
name | string | not null
description | string | not null
price | decimal | not null
seller | integer | not null, foreign key( users.id )
created_at | datetime | not null
updated_at | datetime | not null

* `seller` references `users` table

### Reviews Table

column name | data type | details
-- | -- | --
id | integer | not null, primary key
review | string | not null
reviewer | integer | not null, foreign key( users.id )
reviewed_product | integer | not null, foreign key( products.id )
created_at | datetime | not null
updated_at | datetime | not null

* `reviewer` references `users` table
* `reviewed_product` references `products` table

### Favorites Table

column name | data type | details
-- | -- | --
id | integer | not null, primary key
fav_product | integer | not null, foreign key( products.id )
favorited_by | integer | not null, foreign key ( users.id )
created_at | datetime | not null
updated_at | datetime | not null

* `fav_product` references `products` table
* `favorited_by` references `users` table

### Orders Table

column name | data type | details
-- | -- | --
id | integer | not null, primary key
product_ordered | integer | not null, foreign key( products.id )
buyer | integer | not null, foreign key ( users.id )
created_at | datetime | not null
updated_at | datetime | not null

* `product_ordered` references `products` table
* `buyer` references `users` table



