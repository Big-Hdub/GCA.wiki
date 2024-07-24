## Auth
### Signup
- endpoint: `/api/auth/signup`
- method: `POST`
- body: {
          'first_name': 'New',
          'last_name': 'User',
          'age': 20,
          'email': 'user@email.com',
          'username': 'newuser',
          'password': 'password'
        }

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

## Courses

### Get all Courses
- endpoint: `/api/courses/`
- method: `GET`
- body: `False`

### Get details of a Course by Id
- endpoint: `/api/courses/<int:course_id>`
- method: `GET`
- body: `False`

### Create a Course
- endpoint: `/api/courses`
- method: `POST`
- body: `True`

### Update a Course
- endpoint: `/api/courses/<int:course_id>`
- method: `PUT`
- body: `True`

### Delete a Course
- endpoint: `/api/courses/<int:course_id>`
- method: `DELETE`
- body: `False`

## Curriculum

### Get all Curriculum
- endpoint: `/api/curriculums/`
- method: `GET`
- body: `False`

### Get details of a Curriculum by Id
- endpoint: `/api/curriculums/<int:curriculum_id>`
- method: `GET`
- body: `False`

### Create a Curriculum
- endpoint: `/api/curriculums`
- method: `POST`
- body: `True`

### Update a Curriculum
- endpoint: `/api/curriculums/<int:curriculum_id>`
- method: `PUT`
- body: `True`

### Delete a Curriculum
- endpoint: `/api/curriculums/<int:curriculum_id>`
- method: `DELETE`
- body: `False`
