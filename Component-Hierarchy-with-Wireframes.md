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
* EventIndexContainer + EventIndex
   * Route: /#/eventIndex/:userLocation
   * State: currentUser[location]
   * Components:
      * EventIndexItem
         * State: currentUser[location][events]
   * Browse by Category splash(No state or props, so not a component)

### ToDo: Insert wireframe here after transcribing

EventIndexContainer + EventIndex
Route: /#/users/:userId
State: chirps, users
Components:
ChirpIndexItem
State: chirps[:id], users[:id]
(same view as dashboard, but with different chirps from the redux store)

ChirpShowContainer + ChirpShow
Route: /#/chirps/:chirpId
State: chirps[:id], users[:id]

ChirpFormContainer + ChirpForm
Route: /#/chirps/new and /#/chirps/:chirpId/edit
State:errors.chirpForm


