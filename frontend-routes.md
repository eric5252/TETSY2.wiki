### Our components are organized as follows:
* Root
  * App
      * Header
      * (main component goes here)
      * Footer
### The following routes, defined in App, will render components between Header and Footer.
* /
  * login
    * SessionForm
  * /signup
    * SessionForm
  * /users/:userId
    * UserReview
  * /items/new
    * ItemForm
  * //:itemId
    * ItemShow
  * /items/:itemId/review
    * ReviewForm