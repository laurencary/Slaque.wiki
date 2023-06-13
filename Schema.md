# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many owned_workspaces`
+ `has_many workspace_subscriptions`
+ `has_many workspaces, through: workspace_subscriptions`


## `workspaces`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `owner_id`        | bigint    | not null, indexed, foreign_key |
| `name`            | string    | not null, unique, indexed      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `owner_id`
+ index on `name, unique: true`
+ `owner_id` references `users`
+ `belongs_to owner`
+ `has_many workspace_users, through: workspace_subscriptions`
+ `has_many channels`
+ `has_many direct_messages`


## `channels`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `owner_id`        | bigint    | not null, indexed, foreign_key |
| `workspace_id`    | bigint    | not null, indexed, foreign_key |
| `name`            | string    | not null, unique, indexed      |
| `description`     | string    |                                |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `owner_id`
+ index on `workspace_id`
+ index on `name, unique: true`
+ `owner_id` references `workspace_users_subscriptions`
+ `workspace_id` references `workspaces`
+ `belongs_to owner`
+ `belongs_to workspace`
+ `has_many workspace_users, through: channel_subscriptions`
+ `has_many messages`


## `direct_messages`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `workspace_id`    | bigint    | not null, indexed, foreign_key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `workspace_id`
+ `workspace_id` references `workspaces`
+ `belongs_to workspace`
+ `has_many direct_message_subscribers`
+ `has_many users, through: direct_message_subscriptions`
+ `has_many messages, as messageable`


## `messages`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `author_id`       | bigint    | not null, indexed, foreign_key |
| `content`         | text      | not null                       |
| `messageable_id`  | bigint    | indexed                        |
| `messageable_type`| string    | indexed                        |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `author_id`
+ index on `messageable_id`
+ index on `messageable_type`
+ `author_id` references `workspace_users_subscriptions`
+ `belongs_to author`
+ `belongs_to messageable, polymorphic: true`


## `workspace_users_subscriptions`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `user_id`         | bigint    | not null, indexed, foreign_key |
| `workspace_id`    | bigint    | not null, indexed, foreign_key |
| `full_name`       | string    | not null                       |
| `display_name`    | string    |                                |
| `title`           | string    |                                |
| `pronunciation`   | string    |                                |
| `time_zone`       | string    |                                |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `user_id`
+ index on `workspace_id`
+ `user_id` references `users`
+ `workspace_id` references `workspaces`
+ `belongs_to user`
+ `belongs_to workspace`
+ `has_many messages`
+ `has_many owned_channels`
+ `has_many channel_subscriptions`
+ `has_many channels, through: channel_subscriptions`
+ `has_many direct_message_subscriptions`
+ `has_many conversations, through: direct_message_subscriptions`


## `channel_subscriptions`
| column name        | data type | details                        |
|:-------------------|:---------:|:-------------------------------|
| `id`               | bigint    | not null, primary key          |
| `workspace_user_id`| bigint    | not null, indexed, foreign_key |
| `channel_id`       | bigint    | not null, indexed, foreign_key |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |

+ index on `workspace_user_id`
+ index on `channel_id`
+ `workspace_user_id` references `workspace_users`
+ `channel_id` references `channels`
+ `belongs_to workspace_user`
+ `belongs_to channel`


## `direct_message_subscriptions`
| column name        | data type | details                        |
|:-------------------|:---------:|:-------------------------------|
| `id`               | bigint    | not null, primary key          |
| `workspace_user_id`| bigint    | not null, indexed, foreign_key |
| `direct_message_id`| bigint    | not null, indexed, foreign_key |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |

+ index on `workspace_user_id`
+ index on `direct_message_id`
+ `workspace_user_id` references `workspace_users`
+ `direct_message_id` references `direct_messages`
+ `belongs_to workspace_user`
+ `belongs_to direct_message`