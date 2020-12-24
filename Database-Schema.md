Schema for PostgresQL using Sequelize ORM

## `Users`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `firstName`           | varchar(200)| not null, unique          |
| `lastName`           | varchar(200)| not null, unique          |
| `email`           | varchar(200)| not null, unique          |
| `hashedPassword`  | varchar(20) | not null                  |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |
- Sequelize `hasMany` `shoppingCarts` association


## `Products

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer        | not null, primary key          |
| `productName`        | string (100)   | not null                       |
| `productDescription` | text      | not null                       |
| `price`           | float     | not null       |
| `shopperId`         | integer   | not null, foreign key          |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `shopperId` references `Users` table
- Sequelize `belongsTo` `Users` association
- Sequelize `belongsToMany` `Users` associatio


## `ShoppingCarts`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer        | not null, primary key          |
| `quantity`           | integer     | not null       |
| `shopperId`         | integer   | not null, foreign key          |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `shopperId` references `Users` table
- Sequelize `hasMany` `CartItems` association
- Sequelize `belongsTo` `Users' association


## `CartItems`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer        | not null, primary key          |
| `cartId`         | integer   | not null, foreign key          |
| `productId`         | integer   | not null, foreign key          |
| `price`           | float     | not null       |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `cartId` references `ShoppingCarts` table
- `productId` references `productCarts` table
- 'belongsTo' Carts
- 'belongsTo' Products

## `Reviews`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer        | not null, primary key          |
| `productId`           | integer     | not null, foreign key       |
| `reviewId`         | integer   | not null, foreign key          |
| `reviewText`           | text     | not null       |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |


- Sequelize `belongsTo` `Users' association
- Sequelize `belongsTo` `Product' association


