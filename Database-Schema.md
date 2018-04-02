# Database Schema

## `users`

| column name   |data type      | details |
| ------------- |:-------------:| -----:  |
| id            |  integer      | not null, primary key |
| username     | string     |   not null, indexed, unique |
| email | string   |  indexed, unique |
| img_url |	string |	not null
| password_digest	| string	| not null
| session_token |	string	| not null, indexed, unique
| location_id | integer | |
| organizer_desc | string | |
| created_at |	datetime |	not null
| updated_at |	datetime |	not null |

* index on username, unique: true
* index on session_token, unique: true

## Events

| column name |	data type |	details |
| ------------- |:-------------:| -----:  |
| id	| integer	| not null, primary key
| description | string	| not null
| organizer_id | integer |	not null, indexed, foreign key
| img_url |	string |	not null
| category_id | integer | not null
| public | boolean | not null
| location_id | integer | not null |
| address | string | |
| start | datetime | not null
| end | datetime | |
| total_num_tickets | integer | |
| total_tickets_sold | integer | |
| created_at|	datetime |	not null
| updated_at	 | datetime	 | not null |

* organizer_id_id references users
* index on author_id
* not including price or ticket types, except as bonus features

##
