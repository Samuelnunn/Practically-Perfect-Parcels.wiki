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


## `Items`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer        | not null, primary key          |
| `itemName`        | string (100)   | not null                       |
| `itemDescription` | text      | not null                       |
| `review`          | text      | not null                       |
| `price`           | float     | not null       |
| `shopperId`         | integer   | not null, foreign key          |
| `cartId`         | integer   | not null, foreign key          |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `shopperId` references `Users` table
- `cartId` references `ShoppingCarts` table
- Sequelize `belongsTo` `Users` association
- Sequelize `belongsToMany` `Users` associatio


## `ShoppingCarts`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer        | not null, primary key          |
| `shopperId`         | integer   | not null, foreign key          |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `shopperId` references `Users` table
- Sequelize `hasMany` `items` association

## `CartItems`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer        | not null, primary key          |
| `cartId`         | integer   | not null, foreign key          |
| `price`           | float     | not null       |
| `quantity`           | integer     | not null       |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `cartId` references `ShoppingCarts` table
- Sequelize `hasMany` `items` association
