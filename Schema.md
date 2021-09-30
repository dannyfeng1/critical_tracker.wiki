# Schema

## `users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `first_name`      | string        | not null                  |
| `last_name`       | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

**Associations**
* has_many :projects
* has_many :stories_created
* has_many :stories_assigned

## `projects`
| **column name**     | **data type** | **details**           |
|---------------------|---------------|-----------------------|
| `id`                | integer       | not null, primary key |
| `title`             | string        | not null              |
| `description`       | string        |                       |
| `project_owner_id`  | integer       | not null              |
| `created_at`        | datetime      | not null              |
| `update_at`         | datetime      | not null              |

**Associations**
* belongs_to :project_owner
* has_many :stories

## `stories`
| **column name**  | **data type** | **details**           |
|------------------|---------------|-----------------------|
| `id`             | integer       | not null, primary key |
| `title`          | string        | not null              |
| `description`    | string        |                       |
| `points`         | integer       |                       |
| `story_state`    | string        | not null              |
| `priority`       | boolean       | not null              |
| `story_type`     | string        | not null              |
| `story_owner_id` | integer       | not null              |
| `project_id`     | integer       | not null              |
| `assignee_id`    | integer       |                       |
| `created_at`     | datetime      | not null              |
| `updated_at`     | datetime      | not null              |

**Associations**
* belongs_to :project 
* belongs_to :story_owner
* belongs_to :assigned_user

## `project_teams` 
| **column name**  | **data type** | **details**           |
|------------------|---------------|-----------------------|
| `id`             | integer       | not null, primary key |
| `user_id`        | integer       | not null, indexed     |
| `project_id`     | integer       | not null, indexed     |

## `stories_users_following_joins`
| **column name**  | **data type** | **details**           |
|------------------|---------------|-----------------------|
| `id`             | integer       | not null, primary key |
| `user_id`        | integer       | not null, indexed     |
| `story_id`       | integer       | not null, indexed     |