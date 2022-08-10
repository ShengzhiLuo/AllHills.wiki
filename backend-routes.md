# Backend Routes

## HTML

* ``GET/`` ``StaticPagesController#root``

## API Endpoints

### ``users``
* ``GET /api/users/:id`` - show a user's trails reviews
* ``PATCH /api/users/:id`` - edit a user's trails reviews
* ``POST /api/users`` - sign up
* ``DELETE /api/users/:id`` - remove a user's trails reviews

### ``session``
* ``POST /api/session`` -log in
* ``DELETE /api/session`` -log out

### ``parks``
* ``GET /api/parks`` - show a list of parks (filtered by ``data``/``params``)
* ``GET /api/parks/:id`` - show a specific park 

### ``trails``
* ``GET /api/trails`` - show a list of trails (filtered by ``data``/``params``)
* ``GET /api/trails/:id`` - show a specific trail

### ``reviews``
* ``POST /api/trails/:id/reviews`` - create a review
### ``photos``
* ``GET /api/trails/:id/photos`` - show the photos of a trail