## End point
### https://shadiswipe.herokuapp.com/

## 1. Get User Details
Send `POST` request to `/getUserDetails` 
#### Parameter
* accessToken(String)

**Example:**
````
curl -X POST \
-H 'Content-Type: application/json' \
-H "AUTHORIZATION:  \
https://shadiswipe.herokuapp.com/getUserDetails
````
**Response:**
````    
 {
    "code": 200,
    "status": "success",
    "message": "User alredy exist",
    "data": {
        "_id": "597c78f9f99f9d0fadd700f4",
        "fb_id": "1575184835866452",
        "name": "Tejas Raiyani",
        "email": "traiyani75@gmail.com",
        "gender": "male",
        "birthday": "01/16/1993"
    }
}
````
