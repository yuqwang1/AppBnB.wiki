## **Backend Routes**


## **HTML**
* `GET /` `StaticPagesController#root`

## **API** Endpoints
### **`users`**
* `POST/api/users` - sign up 

### **`session`**
* `POST/api/session` - log in
* `DELETE/api/session` - log out

### **`spots`**
* `GET/api/spots` - return bunch of relevant spots 
* `GET/api/spots/:id` - return the spot user clicked
* `POST/api/spots` - create a new spot
* `PATCH/api/spots/:id` - update a spot

### **`bookings`**
* `GET/api/bookings` - return bookings of current user
* `POST/api/spots/:spot_id/bookings` - create a new booking
* `DELETE/api/bookings/:id` - remove a booking

### **`reviews`**
* `POST/api/spots/:spot_id/reviews` - post a new review
* `DELETE/api/reviews/:id` - remove a review