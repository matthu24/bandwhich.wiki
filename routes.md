## Front end routes
* /sign in
* /sign up
* /discover- list of artists
* /users/:userId- artist page, shows albums 
* /tracks/new- create a track form
* /albums/:albumId- album page, shows tracks

## API endpoints 

### Users-
* POST /api/users - sign up
* GET /api/users/:id - returns user/artist

### Albums-
* GET /api/albums/:id - returns album
* POST /api/chirps - creates a chirp
* PATCH /api/chirps/:id - edit a chirp
* DELETE /api/chirps/:id - remove a chirp

### Tracks-
* POST /api/tracks - creates a chirp
* DELETE /api/tracks/:id - remove a chirp