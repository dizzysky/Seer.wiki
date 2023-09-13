```javascript
{
  "entities": {
    "photos": {
      "1": {
        "id": 1,
        "caption": "Sunset at the beach",
        "uploaderId": 11
      },
      "2": {
        "id": 2,
        "caption": "Mountain view",
        "uploaderId": 25
      }
    },
    "albums": {
      "1": {
        "id": 1,
        "title": "Summer 2023",
        "creatorId": 11
      }
    },
    "comments": {
      "1": {
        "id": 1,
        "body": "Beautiful photo!",
        "authorId": 25,
        "photoId": 1
      }
    },
    "tags": {
      "1": {
        "id": 1,
        "name": "sunset",
        "photoId": 1
      }
    },
    "users": {
      "11": {
        "id": 11,
        "username": "photo_wizard",
        "imgUrl": null
      },
      "25": {
        "id": 25,
        "username": "nature_lover",
        "imgUrl": "https://cdn.pixabay.com/photo/2016/08/11/23/48/pexels-photo-158471.jpeg"
      }
    }
  },
  "ui": {
    "loading": false,
    "modal": false
  },
  "errors": {
    "login": ["Incorrect username/password combination"],
    "photoForm": ["Photo caption cannot be blank"],
    "albumForm": ["Album title cannot be blank"]
  },
  "session": {
    "currentUserId": 25
  }
}
```