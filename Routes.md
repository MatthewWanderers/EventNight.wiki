# Routes
## HTML
* GET / StaticPagesController#root
## API Endpoints
### users
* GET /api/user/:userId - current user info and info change form
* POST /api/users - sign up
### session
* POST /api/session - log in
* DELETE /api/session - log out
### location
* GET /api/location/:locationId - gets relevant info and assets for browse by location
### events
* GET /api/events - returns relevant events (filtered by data/params, typically location/category, but also date, time, available tickets)
* GET /api/events/:id - returns event
* POST /api/events - creates an event
* PATCH /api/events/:id - edit an event
* DELETE /api/events/:id - remove an event
### Tickets
* NOTE: if siwtching tickets to separate ticket info table, add get tickets.
* POST /api/events/:event_id/tickets - register for event in modal
* DELETE /api/events/:event_id/tickets - unregister for event in modal
### Articles
* GET /api/articles/:locationId


## Frontend Routes
* / - splash page
* /login
* /signup
* /location/:locationId - browse by location
* location/:locationId/category - browse by category
* /users/account - user account settings
* /events/create - create a event
* /events/:eventId - event show
* /events/:eventId/edit - update a event