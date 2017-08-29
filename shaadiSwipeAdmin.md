## Admin apis

### 1. Login 
Send `POST` request to `https://shaadiswipeadmin.herokuapp.com/admin/signin` 
#### Parameter
* email(String)
* password(String)

**Example:**
````
curl -X POST \
-H 'Content-Type: application/x-www-form-urlencoded' \
-H "AUTHORIZATION:  \
https://shaadiswipeadmin.herokuapp.com/admin/signin
````
**Response:**
````    
 {
    "code": 200,
    "status": 1,
    "message": "Login success",
    "data": {
        "_id": "59a50dbb734d1d7ab9eb5fe2",
        "email": "admin@gmail.com",
        "username": "admin",
        "phone": "9876543210"
    }
 }
````

### 2. All logged in user listing 
Send `GET` request to `https://shaadiswipeadmin.herokuapp.com/api/admin/alluser` 
#### Parameter
* token(String)

**Example:**
````
curl -X GET \
-H 'Content-Type: application/x-www-form-urlencoded' \
-H "AUTHORIZATION:  token" \
https://shaadiswipeadmin.herokuapp.com/api/admin/alluser
````
**Response:**
````    
 {
    "code": 200,
    "status": 1,
    "message": "User found",
    "data": [
        {
            "_id": "599d6df98234cf00117a8fb1",
            "phone": "1112223334",
            "imgData": [],
            "action": {
                "like": [
                    "5982adb9cf35e000110209ef"
                ],
                "unlike": [
                    "5982adb9cf35e000110209ef"
                ],
                "superlike": [
                    "5982adb9cf35e000110209ef"
                ],
                "connections": [],
                "blockId": []
            },
            "isUpdated": 1
        },
        {
            "_id": "599d6d3f8234cf00117a8fb0",
            "phone": " 918295666500",
            "im......
````

### 3. Profile view of users 
Send `GET` request to `https://shaadiswipeadmin.herokuapp.com/api/admin/userById/:id` 
#### Parameter
* id(String)
* token(String)

**Example:**
````
curl -X GET \
-H 'Content-Type: application/x-www-form-urlencoded' \
-H "AUTHORIZATION:  token" \
https://shaadiswipeadmin.herokuapp.com/api/admin/userById/599d6df98234cf00117a8fb1
````
**Response:**
````    
 {
    "code": 200,
    "status": 1,
    "message": "User found",
    "data": {
        "_id": "599d6df98234cf00117a8fb1",
        "phone": "1112223334",
        "imgData": [],
        "action": {
            "like": [
                "5982adb9cf35e000110209ef"
            ],
            "unlike": [
                "5982adb9cf35e000110209ef"
            ],
            "superlike": [
                "5982adb9cf35e000110209ef"
            ],
            "connections": [],
            "blockId": []
        },
        "isUpdated": 1
    }
}
````