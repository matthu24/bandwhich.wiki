## HTML
* `GET /` `StaticPagesController#root`

## Front end routes
* `/sign in`
* `/sign up`
* `/discover- list of artists`
* `/users/:userId- artist page, shows albums` 
* `/tracks/new- create a track form`
* `/albums/:albumId- album page, shows tracks`

## API endpoints 

### Users
* `POST /api/users` - sign up
* `GET /api/users/:id` - returns user/artist

### Sessions
* `POST /api/session` - log in 
* `DELETE /api/session` - log out

### Albums
* `GET /api/albums/:id` - returns album
* `GET /api/users/:id/albums` -returns albums for a particular user
* `POST /api/albums`- creates a album
* `PATCH /api/albums/:id` - edit a album
* `DELETE /api/albums/:id` - remove a album

### Tracks
* `GET /api/albums/:id/tracks`- returns songs from a particular album
* `POST /api/tracks` - creates a track
* `DELETE /api/tracks/:id` - remove a track