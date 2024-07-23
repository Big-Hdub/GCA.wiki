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

## Courses

### Get all courses
- endpoint: `/api/courses/`
- method: `GET`
- body: `False`

### Get details of a course by Id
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
- endpoint: `/api/lessons/`
- method: `GET`
- body: `False`

### Get details of a course by Id
- endpoint: `/api/lessons/<int:lesson_id>`
- method: `GET`
- body: `False`

### Create a Course
- endpoint: `/api/lessons`
- method: `POST`
- body: `True`

### Update a Course
- endpoint: `/api/lessons/<int:lesson_id>`
- method: `PUT`
- body: `True`

### Delete a Course
- endpoint: `/api/lessons/<int:lesson_id>`
- method: `DELETE`
- body: `False`