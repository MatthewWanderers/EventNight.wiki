# Routes
## HTML
* GET / StaticPagesController#root
## API Endpoints
### users
* GET /api/account - displays current user info and info change form
* POST /api/users - sign up
### session
* POST /api/session - log in
* DELETE /api/session - log out
### location
* GET /api/location/:locationId - gets relevant info and assets for browse by location
* 
### events
* GET /api/events - returns relevant events (filtered by data/params, typically location/category, but also date, time, available tickets)
* GET /api/events/:id - returns event
* POST /api/create - creates an event
* PATCH /api/events/:id - edit an event
* DELETE /api/events/:id - remove an event
### tickets
* POST /api/events/:event_id/tickets - register for event in modal
* DELETE /api/events/:event_id/tickets - unregister for event in modal


## Frontend Routes
* / - splash page
* /login
* /signup
* /feed - event feed, homepage
* /users/:userId - user profile
* /events/new - create a event
* /events/:eventId - event show
* /events/:eventId/edit - update a event