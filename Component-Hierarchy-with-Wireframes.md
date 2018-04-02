# React Component Hierarchy with Wireframes

## Functional Component Hierarchy

* `Root`
   * `App`
      * `NavBar/Header/Search`
      * `MainPage`
   * `Footer`

## `NavBar`

* `NavBar`
   * Components:
      * `Search`(Bonus)
      * `SessionButtonsContainer` + `SessionButtons`
         * State: `session`

Note: All other components are rendered inside of MainPage. Footer has no state and will be rendered outside of `App`

## Bonus: `Search`
  * To do once time permits.

## Browse Events
* EventColumnContainer + EventCOlumn
   * Route: /#/events/:userLocation
   * State: currentUser[location]
   * Components:
      * EventColumnItem
         * State: currentUser[location][events]
   * Browse by Category splash(No state or props, so not a component)

#### Main Page wireframe: 
![main page wireframe image][logo]

[logo]: https://github.com/MatthewWanderers/EventTonight/blob/master/markdown_files_github/splash_wirefram.png

## Browse Events by Category
* EventListContainer + EventList
   * Route: /#/events/:userLocation/:category
   * State: currentUser[location][category]
   * Components:
      * EventListItem
         * State: currentUser[location][events]
* Bonus: Map
* Sort Events takes no state, but gives props to EventListContainer

#### ToDo: Insert wireframe here after transcribing

## Event Show Page (includes modal to buy tickets/register for events)
* EventShowContainer + EventShow
   * Route: /#/events/:EventId
   * State: event, event[tickets]

## Create Event Page
* EventFormContainer + EventForm
   * Route: /#/events/new and /#/events/:eventId/edit
   * State:errors.eventForm

## View Saved/Past/Upcoming Events
* Saved/Past/Upcoming Events Containers + EventList, EventColumns
   * Route: /#/users/:userId
   * State: events, users
   * Components:
      * EventColumnItems,EventListItems
      * State: chirps[:id], users[:id]

## Session
* SessionFormContainer + SessionForm
  * Route: /#/login and /#/signup
  * State: errors.login


