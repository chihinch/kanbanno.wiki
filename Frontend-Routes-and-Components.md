# Frontend Routes and Components

## Organization
The components are organized as follows:

* Root
  * App
    * NavBar
    * MainComponent

(The app does not have a footer)

## Routes for Rendering MainComponent
These routes are defined in App:

* `/`
  * `Splash` if not logged in
  * `BoardIndex` if logged in (same as `/boards`)
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/boards`
  * `BoardIndex`
    * `BoardIndexItem`
  * `BoardForm`
* `/boards/:boardId`
  * `ListIndex`
    * `ListIndexItem`
      * `CardList`
        * `CardListItem`
      * `CardForm`
    * `ListForm`
* `/cards/:cardId`
  * `CardShow`
    * `CardForm`
    * `CommentForm`

