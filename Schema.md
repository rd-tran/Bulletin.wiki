# Postgres Database Schema

## `users`
| column name     | data type | details                       |
|:----------------|:---------:|:------------------------------|
| id              | integer   | not null, primary key         |
| fname           | string    | not null                      |
| lname           | string    | not null                      |
| username        | string    | unique (model constraint only)|
| email           | string    | not null, indexed, unique     |
| birthday        | date      | not null                      |
| gender          | string    | not nul                       |
| password_digest | string    | not null                      |
| session_token   | string    | not null, indexed, unique     |
| bio             | string    |                               |
| bio             | string    |                               |
| bio             | string    |                               |
| created_at      | datetime  | not null                      |
| updated_at      | datetime  | not null                      |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
  
## `posts`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `author_id`          | integer   | not null, indexed, foreign key |
| `user_id`            | integer   | not null, indexed, foreign key |
| `body`               | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `author_id` and `user_id` reference `users`
+ index on `author_id`
+ index on `user_id`

## `comments`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `user_id`            | integer   | not null, indexed, foreign key |
| `post_id`            | integer   | not null, indexed, foreign key |
| `body`               | string    | not null                       |
| `parent_id`          | integer   | optional                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`
+ `post_id` references `posts`
+ index on `user_id`
+ index on `post_id`

## `friend_requests`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `requester_id`       | integer   | not null, indexed, foreign key |
| `requestee_id`       | integer   | not null, indexed, foreign key |
| `status`             | boolean   | not null, default: false       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `requester_id` and `requestee_id` reference `users`
+ index on `[:requester_id, :requestee_id], unique: true`

## `likes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `likeable_id`     | integer   | not null, indexed, foreign key |
| `likeable_type`   | string    | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`
+ `likeable_id` references `posts` or `comments`
+ index on `[:likeable_id, :user_id], unique: true`

## `intros`
| column name            | data type | details                   |
|:-----------------------|:---------:|:--------------------------|
| id                     | integer   | not null, primary key     |
| user_id                | integer   | not null, indexed, unique |
| bio                    | string    | optional                  |
| work_id                | integer   | optional                  |
| education_id           | integer   | optional                  |
| places_id              | string    | optional                  |
| relationship_status_id | integer   | optional                  |
| name_pronunciation     | string    | optional                  |
| website_id             | integer   | optional                  |
| social_website_id      | integer   | optional                  |
| created_at             | datetime  | not null                  |
| updated_at             | datetime  | not null                  |

+ `user_id` references `users`
+ `work_id` references `works`
+ `education_id` references `educations`
+ `places_id` references `places`
+ `relationship_status_id` references `relationship_statuses`
+ `website_id` references `websites`
+ `social_website_id` references `social_websites`
+ index on `user_id`