# Postgres Database Schema

## users
|column_name|data_type|details|
|--|--|--|
|id|integer|not null, primary key|
|username|string|not null, indexed, unique|
|email|string|not null, indexed, unique|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* index on username, unique: true 
* index on email, unique: true
* index on session_token, unique: true 

## friends
|column_name|data_type|details|
|--|--|--|
|id|integer|not null, primary key|
|user_id|integer|not null|
|friend_of_user_id|integer|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* index on user_id
* user_id references users
* index on friend_of_user_id 
* friend_of_user_id references users

## posts 
|column_name|data_type|details|
|--|--|--|
|id|integer|not null, primary key|
|wall_id|integer|not null, indexed, unique: true|
|author_id|integer|not null, indexed, unique: true|
|body|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* index on author_id 
* author_id references users
* index on wall_id
* wall_id references users


## comments
|column_name|data_type|details|
|--|--|--|
|id|integer|not null, primary key|
|author_id|integer|not null, indexed|
|post_id|intger|not null,indexed|
|body|string|not null|
|(Bonus)parent_comment_id|indexed| 
|created_at|datetime|not null|
|updated_at|datetime|not null|

* index on author_id 
* author_id references users
* index on post_id 
* post_id references posts
(Bonus)
* index on parent_comment_id
* parent_comment_id references posts

## (Bonus) likes
|column_name|data_type|details|
|--|--|--|
|id|integer|not null, primary key|
|liker_id|not null,indexed|
|post_id|intger|not null, indexed|
|comment_id|integer|not null, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* index on liker_id 
* liker_id references users
* index on post_id 
* post_id references posts
* index on comment_id 
* comment_id references comments