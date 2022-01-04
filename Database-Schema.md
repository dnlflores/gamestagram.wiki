# `users`
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| user_name | varchar | not null |
| email | varchar | not null, indexed, unique |
| hashed_password | varchar | |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* index on `email, unique:true`

# `images`
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| caption | varchar | not null |
| content | text | not null |
| user_id | integer | not null, foreign key |
| created_at | timestamp | not null |
| updated_at | timestamp |not null |
* `user_id` references `users` table

# `comments`
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| content | text | not null |
| user_id | integer | not null, foreign key |
| image_id | integer | not null, foreign key |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* `user_id` references `users` table
* `image_id` references `images` table

# `likes`
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| user_id | integer | not null, indexed, foreign key |
| image_id | integer | not null, indexed, foreign key |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* `user_id` references `users` table
* `image_id` references `images` table
* Unique indexed on `[user_id, image_id]`

# `follows`
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| follower_id | integer | not null, foreign key |
| user_id | integer | not null, foreign key |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* `follower_id` references `users` table
* `user_id` references `users` table

![database schema image](https://res.cloudinary.com/blvckmagic/image/upload/v1641340680/Gamestagram/Gamestagram_1_jm3hl4.png)