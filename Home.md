# Database Schema

# **Users**

| Column Name  |  Data Type |  Details |
|--:|---|---|
| `id  `| integer  | not null, primary key  |
| `username ` |  string | not null, indexed, unique  |
| `password_digest` |  string |  not null |
|  `session_token` |  string | not null, indexed, unique  |

* `has many` boards
* `has many` comments
* `has many` lists
* `has many` cards
* `belongs to` board

# **Board**

| Column Name  |  Data Type |  Details |
|--:|---|---|
| `id  `|  integer | not null, primary key  |
|  `project_name `|  string | not null, indexed  |
|   |   |   |
|   |   |   |
|   |   |   |
