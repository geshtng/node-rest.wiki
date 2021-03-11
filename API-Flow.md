This `node-rest` has some APIs:
1. CRUD user
2. Authentication (`login` and `register`)
3. Generate first admin (you can call this API one time only)

# The Flows
### Get all users
Endpoint
```http
GET localhost:8080/user/get_all
```

Role: `admin`

Flow:<br>
<img src="https://i.ibb.co/YXBG6bk/Screenshot-from-2021-03-11-10-55-54.png" alt="get_all_flow" width="500" height="400"/>
<br><br>

### Get user by ID
Endpoint
```http
GET localhost:8080/user/get_by_id/:_id
```

Role: `admin`, `user`

Flow:<br>
<img src="https://i.ibb.co/jMLhytz/Screenshot-from-2021-03-11-11-08-26.png" alt="get_by_id_flow" width="500" height="400"/>
<br><br>

### Create user
Endpoint
```http
POST localhost:8080/user/create
```

Role: `admin`

Flow:<br>
<img src="https://i.ibb.co/k9GrTWv/Screenshot-from-2021-03-11-11-14-59.png" alt="create_flow" width="500" height="400"/>
<br><br>

### Update user
Endpoint
```http
POST localhost:8080/user/update/:_id
```

Role: `admin`

Flow:<br>
<img src="https://i.ibb.co/syTRk57/Screenshot-from-2021-03-11-11-21-01.png" alt="update_flow" width="500" height="400"/>

### Delete user
Endpoint
```http
POST localhost:8080/user/delete
```

Role: `admin`

Flow:<br>
<img src="https://i.ibb.co/t86HFZJ/Screenshot-from-2021-03-11-11-22-43.png" alt="delete_flow" width="500" height="400"/>

### Login
Endpoint
```http
POST localhost:8080/login
```

Role: `-`

Flow:<br>
<img src="https://i.ibb.co/7jtdPWf/Screenshot-from-2021-03-11-11-28-41.png" alt="login_flow" width="500" height="400"/>