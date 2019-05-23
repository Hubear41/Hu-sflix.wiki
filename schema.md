# Database Schema 

[Schema Diagram](https://dbdiagram.io/d/5ce6cfbe1f6a891a6a656daa)

## **`users`**

| column name  | data type   | details   |
|:---|:---:|:---|
| `id` | integer  | not null, primary key   | 
| `email`  | string   | not null, indexed, unique  |
|`password_digest`| string | not null |
|`session_token` | string | not null|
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
|`name`| string | not null |
|`image_url`| string| not null|
| `created_at` | datetime | not null |
| `modified_at` | datetime |not null |

* index on `user_id`
* index on `[:user_id, name], unique: true`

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

## **`watched_videos`**

|column name| data type | details |
|:---|:---:|:---|
|`profile_id`| integer| not null, indexed|
|`video_id`|integer|not null, indexed|
|`created_at`|datatime| not null| 
| `modified_at` | datetime |not null | 

* index on `profile_id`
* index on `video_id`

## **`videos`**

|column name |data type | details |
|:---|:---:|:---|
|`id`| integer | not null, primary key|
|`video_url`| string | not null, unique |
|`series_id`| integer | |
|`movies_id`| integer | |
|`runtime`| datetime | not null|
| `created_at` | datetime | not null |
| `modified_at` | datetime |not null |

* index on `series_id`
* index on `movies_id`

## **`movies`** 
|column name| data type | details |
|:---| :---: | :--- |
|`id`| integer | not null, primary key|
|`trailer_id`| integer |indexed, unique |
|`poster_url`|string| not null |
|`maturity rating` |string|  |
|`last_timestamp`|string| not null|
|`title`|string|not null|
|`description` | string | | 
|`director`| string |  |
|`year` | integer | |
| `created_at` | datetime | not null |
| `modified_at` | datetime |not null |

*  index on `trailer_id`

## **`series`** 
|column name| data type | details |
|:---| :---: | :--- |
|`id`| integer | not null, primary key|
|`trailer_id`| integer |indexed, unique|
|`poster_url`|string| not null |
|`maturity rating` |string|  |
|`last_timestamp`|string| not null|
|`title`|string|not null|
|`description` | string | | 
|`director`| string |  |
|`year` | integer | |
|`episode_titles`| array | |
| `created_at` | datetime | not null |
| `modified_at` | datetime |not null |

*  index on `trailer_id`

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

## **`movie_genres`**

|column name |data type | details |
|:---|:---:|:---|
|`id`| integer | not null, primary key|
|`movie_id`| integer | not null, indexed |
|`genre_id`| integer | not null, indexed |
| `created_at` | datetime | not null |
| `modified_at` | datetime |not null |

* index on `movie_id`
* index on `genre_id`

## **`series_genres`**

|column name |data type | details |
|:---|:---:|:---|
|`id`| integer | not null, primary key|
|`series_id`| integer | not null, indexed |
|`genre_id`| integer | not null, indexed |
| `created_at` | datetime | not null |
| `modified_at` | datetime |not null |

* index on `series_id`
* index on `genre_id`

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

## **`movie_genres`**

|column name |data type | details |
|:---|:---:|:---|
|`id`| integer | not null, primary key|
|`genre_id` | integer |not null, indexed |
|`movie_id` |integer |not null, indexed|
| `created_at` | datetime | not null |
| `modified_at` | datetime |not null |

* index on `genre_id`
* index on `movie_id`

## **`series_genres`**

|column name |data type | details |
|:---|:---:|:---|
|`id`| integer | not null, primary key|
|`genre_id` | integer |not null, indexed |
|`series_id` |integer |not null, indexed|
| `created_at` | datetime | not null |
| `modified_at` | datetime |not null |

* index on `genre_id`
* index on `series_id`