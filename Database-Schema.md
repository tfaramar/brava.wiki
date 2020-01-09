
### Users

| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| first_name      | string | not null |
| last_name      | string      |  not null |
| email | string      |    not null, unique, indexed |
| password_digest | string      |    not null |
| session_token | string      |    not null, unique, indexed |
| city | string      |    not null |
| state | string      |    not null |
| country | string      |    not null |
| created_at | datetime     |    not null |
| updated_at | datetime     |    not null |

### Routes

| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
| more      | info | to come |
| work      | in      |   progress |
| zebra stripes | are neat      |    $1 |

### Activities

| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| user_id      | integer | not null, foreign key, indexed |
| type | integer      |    not null, indexed |
| title | string      |    not null |
| created_at | datetime     |    not null |
| updated_at | datetime     |    not null |
| distance | string     |    not null |
| elevation | string     |    not null |
| elapsed_time | string     |    not null |
| coordinates | string     |     |
| personal_record | boolean    |   includes: [true, false]|

### Kudos

| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| user_id      | integer | not null, foreign key, indexed |
| activity_id      | integer     |  not null, foreign key, indexed |
| created_at | datetime     |    not null |
| updated_at | datetime     |    not null |

* index on `[user_id, activity_id], unique: true`

### Followers

| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| user_id      | integer | not null, foreign key |
| follower_id      | integer | not null, foreign key |

