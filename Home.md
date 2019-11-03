# Database Schema

# **Users**

| Column Name  |  Data Type |  Details |
|--:|---|---|
| `id  `| integer  | not null, primary key  |
| `username ` |  string | not null, indexed, unique  |
| `password_digest` |  string |  not null |
|  `session_token` |  string | not null, indexed, unique  |

* `has many` boards
* `belongs to` board

# **Board**

| Column Name  |  Data Type |  Details |
|--:|---|---|
| `id` |  integer | not null, primary key  |
|  `project_name` |   string | not null, indexed, unique  |
|  `owner_id` | integer | not null, indexed, foreign key  |
|  `team_member_id` |  integer | not null, foreign key  |   

* `belongs to` user
* `has many` lists
* `has many` team_members (team_member_id references users)

# Lists

| Column Name  |  Data Type |  Details |
|--:|---|---|
| `id ` |  integer | not null, primary key  |
|  `list_name` | string  | not null, indexed, unique  |
|  `board_id` |  integer |  not null, foreign key |

* `belongs to` board
* `has many` cards

# Cards

| Column Name  |  Data Type |  Details |
|--:|---|---|
| `id  `|  integer | not null, primary key  |
|  `card_name` | string  | not null, indexed, unique  |
|  `list_id` | integer | not null, indexed |
|  `due_date` | date  | not null |
|  `description` | text  | not null |
|  `checklist` | text  | not null |
|  `comments` | text |  not null, default "" |

* `belongs to` list
* `has many` team members (through lists)

