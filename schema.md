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

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`


## `servers`
| Column Name   | Data Type | Details                      |
|---------------|-----------|------------------------------|
| `id`          | integer   | primary key, not null        |
| `server_name` | string    | index, unique, not null      |
| `owner_id`    | integer   | index, foreign key, not null |
| `created_at`  | datetime  | not null                     |
| `updated_at`  | datetime  | not null                     |

+ index on `server_name, unique: true`
+ The `owner_id` references the `users` table

## `channels`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| `id`           | integer   | primary key, not null |
| `channel_name` | string    | not null              |
| `server_id`    | integer   | foreign key, index    |
| `channel_type` | string    | not null              |
| `created_at`   | datetime  | not null              |
| `updated_at`   | datetime  | not null              |

+ The `server_id` references the `servers` table
+ The `type` of a server can be either private or public but defaults to a public server unless specified.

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

+ The `author_id` references the `users` table
+ The `channel_id` references the `channels` table where the messages live
+ The `parent_id` references itself (`messages` table) in case of nested messages

## `server_subscription`
| Column Name   | Data Type | Details                      |
|---------------|-----------|------------------------------|
| `id`          | integer   | primary key, not null        |
| `user_id`     | integer   | foreign key, index, not null |
| `server_id`   | integer   | foreign key, index, not null |
| `created_at`  | datetime  | not null                     |
| `updated_at`  | datetime  | not null                     |

+ Joins table between `users` and `servers` tables

## `channel_subscriptions`
| Column Name   | Data Type | Details                      |
|---------------|-----------|------------------------------|
| `id`          | integer   | primary key, not null        |
| `user_id`     | integer   | foreign key, index, not null |
| `channel_id`  | integer   | foreign key, index, not null |
| `created_at`  | datetime  | not null                     |
| `updated_at`  | datetime  | not null                     |

+ Joins table between `users` and `channels` tables

## `Friends`
| Column Name   | Data Type | Details                      |
|---------------|-----------|------------------------------|
| `id`          | integer   | primary key, not null        |
| `user1_id`    | integer   | foreign key, index, not null |
| `user2_id`    | integer   | foreign key, index, not null |
| `status`      | string    | not null                     |
| `created_at`  | datetime  | not null                     |
| `updated_at`  | datetime  | not null                     |

+ Both of the users (`user1_id` and `user2_id`) reference the `users` table
+ When adding a new friend the `status` of the request can be either listed as `pending` or `added`