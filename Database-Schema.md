

## **`users`**

| column name  |  data type |  details |
|--:|---|---|
| `id  `| integer  | not null, primary key  |
| `username ` |  string | not null, indexed, unique  |
| `password_digest` |  string |  not null |
|  `session_token` |  string | not null, indexed, unique  |
| `created_at `| datetime  | not null |
| `updated_at `| datetime | not null |

* `has many` created_boards
* `has many` team_memberships
* `has many` boards (through team memberships)
* `has many` subteam_memberships
* `has many` lists (through subteams_memberships)

## **`board`**

| column name  |  data type |  details |
|--:|---|---|
| `id` |  integer | not null, primary key  |
|  `project_name` |   string | not null, indexed, unique  |
|  `owner_id` | integer | not null, indexed, foreign key  |
| `created_at `| datetime  | not null |
| `updated_at `| datetime | not null |

* `belongs to` user (the owner)
* `has many` lists
* `has many` team_memberships
* `has many` team_members (through team_memberships)

## **`team_memberships`**
| column name  |  data type |  details |
|--:|---|---|
|  `id` |   integer | not null, primary key |
|  `board_id` |   integer | not null, indexed, foreign key |
|  `member_id` | integer | not null, indexed, foreign key  |

* `belongs to` board
* `belongs to` member (user)

## `lists`

| column name  |  data type |  details |
|--:|---|---|
| `id ` |  integer | not null, primary key  |
|  `list_name` | string  | not null, indexed, unique  |
|  `board_id` |  integer |  not null, foreign key |
| `created_at `| datetime  | not null |
| `updated_at `| datetime | not null |


* `belongs to` board
* `has many` cards
* `has many` subteam_memberships
* `has many` subteam_members (though subteam_memberships)

## **`subteam_memberships`**

| column name  |  data type |  details |
|--:|---|---|
|  `id` |   integer | not null, primary key |
|  `list_id` |   integer | not null, indexed, foreign key |
|  `user_id` | integer | not null, indexed, foreign key  |

* `belongs to` list
* `belongs to` member (user)

## `cards`

| column name  |  data type |  details |
|--:|---|---|
| `id  `|  integer | not null, primary key  |
|  `card_name` | string  | not null, indexed, unique  |
|  `list_id` | integer | not null, indexed, foreign key |
|  `due_date` | date  | not null |
|  `description` | text  | not null |
|  `checklist` | text  | not null |
|  `comments` | text |  not null, default "" |
| `created_at `| datetime  | not null |
| `updated_at `| datetime | not null |

* `belongs to` list
* `has many` members (through list)

