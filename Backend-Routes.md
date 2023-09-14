## HTML

- GET `/`
  - StaticPagesController#FrontendIndex

## API Endpoints

### Users

- GET `/api/users`
  - returns user information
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
  - returns photos
- GET `/api/photos/:photo_id`
  - returns a specific photo
- POST `/api/photos`
  - upload a photo
- PATCH `/api/photos/:photo_id`
  - edit a photo
- DELETE `/api/photos/:photo_id`
  - remove a photo

### Albums

- GET `/api/albums`
  - returns albums
- GET `/api/albums/:album_id`
  - returns a specific album
- POST `/api/albums`
  - create an album
- PATCH `/api/albums/:album_id`
  - edit an album
- DELETE `/api/albums/:album_id`
  - remove an album

### Comments

- POST `/api/comments`
  - post a comment
- DELETE `/api/comments/:comment_id`
  - delete a comment

### Tags

- GET `/api/tags`
  - returns tags
- POST `/api/tags`
  - create a tag
- DELETE `/api/tags/:tag_id`
  - delete a tag
