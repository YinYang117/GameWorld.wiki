# Routes 
This app uses the following routes,
and each route should be proceeded with '/api'

## User
* /users/ : post : creates a new user

## Products
* /products/ | get | gets all products
* /products/:productId | get | gets a specific product based off id
* /products/new | post | creates new product
* /products/:productId | put | submit edits to an existing product at this id
* /products/:productId | delete | deletes product at this id 

## Discussions
* /discussions/ | get | gets all discussions
* /discussions/product/:productId | get | gets all discussions for a specific product
* /discussions/user/:userId | get | gets all discussions for a specific user
* /discussions/new | post | creates new discussion
* /discussions/:discussionId | put | submit edits to an existing discussion at this id
* /discussions/:discussionId | delete | deletes discussion at this id 

## Session
* /session/ | post | login with credentials and password
* /session/ | delete | log out the user
* /session/ | get | restore session user

