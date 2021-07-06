## API Routes

### Auth routes 

- GET
    - `api/auth/`
    - `api/auth/logout`
    - `api/auth/unauthorized`

- POST
    - `api/auth/login`
    - `api/auth/demo`
    - `api/auth/signup`

### User routes

- GET 
    - `api/users/`
    - `api/users/:id`
    - `api/users/songs`

- POST
    - `api/users/avatar`

### Song routes

- GET `api/songs/:id`
- POST `api/songs`
- PUT `api/songs/:id` 
- DELETE `api/songs/:id`

### Comments routes

- GET `api/comments/:id` 
- POST `api/comments`
- PUT `api/comments/:id` 
- DELETE `api/comments/:id`

## Frontend Routes

### Users routes

- `/login` Renders a login form
- `/signup` Renders a signup form
- `/users/:id` Renders a specific user page showing that user's description and uploaded songs

### Song routes

- `/users/:id/upload` Renders a song upload page 
- `/users/:id/songs/:id` Renders a specific song page. Comments and tags also render on this page.


