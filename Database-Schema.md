### Schema for PostgresQL using Sequelize

![image](./images/merrymen.png)

`Users`
======

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `firstName`       | string    | not null                  |
| `lastName`        | string    | not null                  |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `hashedPassword`  | string    | not null                  |
| `createdAt`       | datetime  | not null                  |
| `updatedAt`       | datetime  | not null                  |

- unique index on `username`
- unique index on `email`
- Sequelize `hasMany` `Watchlists` association
- Sequelize `hasMany` `Positions` association
- Sequelize `hasMany` `BuyOrders` association
- Sequelize `hasMany` `SellOrders` association

`BuyOrders`
======

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`         | integer   | not null                  |
| `type`            | integer   | not null                  |
| `symbol`          | string    | not null                  |
| `price`           | string    | not null                  |
| `status`          | string    | not null                  |
| `hashedPassword`  | string    | not null                  |
| `createdAt`       | datetime  | not null                  |
| `updatedAt`       | datetime  | not null                  |

