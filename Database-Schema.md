### Users Table

column name | data type | details
-- | -- | --
id | integer | not null, primary key
username | string | not null, unique
email | string | not null, unique
created_at | datetime | not null
updated-at | datetime | not null

### Products Table

column name | data type | details
-- | -- | --
id | integer | not null, primary key
name | string | not null
description | string | not null
price | decimal | not null
seller | integer | not null, foreign key( user.id )
created_at | datetime | not null
updated-at | datetime | not null

### Reviews Table

column name | data type | details
-- | -- | --
id | integer | not null, primary key
review | string | not null
reviewer | integer | not null, foreign key( user.id )
product | integer | not null, foreign key( product.id )
created_at | datetime | not null
updated-at | datetime | not null

### Orders Table

column name | data type | details
-- | -- | --
id | integer | not null, primary key
product | integer | not null, foreign key( product.id )
buyer | integer | not null, foreign key ( user.id )
created_at | datetime | not null
updated-at | datetime | not null



