## Backend Routes ##

## HTML ##
+ `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints ##

### `users` ###

+ `GET /api/users/:id` - return user information of user
+ `POST /api/users` - sign up

### `session` ###

+ `GET /api/session` - restore session
+ `POST /api/session` - login
+ `DELETE /api/session` - logout

### `spots` ### 

+ `GET /api/spots` - return all spots
+ `GET /api/spots/:id` - return a spot
+ `POST /api/spots` - create a spot
+ `PATCH /api/spots/:id` - edit a spot
+ `DELETE /api/spots/:id` - remove a existing spot

### `bookings` ###

+ `GET /api/bookings` - return all bookings
+ `GET /api/bookings/:id` - return a booking
+ `POST /api/bookings` - create a new booking
+ `PATCH /api/bookings/:id` - edit a existing booking
+ `DELETE /api/bookings/:id` - remove a existing booking

### `reviews` ###

+ `POST /api/reviews/` - create a new review
+ `DELETE /api/reviews/:id` - delete an existing review
+ `PATCH /api/reviews/:id` - edit a existing review