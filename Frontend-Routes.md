Our components are organized as follows:

* Root
    * App
        * NavBar
        * (main component goes here)
        * Footer

The following routes will be in `App`, and will render in-between` Navbar `and `Footer.` 

* `/`
  * splash page
* `/login`
  * SessionForm
* `/signup`
  * SessionForm
* `/users/:userId` 
  * Profile Component
  * BoardIndex
    * BoardIndexItem
* `/board/new`
   * BoardForm
* `/board/:boardId/edit`
  * BoardForm
* `/list/new`
  * ListForm
* `/list/:listId/edit`
  * ListForm
* `/card/new`
  * CardForm
* `/card/:listId/edit`
  * CardForm