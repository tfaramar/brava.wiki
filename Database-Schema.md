
### Users

| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| first_name      | string | not null |
| last_name      | string      |  not null |
| email | string      |    not null, unique, indexed |
| password_digest | string      |    not null |
| session_token | string      |    not null, unique, indexed |
| city | string      |    optional |
| state | string      |    optional |
| country | string      |    optional |
| start_time | timestamp    |    not null |
| created_at | datetime     |    not null |
| updated_at | datetime     |    not null |

* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many :activities`

### Routes

| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
| more      | info | to come |
| work      | in      |   progress |
| created_at | datetime     |    not null |
| updated_at | datetime     |    not null |

### Activities

| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| user_id      | integer | not null, foreign key, indexed |
| type | integer      |    not null, indexed |
| title | string      |    not null |
| distance | integer     |    not null, default: 0 |
| elevation | integer     |    not null, default: 0 |
| elapsed_time | integer     |    not null, default: 0 |
| route_id | integer    |  optional   |
| personal_record | boolean    |   not null, default: false |
| created_at | datetime     |    not null |
| updated_at | datetime     |    not null |

* activity stats will default to 0
* pace will be calculated in the model
* type integer will be translated to activity string in model
* `elapsed_time` will be represented in seconds
* `has_many :kudos`
* `belongs_to :user` 

### Kudos

| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| user_id      | integer | not null, foreign key, indexed |
| activity_id      | integer     |  not null, foreign key, indexed |
| created_at | datetime     |    not null |
| updated_at | datetime     |    not null |

* index on `[user_id, activity_id], unique: true`
* a user can "give kudos to" any activity, including their own

### Follows

| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| user_id      | integer | not null, foreign key |
| follower_id      | integer | not null, foreign key |
| created_at | datetime     |    not null |
| updated_at | datetime     |    not null |

* index on `[user_id, follower_id], unique: true`
* both `user_id` and `follower_id` reference users

