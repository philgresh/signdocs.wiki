# PostgreSQL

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
  
## `contentfields` (polymorphic)
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `contentable_id`     | integer   | not null, indexed, foreign key |
| `contentable_type`   | integer   | not null, indexed, foreign key |
| `assignee_id`        | integer   | not null, indexed, foreign key |
| `bbox`               | json      | not null                       |            
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `contentfields` references an [ActiveStorage](https://guides.rubyonrails.org/active_storage_overview.html) document stored on AWS S3
+ `contentable_id` and `contentable_type` reference one of `comments`, `signatures`, or `textblocks`
+ `author_id` references `users` 
+ index on [`contentable_type`, `contentable_id`]
+ [Polymorphic associations](https://guides.rubyonrails.org/association_basics.html#polymorphic-associations) allow a model to belong to more than one other model, on a single association.
  
## `signatures`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `author_id`       | integer   | not null, indexed, foreign key |
| `body`            | string    | not null                       | 
| `pub_key`         | string    | not null                       |            
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `author_id` references `users`  
+ index on `[author_id], unique: true`

## `comments`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `author_id`       | integer   | not null, indexed, foreign key |
| `body`            | string    | not null                       | 
| `bbox`            | json      | not null                       |            
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `author_id` references `users`  
+ index on `[author_id]`

## `textblock`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `author_id`       | integer   | not null, indexed, foreign key |
| `type`            | string    | not null                       | 
| `body`            | text      | not null                       | 
| `styling`         | json      | not null                       | 
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `author_id` references `users`  
+ index on `[author_id]`

## `sentinelblocks` (placeholder)
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `author_id`       | integer   | not null, indexed, foreign key |
| `type`            | string    | not null                       | 
| `placeholder`     | text      | not null                       | 
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `author_id` references `users`  
+ index on `[author_id]`