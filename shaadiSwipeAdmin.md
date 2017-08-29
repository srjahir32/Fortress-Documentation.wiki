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
