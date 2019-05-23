# Database Schema 

## **`users`**

| column name  | data type   | details   |
|:---|:---:|:---|
| `id` | integer  | not null, primary key   | 
| `email`  | string   | not null, indexed, unique  |
|`password_digest`| string | not null |
|` session_token` | string | not null|
|`created_at` | datetime | not null |
|`modified_at` | datetime | not null|

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## **`profiles`**

|column name |data type | details |
|:---|:---:|:---|
|`id`| integer | not null, primary key|
|`user_id`| integer | not null, indexed|
|`image_url`| string| not null|
| `created_at` | datetime | not null |
| `modified_at` | datetime |not null |

* index on `user_id`

## **`mylist_videos`**

|column name| data type| details|
|:---|:---:|:---|
|`id`|integer|not null, primary key|
|`profile_id`| integer| not null, indexed|
|`video_id`|integer|not null, indexed|
| `created_at` | datetime | not null |
| `modified_at` | datetime |not null |

* index on `profile_id`
* index on `video_id`

## **`videos`**

|column name |data type | details |
|:---|:---:|:---|
|`id`| integer | not null, primary key|
|`video_url`| string | not null, unique |
|`poster_url`|string| |
|`maturity rating` |string|  |
|`trailer_id`| integer |indexed, unique |
|`type`| string | not null |
|`last_timestamp`|string| not null|
|`title`|string|not null|
|`description` | string | | 
|`director`| string |  |
|`year` | integer | |
| `created_at` | datetime | not null |
| `modified_at` | datetime |not null |

* `trailer_id` references `vidoes`
* index on `trailer_id, unique: true`
* `type` is either `"show"`, `"trailer"`, or `"movie"`

## **`ratings`**

|column name |data type | details |
|:---|:---:|:---|
|`id`| integer | not null, primary key|
|`profile_id`| integer | not null, indexed |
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