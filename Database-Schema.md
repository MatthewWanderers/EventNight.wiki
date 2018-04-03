# Database Schema

## `users`

| column name   |data type      | details |
| ------------- |:-------------:| -----:  |
| `id`            |  integer      | not null, primary key |
| `username`     | string     |   not null, indexed, unique |
| `email` | string   |  indexed, unique |
| `img_url` |	string |	not null
| `password_digest`	| string	| not null
| `session_token` |	string	| not null, indexed, unique
| `location_id` | integer | |
| `organizer_desc` | string | |
| `created_at` |	datetime |	not null
| `updated_at` |	datetime |	not null |

* index on username, unique: true
* index on session_token, unique: true
* if I make it to last bonus, add `organizer_name` and `organizer_img_url`

## `events`

| column name |	data type |	details |
| ------------- |:-------------:| -----:  |
| `id`	| integer	| not null, primary key
| `description` | string	| not null
| `organizer_id` | integer |	not null, indexed, foreign key
| `img_url` |	string |	not null
| `category_id` | integer | not null
| `public` | boolean | not null
| `location_id` | integer | not null |
| `address` | string | |
| `start` | datetime | not null
| `end` | datetime | |
| `total_num_tickets` | integer | |
| `total_tickets_sold` | integer | |
| `created_at` |	datetime |	not null
| `updated_at`	 | datetime	 | not null |

* organizer_id references users
* index on organizer_id
* will add coordinates if I get to Map bonus feature
* not including price or ticket types, except as super-bonus features

## `tickets` (Event Memberships)

| column name |	data type |	details |
| ------------- |:-------------:| -----:  |
| `id`	| integer	| not null, primary key
| `user_id` |	integer	 | not null, indexed, foreign key
| `event_id` |	integer | not null, indexed, foreign key
| `start_sales` | datetime | not null 
| `end_sales` | datetime | not null
| `created_at` |	datetime |	not null
| `updated_at` |	datetime |	not null |

* user_id references users
* event_id references events
* index on [:events_id, :user_id], unique: true
* index on :user_id, unique: true
* `start_sales` and `end_sales` refer to ticket availability window

## `location`

| column name |	data type |	details |
| ------------- |:-------------:| -----:  |
| `id`	| integer	| not null, primary key
| `City_name` | string | not null |
| `description` | string	| not null
| `img_url` |	string |	not null
| `coordinates` | not sure yet| only needed when I get to map bonus feature |
| `header_img_url` |	string |
| `body_img_url` |	string |
| `footer_img_url` |	string |
| `created_at` |	datetime |	not null
| `updated_at`	 | datetime	 | not null |

* users and events have locations
* index on [:events_id, :user_id], unique: true
* index on :user_id, unique: true

## `articles`

| column name |	data type |	details |
| ------------- |:-------------:| -----:  |
| `id`	| integer	| not null, primary key
| author_id | integer | not null |
| `location_id` | integer | not null |
| `created_at`|	datetime |	not null
| `updated_at`	 | datetime	 | not null |

## `categories`
| column name |	data type |	details |
| ------------- |:-------------:| -----:  |
| `id`	| integer	| not null, primary key
| `category_type` | string | not null |


