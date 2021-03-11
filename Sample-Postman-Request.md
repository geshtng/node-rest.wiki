# Sample Postman Request

### Login
```http
POST localhost:8080/login
```
Authorization: `-`

Form Body: `x-www-form-urlencoded`
```bash
username: <string>
password: <string>
```

<hr>

### Register
```http
POST localhost:8080/register
```
Authorization: `-`

Form Body: `x-www-form-urlencoded`
```bash
fullname: <string>
username: <string>
password: <string>
```

<hr>

### Create user
```http
POST localhost:8080/user/create
```
Authorization: `Bearer Token - Admin`

Form Body: `x-www-form-urlencoded`
```bash
fullname: <string>
username: <string>
password: <string>
role: <string> # optional, fill with 'user' or 'admin'
```

<hr>

### Update user
```http
POST localhost:8080/user/update/:_id
```
Authorization: `Bearer Token - Admin`

Params: `user id`

Form Body: `x-www-form-urlencoded`
```bash
fullname: <string>
username: <string>
password: <string>
role: <string> # optional, fill with 'user' or 'admin'
```

<hr>

### Delete user
```http
POST localhost:8080/user/delete
```
Authorization: `Bearer Token - Admin`

Form Body: `x-www-form-urlencoded`
```bash
_id: <string>
```

<hr>

### Get all users
```http
GET localhost:8080/user/get_all
```
Authorization: `Bearer Token - Admin`

<hr>

### Get user by id
```http
GET localhost:8080/user/get_by_id/:_id
```
Authorization: `Bearer Token - Admin/User`

Params: `user id`