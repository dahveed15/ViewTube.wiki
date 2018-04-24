## users
|column name    | data type  | details                     |
| ----------    | ---------- | -------                     |
| id            | integer    | null false, primary key     |
| username      | string     | null false, indexed, unique       |
| img_url       | string     | null false                  |
| session_token | string     | null false, indexed, unique |
| password_digest | string | null false    |
| created_at    | datetime   | null false                  |
| updated_at    | datetime   | null false                  |