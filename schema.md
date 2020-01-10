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
`description` | string | 
`author_id` | integer | not null, indexed, foreign key
`view_counts` | integer | not null, default: 0
`created_at` | datetime | not null
`updated_at` | datetime | not null
* index on author_id references users
* index on author_id
* index on title

## `comments`
**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key
`content` | text | not null
`user_id` | integer | not null, indexed, foreign key
`video_id` | integer | not null, indexed, foreign key
`parent_comment_id` | integer | indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null
* index on user_id references users
* index on video_id references videos
* index on parent_comment_id references comments
* index on user_id
* index on video
* index on parent_comment_id

## `likes`
**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key
`user_id` | integer | not null, indexed, foreign key
`likable_id` | integer | not null, indexed, foreign key
`likable_type` | string | not null
`is_like` | boolean | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null
* index on user_id references users
* index on likable_id references videos or comments based on likable_type
* index on [:user_id, :likable_id, :likable_type], unique: true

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

## `subscribes`
**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key
`channel_id` | integer | not null, indexed, foreign key
`subscriber_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null
* index on channel_id references users
* index on subscriber_id references users