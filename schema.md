# users

| column name  | data type | details |
| ------------- | ------------- |
| id  | integer  | integer not null, primary key |
| email  | string  | not null, indexed, unique |
| username  | string  | not null, indexed, unique |
| password_digest  | string  | not null |
|session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on email, unique: true
* index on username, unique: true
* index on session_token, unique: true

| Tables   |      Are      |  Cool |
|----------|:-------------:|------:|
| col 1 is |  left-aligned | $1600 |
| col 2 is |    centered   |   $12 |
| col 3 is | right-aligned |    $1 |