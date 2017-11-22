# Database Schema

## `photos`
| Column Name | Data Type | Details | 
 | :-----:| :-----:| :----:|
|`id`| integer | not null, primary key|
|`author_id`| integer | not null|
|`description`| text | |
|`image_url`| string| not null|

## `Users`
| Column Name | Data Type | Details | 
 | :-----:| :-----:| :----:|
|`id`| integer | not null, primary key|
|`username`| string | not null, indexed, unique |
|`description` | text | | 
|`profile_img_url` | string | |
|`password_digest`| string | not null |
| `session_token` | string | not null, indexed, unique|
| `created_at` | datetime | not null| 
| `updated_at` | datetime | not null| 

## `Followers`
| Column Name | Data Type | Details | 
 | :-----:| :-----:| :----:|
|follower_id | integer | not null |
|user_id | integer | not null |