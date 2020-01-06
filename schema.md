# Database Schema
## `users`
**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key
`username` | string | not null, indexed, unique
`email` | string | not null, indexed, unique
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## `videos`
**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key
`title` | string | not null, indexed
`description` | string | not null
`author_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null
* index on author_id references users
* index on author_id
* index on title

## `comment`
**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key
`content` | string | not null
`user_id` | integer | not null, indexed, foreign key
`video_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null
* index on user_id references users
* index on video_id references videos
* index on user_id
* index on video

## `video likes`
**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key
`user_id` | integer | not null, indexed, foreign key
`video_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null
* index on user_id references users
* index on video_id references videos
* index on [:video_id, :user_id], unique: true

## `comment likes`
**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key
`user_id` | integer | not null, indexed, foreign key
`comment_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null
* index on user_id references users
* index on comment_id references comments
* index on [:comment_id, :user_id], unique: true

## `views`
**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key
`user_id` | integer | not null, indexed, foreign key
`video_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null
* index on user_id references users
* index on video_id references videos

## `subscribe`
**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key
`channel_id` | integer | not null, indexed, foreign key
`subscriber_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null
* index on channel_id references users
* index on subscriber_id references videos