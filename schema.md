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

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## **`accounts`**

|column name |data type | details |
|:---|:---:|:---|
|`id`| integer | not null, primary key|
|`user_id`| integer | not null, indexed|
| `created_at` | datetime | not null |
| `modified_at` | datetime |not null |

* index on `user_id`

## **`videos`**

|column name |data type | details |
|:---|:---:|:---|
|`id`| integer | not null, primary key|
|`video_url`| string | not null, unique |
|`maturity rating` |string|  |
|`trailer_id`| integer | not null, indexed, unique |
|`type`| string | not null |
|`description` | string | not null | 
|`director`| string |  |
|`year` | integer | |
| `created_at` | datetime | not null |
| `modified_at` | datetime |not null |

* `trailer_id` references `vidoes`
* index on `trailer_id, unique: true`
* `type` is either `show` or `movie`

## **`ratings`**

|column name |data type | details |
|:---|:---:|:---|
|`id`| integer | not null, primary key|
|`account_id`| integer | not null, indexed |
|`video_id` | integer | not null, indexed |
|`rating` | integer | not null |
| `created_at` | datetime | not null |
| `modified_at` | datetime |not null |

* index on `account_id`
* index on `video_id`
* index on `[:account_id, :video_id], unique: true`

## **`genre`**

|column name |data type | details |
|:---|:---:|:---|
|`id`| integer | not null, primary key|
|`name` | string | not null, unique |
| `created_at` | datetime | not null |
| `modified_at` | datetime |not null |

* `name` is `unique: true`

## **`recommened_genres`**

|column name |data type | details |
|:---|:---:|:---|
|`id`| integer | not null, primary key|
|`genre_id`| integer |not null, indexed |
|`account_id` | integer | not null, indexed |
| `num_views` | integer |not null|
| `created_at` | datetime | not null |
| `modified_at` | datetime |not null |

* index on `genre_id`
* index on `account_id`

## **`video_genres`**

|column name |data type | details |
|:---|:---:|:---|
|`id`| integer | not null, primary key|
|`genre_id` | integer |not null, indexed |
|`video_id` |integer |not null, indexed|
| `created_at` | datetime | not null |
| `modified_at` | datetime |not null |

* index on `genre_id`
* index on `video_id`