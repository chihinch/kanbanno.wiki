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
  * `Dashboard` if logged in
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/:username/boards`
  * `BoardIndex`
    * `BoardIndexItem`
  * `BoardForm`
* `/boards/:title`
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

