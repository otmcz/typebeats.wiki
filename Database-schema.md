# `users`
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| username | varchar | not null |
| email | varchar | not null, indexed, unique |
| hashedPassword | varchar | |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
* index on `email, unique:true`

# `beats`
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| title | varchar(100) | not null |
| imageUrl | varchar | not null |
| audioUrl | varchar | not null |
| userId | integer | not null, foreign key |
| key| integer | not null, foreign key |
| genreId | integer | not null, foreign key |
| createdAt | timestamp | not null |
| updatedAt | timestamp |not null |
* `userId` references `users` table
* `genreId` references `genres` table

# `comments`
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| content | text | not null |
| userId | integer | not null, foreign key |
| beatId | integer | not null, foreign key |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
* `userId` references `users` table
* `beatId` references `beats` table

# `likes`
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| userId | integer | not null, indexed, foreign key |
| beatId | integer | not null, indexed, foreign key |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
* `userId` references `users` table
* `beatId` references `beats` table
* Unique indexed on `[userId, beatId]`

# `genres`
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| name | varchar | not null, primary key |


