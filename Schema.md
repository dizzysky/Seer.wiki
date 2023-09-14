### Postgres Database Schema

#### `users`

|  `column_name`     | `data_type` | `details`                       |
| ---------------- | --------- | ----------------------------------- |
| id               | bigint    | not null, primary key               |
| username         | string    | not null, indexed, unique           |
| email            | string    | not null, indexed, unique           |
| first_name       | string    | optional                            |
| last_name        | string    | optional                            | 
| password_digest  | string    | not null                            |
| session_token    | string    | not null, indexed, unique           |
| created_at       | datetime  | not null                            |
| updated_at       | datetime  | not null                            |

- index on username, unique: true
- index on email, unique: true
- index on session_token, unique: true
- has_many :photos
- has_many :albums
- has_many :comments
- has_many :tags

#### `photos`

|  `column_name`| `data_type`| `details`                                   |
| ------------- | --------- | -------------------------------------------- |
| id            | bigint    | not null, primary key                        |
| caption       | string    | optional                                     |
| uploader_id   | integer   | not null, indexed, foreign key               |
| album_id      | bigint    | optional                                     |
| created_at    | datetime  | not null                                     |
| updated_at    | datetime  | not null                                     |

- uploader_id references users
- index on uploader_id
- belongs_to :uploader

#### `albums`

|  `column_name`     | `data_type` | `details`                       |
| ------------- | --------- | -------------------------------------------- |
| id            | bigint    | not null, primary key                        |
| title         | string    | not null                                     |
| creator_id    | integer   | not null, indexed, foreign key               |
| created_at    | datetime  | not null                                     |
| updated_at    | datetime  | not null                                     |

- creator_id references users
- index on creator_id
- belongs_to :creator

#### `comments`

|  `column_name`     | `data_type` | `details`                       |
| ------------- | --------- | -------------------------------------------- |
| id            | bigint    | not null, primary key                        |
| body          | string    | not null                                     |
| author_id     | integer   | not null, indexed, foreign key               |
| photo_id      | integer   | not null, indexed, foreign key               |
| created_at    | datetime  | not null                                     |
| updated_at    | datetime  | not null                                     |

- author_id references users
- photo_id references photos
- index on author_id
- index on photo_id
- belongs_to :author
- belongs_to :photo

#### `tags`

|  `column_name`     | `data_type` | `details`                       |
| ------------- | --------- | -------------------------------------------- |
| id            | bigint    | not null, primary key                        |
| name          | string    | not null                                     |
| photo_id      | integer   | not null, indexed, foreign key               |
| created_at    | datetime  | not null                                     |
| updated_at    | datetime  | not null                                     |

- photo_id references photos
- index on photo_id
- index on name
- belongs_to :photo
