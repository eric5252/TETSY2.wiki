`
User Table
`

|Column Name    | Data Type     | Details |
| ------------- |:-------------:| -----:|
|    id         | integer       | not null, primary key |
|    username   | string        | not null, indexed, unique|
|    email      | string        | not null, indexed, unique|
|password_digest| string        | not null|
|session_token  | string        | not null, indexed, unique|


`
Product Table
`

|Column Name    | Data Type     | Details |
| ------------- |:-------------:| -----:|
|    id       | integer       | not null, primary key |
|    name       | string        | not null|
| description   | string        | not null|
|    user_id    | integer       | not null, indexed ,foreign key|
|   review_id   | integer       | not null, indexed ,foreign key|
|  categories_id | integer       | not null, indexed ,foreign key|

user_id references users

categories_id references categories

index on user_id

`
Review Table
`

|Column Name    | Data Type     | Details |
| ------------- |:-------------:| -----:|
|    id         | integer       | not null, primary key |
|    user_id    | integer       | not null,  indexed ,foreign key|
|    product_id  | integer       | not null, indexed ,foreign key|

user_id references users

product_id references products

`
Categories Table
`

|Column Name    | Data Type     | Details |
| ------------- |:-------------:| -----:|
|    id         | integer       | not null, primary key |
|    user_id    | integer       | not null,  indexed ,foreign key|
|    product_id  | integer       | not null, indexed ,foreign key|