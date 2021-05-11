### `users`
|**column name** |  **data type** | **details**  |
|---|---|---|
| `id`  |  integer |not null, primary key   |
| `username`  |  string | not null, indexed, unique  |
|  `password_digest` | string  |not null   |
|  `session_token` |  string | not null, indexed, unique  |
|   `created_at`| datetime  | not null   |
| `updated_at`  |  datetime | not null  |

* index on `username, unique: true`
* index on `session_token, unique: true`

***

### `bills`
|  **column name** |  **data type** | **details**  |
|---|---|---|
| `id`  | integer  |not null, primary key   |
|  `lender_id` | integer  | not null, indexed, foreign key  |
| `ower_id`  | integer  |not null, indexed, foreign key   |
| `description ` | string  | not null  |
| `settlement`  | boolean  | not null  |
| `amount_owed`  | float  | not null  |
| `total_paid`  |  float |  not null |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |

* `lender_id` references `users`
* `ower_id` reference `users`
* index on `lender_id`
* index on `ower_id`


***

### `friends`
| **column name**  |  **data type** | **details**  |
|---|---|---|
| `id`  |  integer | not null, primary key  |
| `sending_id`  | integer  | not null, indexed, foreign key   |
| `receiving_id`  | integer  | not null, indexed, foreign key   |
|  `status` | string  | not null  |
|`created_at`   |  datetime | not null  |
|`updated_at`   |datetime   | not null  |

* `sending_id` references `users`
* `receiving_id` references `users`
*  index on `[sending_id, receiving_id], unique: true`
* index on `receiving_id`


***
### `comments`

| **column name**  | **data type**  | **details**  |
|---|---|---|
|`id`   |  integer |not null, primary key   |
| `author_id`  | integer  |not null, indexed, foreign key   |
| `bill_id`  |  integer | not null, indexed, foreign key  |
|  `body` |  string |  not null |
|  `created_at` | datetime  | not null   |
| `updated_at`  |  datetime | not null  |
* `author_id` references `users`
* `bill_id` references `bills`
* index on `author_id`
* index on `bill_id`