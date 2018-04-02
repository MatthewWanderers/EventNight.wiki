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

#### ToDo: Insert wireframe here after transcribing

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



ChirpShowContainer + ChirpShow
Route: /#/chirps/:chirpId
State: chirps[:id], users[:id]

ChirpFormContainer + ChirpForm
Route: /#/chirps/new and /#/chirps/:chirpId/edit
State:errors.chirpForm


