### Database Design


Database | PostgreSQL
-- | --

#### User Table
- `id`
- `username`
- `first_name`
- `last_name`
- `password`

#### Scan Table
- `id`
- `user_id` (Foreign Key)
- `name`
- `description`
- `target`
- `type`
- `status`
- `created_at`
- `updated_at`
- `result_file`
- `progress`
