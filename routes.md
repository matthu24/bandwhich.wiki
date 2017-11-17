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
* POST /api/albums- creates a album
* PATCH /api/albums/:id - edit a album
* DELETE /api/albums/:id - remove a album

### Tracks-
* POST /api/tracks - creates a track
* DELETE /api/tracks/:id - remove a track