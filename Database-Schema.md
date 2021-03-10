# Postgres Database Schema

## users
|column_name|data_type|details|
1. |id|integer|not null, primary key|
1. |username|string|not null, indexed, unique|
1. |email|string|not null, indexed, unique|
1. |password_digest|string|not null|
1. |session_token|string|not null, indexed, unique|
1. |created_at|datetime|not null|
1. |updated_at|datetime|not null|

* index on username, unique: true 
* index on email, unique: true
* index on session_token, unique: true 

## friends
|column_name|data_type|details|
1. |id|integer|not null, primary key|
1. |user_id|integer|not null, indexed|
1. |friend_of_user_id|not null, indexed| 
1. |created_at|datetime|not null|
1. |updated_at|datetime|not null|

* index on user_id 
* user_id references users
* index on friend_of_user_id 
* friend_of_user_id references users

## posts 
|column_name|data_type|details|
1. |id|integer|not null, primary key|
1. |author_id|integer|not null, indexed, unique: true|
1. |body|string|not null|
1. |created_at|datetime|not null|
1. |updated_at|datetime|not null|

* index on author_id 
* author_id references users


## comments
|column_name|data_type|details|
1. |id|integer|not null, primary key|
1. |author_id|integer|not null, indexed|
1. |post_id|intger|not null,indexed|
1. |parent_comment_id|indexed| 
1. |created_at|datetime|not null|
1. |updated_at|datetime|not null|

* index on author_id 
* author_id references users
* index on post_id 
* post_id references posts
* index on parent_comment_id
* parent_comment_id references posts

## (Bonus) likes
|column_name|data_type|details|
1. |id|integer|not null, primary key|
1. |liker_id|not null,indexed|
1. |post_id|intger|not null, indexed|
1. |comment_id|integer|not null, indexed|
1. |created_at|datetime|not null|
1. |updated_at|datetime|not null|

* index on liker_id 
* liker_id references users
* index on post_id 
* post_id references posts
* index on comment_id 
* comment_id references comments