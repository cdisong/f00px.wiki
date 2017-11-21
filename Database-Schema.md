# Database Schema

## `photos`
| Column Name | Data Type | Details | 
 | :-----:| :-----:| :----:|
|`id`| integer | not null, primary key|
|`author_id`| integer | not null|
|`description`| text | |

## `Users`
| Column Name | Data Type | Details | 
 | :-----:| :-----:| :----:|
|`id`| integer | not null, primary key|
|`username`| string | not null, indexed, unique |
|`follower_id` | integer | | 
|`following_id` | integer | |
|`password_digest`| string | not null |
| `session_token` | string | not null, indexed, unique|
| `created_at` | datetime | not null| 
| `updated_at` | datetime | not null| 

## `Followers`
| Column Name | Data Type | Details | 
 | :-----:| :-----:| :----:|
|