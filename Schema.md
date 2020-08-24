## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | uuid      | not null, primary key     |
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
| `id`              | uuid      | not null, primary key          |
| `owner_id`        | uuid      | not null, indexed, foreign key |  
| `title`           | string    | not null                       |
| `description`     | text      |                                |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ has one reference to an [ActiveStorage](https://guides.rubyonrails.org/active_storage_overview.html) file stored on AWS S3
+ `owner_id` reference `users`
+ index on `owner_id`

## `document_editors` (join table)
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | uuid      | not null, indexed, foreign key |  
| `document_id`     | uuid      | not null, indexed, foreign key |

+ `user_id` references `users`
+ `document_id` references `documents`
+ index on `user_id` and `document_id`

## `content_fields` (polymorphic)
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `document_id`        | uuid      | not null, indexed, foreign key |
| `contentable_id`     | integer   | not null, indexed, foreign key |
| `contentable_type`   | integer   | not null, indexed, foreign key |
| `assignee_id`        | integer   | not null, indexed, foreign key |
| `bbox`               | json      | not null                       |            
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `document_id` references `documents`
+ `contentable_id` and `contentable_type` reference one of `sentinel_blocks`, `signature_blocks`, or `text_blocks`
+ `assignee_id` reference `users` 
+ index on `assignee_id`
+ index on [`contentable_type`, `contentable_id`]
+ [Polymorphic associations](https://guides.rubyonrails.org/association_basics.html#polymorphic-associations) allow a model to belong to more than one other model, on a single association.
  
## `sentinel_blocks`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | uuid      | not null, indexed, foreign key |
| `block_type`      | string    | not null                       | 
| `placeholder`     | text      | not null                       | 
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ index on `user_id`

## `signature_blocks`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | uuid      | not null, primary key          |
| `user_id`            | uuid      | not null, indexed, foreign key |
| `pub_key`            | string    |                                | 
| `pub_key_fingerprint`| string    |                                |
| `styling`            | json      |                                |           
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`  
+ index on `user_id, unique: true`

## `text_blocks`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | uuid      | not null, indexed, foreign key |
| `type`            | string    | not null                       | 
| `body`            | text      | not null                       | 
| `styling`         | json      |                                | 
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ index on `user_id`
