## Auth
### Signup
- endpoint: `/api/auth/signup`
- method: `POST`
- body: `True`

### Login
- endpoint: `/api/auth/login`
- method: `POST`
- body: `True`

### Logout
- endpoint: `/api/auth/logout`
- method: `GET`
- body: `False`

## User

### Get all Users
- endpoint: `/api/users/`
- method: `GET`
- body: `False`

### Get a User by Id
- endpoint: `/api/users/<int:id>`
- method: `GET`
- body: `False`