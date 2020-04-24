### HTML
* GET / StaticPagesController#root

### API Endpoints
* users
  * GET /api/users - returns the user information 
  * POST /api/users - sign up
  * PATCH /api/users - update the user info
* session
  * POST /api/session - log in
  * DELETE /api/session - log out

* items
  * GET /api/items - return all items
  * GET /api/items/:id - return single item

* reviews
  * POST /api/reviews - create a review
  * GET /api/reviews/:id - show all reviews for an item(by id)