# `users`
| column name | data type |      details        |
|-------------|-----------|---------------------|
| id          | integer   | not null, primary key|
| username    | string    | not null, unique |
| firstName   | string    | not null |
| lastName    | string    | not null |
| email | string | not null, unique, indexed |
| password | binary(hashed) | not null |
| created_at | datetime | not null |
| updated-at | datetime | not null |
* unique: true on `username` and `email`
* indexed on `email`

# `stories`
| column name | data type |      details        |
|-------------|-----------|---------------------|
| id          | integer   | not null, primary key|
| content     | text      | not null            |
| image | url | not null |
| category | string | not null |
| location | string | not null |
| userId | integer | not null, foreignKey |
| created_at | datetime | not null |
| updated-at | datetime | not null |
* `userId` references `users` table

# `comments`
| column name | data type |      details        |
|-------------|-----------|---------------------|
| id          | integer   | not null, primary key|
| content | string | not null |
| userId    | integer | not null, foreignKey |
| storiesId   | integer | not null, foreignKey |
| created_at | datetime | not null |
| updated-at | datetime | not null |
* `userId` references `users` table
* `storiesId` references `stories` table

# `likes`
| column name | data type |      details        |
|-------------|-----------|---------------------|
| id          | integer   | not null, primary key|
| count       | integer   | not null            |
| userId      | integer   | not null, foreignKey, indexed|
| storiesId   | integer   | foreignKey, indexed |
| commentId   | integer   | foreignKey, indexed |
| created_at  | datetime  | not null            |
| updated-at  | datetime  | not null            |
* `userId` references `users` table.
* `storiesId` references `stories` table.
* `commentId` references `comments` table.
* Unique index on `[userId, storiesId]`
* Unique index on `[userId, commentId]`

# `followers`
| column name | data type |      details        |
|-------------|-----------|---------------------|
| id          | integer   | not null, primary key|
| userId      | integer   | not null, foreignKey, indexed|
| followersId | integer   | not null, foreignKey, indexed|            
* `userId` references `users` table.
* `followersId` references `users` table.
* Index on `[userId, follwersId]`

