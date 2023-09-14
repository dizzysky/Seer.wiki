## HTML

- GET `/` 
  - StaticPagesController#FrontendIndex

## API Endpoints

### Users

- GET `/api/users`
  - returns the user information for profile displays and the User Search feature
- POST `/api/users`
  - sign up

### Session

- GET `/api/session`
  - restore session
- POST `/api/session`
  - log in
- DELETE `/api/session`
  - log out

### Photos

- GET `/api/photos`
  - returns relevant photos (filtered by data/params)
- GET `/api/photos/:id`
  - returns specific photo
- POST `/api/photos`
  - upload a photo
- PATCH `/api/photos/:id`
  - edit a photo
- DELETE `/api/photos/:id`
  - remove a photo

### Albums

- GET `/api/albums`
  - returns relevant albums (filtered by data/params)
- GET `/api/albums/:id`
  - returns specific album
- POST `/api/albums`
  - create an album
- PATCH `/api/albums/:id`
  - edit an album
- DELETE `/api/albums/:id`
  - remove an album

### Comments

- POST `/api/comments`
  - post a comment
- DELETE `/api/comments/:id`
  - delete a comment

### Tags

- GET `/api/tags`
  - returns tags for photos
- POST `/api/tags`
  - create a tag
- DELETE `/api/tags/:id`
  - delete a tag
