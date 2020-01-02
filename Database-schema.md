## Database Schema

### Users

| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| first_name      | string | not null |
| last_name      | string      |  not null |
| email | string      |    not null, unique, indexed |
| password_digest | string      |    not null |
| session_token | string      |    not null, unique, indexed |
| location | string      |    not null |
| image_url | string      |     |
| created_at | datetime     |    not null |
| updated_at | datetime     |    not null |

### Routes

| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

### Workouts

| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| user_id      | integer | not null, foreign key, indexed |
| activity | string      |    not null, indexed |
| title | string      |    not null |
| created_at | datetime     |    not null |
| updated_at | datetime     |    not null |
| distance | string     |    not null |
| elevation | string     |    not null |
| total_time | string     |    not null |
| personal_record | boolean    |   includes: [true, false]|

### Kudos

| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| user_id      | integer | not null, foreign key, indexed |
| workout_id      | integer     |  not null, foreign key, indexed |
| created_at | datetime     |    not null |
| updated_at | datetime     |    not null |

* index on `[user_id, workout_id], unique: true`

### Followers

| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| user_id      | integer | not null, foreign key |
| follower_id      | integer | not null, foreign key |

