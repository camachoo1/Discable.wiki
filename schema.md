# Postgres Database Schema

## `users`
| Column Name      | Data Type | Details                 |
|------------------|-----------|-------------------------|
| `id`             | integer   | primary key, not null   |
| `username`       | string    | index, not null         |
| `email`          | string    | index, unique, not null |
| `status`         | string    | not null                |
| `session_token`  | string    | index, unique, not null |
| `password_digest`| string    | not null                |
| `created_at`     | datetime  | not null                |
| `updated_at`     | datetime  | not null                |

## `servers`
| Column Name   | Data Type | Details                      |
|---------------|-----------|------------------------------|
| `id`          | integer   | primary key, not null        |
| `server_name` | string    | index, unique, not null      |
| `owner_id`    | integer   | index, foreign key, not null |
| `created_at`  | datetime  | not null                     |
| `updated_at`  | datetime  | not null                     |

## `channels`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| `id`           | integer   | primary key, not null |
| `channel_name` | string    | not null              |
| `server_id`    | integer   | foreign key, index    |
| `channel_type` | string    | not null              |
| `created_at`   | datetime  | not null              |
| `updated_at`   | datetime  | not null              |

## `messages`
| Column Name   | Data Type | Details                      |
|---------------|-----------|------------------------------|
| `id`          | integer   | primary key, not null        |
| `author_id`   | integer   | foreign key, index, not null |
| `channel_id`  | integer   | foreign key, index, not null |
| `body`        | string    | not null                     |
| `parent_id`   | integer   | foreign key, index           |
| `created_at`  | datetime  | not null                     |
| `updated_at`  | datetime  | not null                     |

## `server_subscription`
| Column Name   | Data Type | Details                      |
|---------------|-----------|------------------------------|
| `id`          | integer   | primary key, not null        |
| `user_id`     | integer   | foreign key, index, not null |
| `server_id`   | integer   | foreign key, index, not null |
| `created_at`  | datetime  | not null                     |
| `updated_at`  | datetime  | not null                     |

## `channel_subscriptions`
| Column Name   | Data Type | Details                      |
|---------------|-----------|------------------------------|
| `id`          | integer   | primary key, not null        |
| `user_id`     | integer   | foreign key, index, not null |
| `channel_id`  | integer   | foreign key, index, not null |
| `created_at`  | datetime  | not null                     |
| `updated_at`  | datetime  | not null                     |

## `Friends`
| Column Name   | Data Type | Details                      |
|---------------|-----------|------------------------------|
| `id`          | integer   | primary key, not null        |
| `user1_id`    | integer   | foreign key, index, not null |
| `user2_id`    | integer   | foreign key, index, not null |
| `status`      | string    | not null                     |
| `created_at`  | datetime  | not null                     |
| `updated_at`  | datetime  | not null                     |