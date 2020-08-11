## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `documents`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `file_id`         | integer   | not null, indexed, foreign key |
| `owner_id`        | integer   | not null, indexed, foreign key |  
| `editor_ids`      | array     | indexed, foreign key           |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `file_id` references an [ActiveStorage](https://guides.rubyonrails.org/active_storage_overview.html) document stored on AWS S3
+ `owner_id` and `editor_ids` reference `users`
+ index on `owner_id`
+ index on `file_id, unique: true`
+ index on `editor_ids using 'gin'`
  
## `contentfields` (polymorphic)
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `document_id`        | integer   | not null, indexed, foreign key |
| `contentable_id`     | integer   | not null, indexed, foreign key |
| `contentable_type`   | integer   | not null, indexed, foreign key |
| `assignee_id`        | integer   | not null, indexed, foreign key |
| `bbox`               | json      | not null                       |            
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `document_id` references `documents`
+ `contentable_id` and `contentable_type` reference one of `sentinelblocks`, `signatures`, or `textblocks`
+ `assignee_id` reference `users` 
+ index on `assignee_id`
+ index on [`contentable_type`, `contentable_id`]
+ [Polymorphic associations](https://guides.rubyonrails.org/association_basics.html#polymorphic-associations) allow a model to belong to more than one other model, on a single association.
  
## `sentinelblocks`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `type`            | string    | not null                       | 
| `placeholder`     | text      | not null                       | 
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ index on `user_id`

## `signatures`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `body`            | string    | not null                       | 
| `pub_key`         | string    |                                |            
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ index on `user_id, unique: true`

## `textblocks`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `type`            | string    | not null                       | 
| `body`            | text      | not null                       | 
| `styling`         | json      |                                | 
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ index on `user_id`
