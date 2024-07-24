## Auth
### Signup
- require authentication: `False`
- require authorization: `False`
- endpoint: `/api/auth/signup`
- method: `POST`
- headers: `Content-Type: application/json`
- body: 
```
{
   'first_name': 'New',
   'last_name': 'User',
   'age': 20,
   'email': 'user@email.com',
   'username': 'newuser',
   'password': 'password'
}
```

### Login
- require authentication: `True`
- require authorization: `False`
- endpoint: `/api/auth/login`
- method: `POST`
- headers: `Content-Type: application/json`
- body: 
```
{
   'email': 'user@email.com',
   'password': 'password'
}
```

### Logout
- require authentication: `False`
- require authorization: `False`
- endpoint: `/api/auth/logout`
- method: `GET`
- body: `False`

## User

### Get all Users
- require authentication: `True`
- require authorization: `True`
- endpoint: `/api/users/`
- method: `GET`
- body: `False`

### Get a User by Id
- require authentication: `True`
- require authorization: `True`
- endpoint: `/api/users/<int:id>`
- method: `GET`
- body: `False`

## Courses

### Get all Courses
- require authentication: `True`
- require authorization: `True`
- endpoint: `/api/courses/`
- method: `GET`
- body: `False`

### Get details of a Course by Id
- require authentication: `True`
- require authorization: `True`
- endpoint: `/api/courses/<int:course_id>`
- method: `GET`
- body: `False`

### Create a Course
- require authentication: `True`
- require authorization: `True`
- endpoint: `/api/courses`
- headers: `Content-Type: application/json`
- method: `POST`
- body: 
```
{
   'title': 'New Course',
   'teacher': 2
}
```

### Update a Course
- require authentication: `True`
- require authorization: `True`
- endpoint: `/api/courses/<int:course_id>`
- method: `PUT`
- headers: `Content-Type: application/json`
- body: 
```
{
   'title': 'Edit Course',
   'teacher': 5
}
```

### Delete a Course
- require authentication: `True`
- require authorization: `True`
- endpoint: `/api/courses/<int:course_id>`
- method: `DELETE`
- body: `False`

## Curriculum

### Get all Curriculum
- require authentication: `True`
- require authorization: `True`
- endpoint: `/api/curriculums/`
- method: `GET`
- body: `False`

### Get details of a Curriculum by Id
- require authentication: `True`
- require authorization: `True`
- endpoint: `/api/curriculums/<int:curriculum_id>`
- method: `GET`
- body: `False`

### Create a Curriculum
- require authentication: `True`
- require authorization: `True`
- endpoint: `/api/curriculums`
- method: `POST`
- headers: `Content-Type: application/json`
- body:
```
{
   'title': 'New lesson',
   'lesson': 1,
   'text': 'Twinkle, twinkle, little star,
            How I wonder what you are!
            Up above the world so high,
            Like a diamond in the sky.
            Twinkle, twinkle, little star,
            How I wonder what you are!',
   'type': 'reading',
   'course_id': 2,
}
```

### Update a Curriculum
- require authentication: `True`
- require authorization: `True`
- endpoint: `/api/curriculums/<int:curriculum_id>`
- method: `PUT`
- headers: `Content-Type: application/json`
- body: 
```
{
   'title': 'Edit lesson',
   'lesson': 4,
   'text': 'How now brown cow,
            How now brown cow,
            How now brown cow,
            How now brown cow.,
   'type': 'reading',
   'course_id': 1,
}
```

### Delete a Curriculum
- require authentication: `True`
- require authorization: `True`
- endpoint: `/api/curriculums/<int:curriculum_id>`
- method: `DELETE`
- body: `False`
