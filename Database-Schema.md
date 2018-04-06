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

* index on `username`, unique: true
* index on `session_token`, unique: true
* if I make it to last bonus, add `organizer_name` and `organizer_img_url`

## `events`

| column name |	data type |	details |
| ------------- |:-------------:| -----:  |
| `id`	| integer	| not null, primary key
| `description` | string	| not null
| `organizer_id` | integer |	not null, indexed, foreign key
| `img_url` |	string |	not null
| `category_id` | integer | not null
| `location_id` | integer | not null |
| `address` | string | |
| `start` | datetime | not null
| `end` | datetime | |
| `created_at` |	datetime |	not null
| `updated_at`	 | datetime	 | not null |

* `organizer_id` references `users`
* index on `organizer_id`
* will add `coordinates` if I get to Map bonus feature
* `category_id` refers to enum in model.

## `tickets`

| column name |	data type |	details |
| ------------- |:-------------:| -----:  |
| `id`	| integer	| not null, primary key
| `ticket_type` | string | not null
| `description` | string	| |
| `event_id` | integer | not null, foreign key
| `total_available_tickets` | integer | |
| `start_sales` | datetime | not null 
| `end_sales` | datetime | not null
| `ticket_desc` | string | |

* `event_id` re

## `ticket_orders` (Event Memberships)

| column name |	data type |	details |
| ------------- |:-------------:| -----:  |
| `id`	| integer	| not null, primary key
| `user_id` |	integer	 | not null, indexed, foreign key
| `ticket_id` |	integer | not null, indexed, foreign key
| `quantity` | integer | not null
| `created_at` |	datetime |	not null
| `updated_at` |	datetime |	not null |

* `user_id` references `users`
* `ticket_id` references `tickets` table
* index on [:`events_id`, :`user_id`], unique: true
* index on :`user_id`, unique: true

## `location`

| column name |	data type |	details |
| ------------- |:-------------:| -----:  |
| `id`	| integer	| not null, primary key
| `city_name` | string | not null |
| `description` | string	| not null
| `coordinates` | not sure yet| only needed when I get to map bonus feature |
| `header_img_url` |	string |
| `created_at` |	datetime |	not null
| `updated_at`	 | datetime	 | not null |

* `users` and `events` have locations
* index on [:`events_id`, :`user_id`], unique: true
* index on :`user_id`, unique: true




