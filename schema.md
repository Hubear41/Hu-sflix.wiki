# Database Schema 

## **`users`**

| column name  | data type   | details   |
|:---|:---:|:---|
| `id` | integer  | not null, primary key   | 
|  `username` | string   | not null, indexed, unique   |
| `email`  | string   | not null, indexed, unique  |
|`password_digest`| string | not null |
|` session_token` | string | not null|
|`created_at` | datetime | not null |
|`modified_at` | datetime | not null|

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## **`videos`**

|column name |data type | details |
|:---|:---:|:---|
|`id`| integer | not null, primary key|
|`video_url`| string | not null, unique |
|`maturity rating` |string|  |
|`trailer_id`| integer | not null, indexed, unique |
|`type`| string | not null, either "show" or "movie" |
|`description` | string | not null | 
|`director`| string |  |
|`year` | integer | |
| `created_at` | datetime | not null |
| `modified_at` | datetime |not null |

## **`ratings`**

|column name |data type | details |
|:---|:---:|:---|
|`id`| integer | not null, primary key|
|`user_id`| integer | not null, indexed |
|'video_id` | integer | not null, indexed |
|`rating` | integer | not null |
| `created_at` | datetime | not null |
| `modified_at` | datetime |not null |

