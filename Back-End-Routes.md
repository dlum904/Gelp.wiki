# HTML
* `GET /StaticPagesController#root`
# users
* `GET /api/users` - returns the user information
* `POST /api/users` - sign up
# session
* `POST /api/session` - login
* `DELETE /api/session` - logout
# businesses
* `GET /api/businesses` - returns businesses
* `GET /api/businesses/:id` - returns a single business page
# images
* `GET /api/businesses/:id/images` - returns a business' images
* `GET /api/businesses/:id/images/:id` - returns a single business' image
# reviews
* `GET /api/businesses/:id/reviews` - returns all reviews for a business
* `GET /api/businesses/:id/reviews/:id` - returns a single review for a business
# review_images
* `GET /api/businesses/:id/reviews/:id/images` - returns all images for a single review
* `GET /api/businesses/:id/reviews/:id/images/:id` - returns a single image for a single review
 