## Facebook apis

### 1. Login using facebook token
Send `POST` request to `https://shadiswipe.herokuapp.com/signin` 
#### Parameter
* accessToken(String)

**Example:**
````
curl -X POST \
-H 'Content-Type: application/json' \
-H "AUTHORIZATION:  \
https://shadiswipe.herokuapp.com/signin
````
**Response:**
````    
 {
    "code": 200,
    "status": "success",
    "message": "User alredy exist",
    "newUser": false,
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6InRyYWl5YW5p....",
    "data": {
        "_id": "597c78f9f99f9d0fadd700f4",
        "fb_id": "1575184835866452",
        "name": "Tejas Raiyani",
        "email": "traiyani75@gmail.com",
        "gender": "male",
        "birthday": "01/16/1993",
        "city": "surat"
    }
}
````

### 2. Edit User Details
Send `POST` request to `https://shadiswipe.herokuapp.com/api/editUser` 
#### Parameter
* token(String)*
* facebookUserLink(Sting)
* name(Sting)
* phone(Integer)
* username(Sting)
* gender(Sting)
* dob(Sting)
* password(Sting)
* description(Sting)
* aboutyou(String)
* language(String)
* materialStatus(Sting)
* city(Sting)
* state(Sting)
* locationLatitude(Sting)
* locationLongitude(Sting)
* profileImage(Sting)
* age(Integer)
* religion(Sting)
* caste(Sting)
* physicalDisability(Sting)
* education(Sting)
* education_in(Sting)
* hobbies(Sting)
* profession(Sting)
* height(Sting)
* siblings(Sting)
* annualIncome(Sting)
* smoke(Sting)
* drink(Sting)
* diet(Sting)
* familyValues(Sting)

**Example:**
````
curl -X POST \
-H 'Content-Type: application/json' \
-H "AUTHORIZATION:  \
https://shadiswipe.herokuapp.com/editUser
````
**Response:**
````    
{
    "code": 200,
    "status": "success",
    "message": "User details updated successfully",
    "data": [
        {
            "_id": "597c78f9f99f9d0fadd700f4",
            "fb_id": "1575184835866452",
            "name": "Tejas Raiyani",
            "email": "traiyani75@gmail.com",
            "gender": "male",
            "birthday": "01/16/1993",
            "city": "ahmdabad"
        }
    ]
}
````
### 3. Get User Details
Send `POST` request to `https://shadiswipe.herokuapp.com/api/viewDetails` 
#### Parameter
* token(String)

**Example:**
````
curl -X POST \
-H 'Content-Type: application/json' \
-H "AUTHORIZATION:  \
https://shadiswipe.herokuapp.com/api/viewDetails
````
**Response:**
````    
{
    "code": 200,
    "status": "success",
    "message": "User details get.",
    "data": [
        {
            "_id": "597c78f9f99f9d0fadd700f4",
            "fb_id": "1575184835866452",
            "name": "Tejas Raiyani",
            "email": "traiyani75@gmail.com",
            "gender": "male",
            "birthday": "01/16/1993",
            "city": "ahmdabad"
        }
    ]
}
````

## Phone api

### 1. Login using phone number
Send `POST` request to `https://shadiswipe.herokuapp.com/phoneSignin` 
#### Parameter
* phone(String/Number)

**Example:**
````
curl -X POST \
-H 'Content-Type: application/json' \
-H "AUTHORIZATION:  \
https://shadiswipe.herokuapp.com/phoneSignin
````
**Response:**
````    
 {
    "code": 200,
    "status": "success",
    "message": "New user created",
    "newUser": true,
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwaG9uZSI6IjkwOTk...",
    "data": {
        "phone": "9099414493",
        "_id": "597f303fcc2dc97cde26a888"
    }
}
````

### 2. Edit User Details
Send `POST` request to `https://shadiswipe.herokuapp.com/api/editUserphone` 
#### Parameter
* token(String)*
* facebookUserLink(Sting)
* name(Sting)
* email(String)
* username(Sting)
* gender(Sting)
* dob(Sting)
* password(Sting)
* description(Sting)
* aboutyou(String)
* language(String)
* materialStatus(Sting)
* city(Sting)
* state(Sting)
* locationLatitude(Sting)
* locationLongitude(Sting)
* profileImage(Sting)
* age(Integer)
* religion(Sting)
* caste(Sting)
* physicalDisability(Sting)
* education(Sting)
* education_in(Sting)
* hobbies(Sting)
* profession(Sting)
* height(Sting)
* siblings(Sting)
* annualIncome(Sting)
* smoke(Sting)
* drink(Sting)
* diet(Sting)
* familyValues(Sting)

**Example:**
````
curl -X POST \
-H 'Content-Type: application/json' \
-H "AUTHORIZATION:  \
https://shadiswipe.herokuapp.com/editUserphone
````
**Response:**
````    
{
    "code": 200,
    "status": "success",
    "message": "User details updated successfully",
    "data": [
        {
            "_id": "597f303fcc2dc97cde26a888",
            "phone": "9099414493",
            "city": "ahmdabad"
        }
    ]
}
````
### 3. Get User Details
Send `POST` request to `https://shadiswipe.herokuapp.com/api/viewDetailsphone` 
#### Parameter
* token(String)

**Example:**
````
curl -X POST \
-H 'Content-Type: application/json' \
-H "AUTHORIZATION:  \
https://shadiswipe.herokuapp.com/api/viewDetailsphone
````
**Response:**
````    
{
    "code": 200,
    "status": "success",
    "message": "User details get.",
    "data": [
        {
            "_id": "597f303fcc2dc97cde26a888",
            "phone": "9099414493",
            "city": "ahmdabad"
        }
    ]
}
````

## For Both

### 1. Settings
Send `POST` request to `https://shadiswipe.herokuapp.com/api/settings` 
#### Parameter
* token(String)*
* pluseUser(String)* [true/false]
* showMe(String)* [male/female/both]
* ageRange(String)* [18-25]
* maximumDistance(String)* [250km]
* notificationNewMatches(String)* [true/false]
* notificationMessages(String)* [true/false]
* notificationMessagesLikes(String)* [true/false]
* notificationSuperLikes(String)* [true/false]


**Example:**
````
curl -X POST \
-H 'Content-Type: application/json' \
-H "AUTHORIZATION:  \
https://shadiswipe.herokuapp.com/api/settings
````
**Response:**
````    
{
    "code": 200,
    "status": "success",
    "message": "setting created successfully... ",
    "newData": true,
    "data": {
        "userID": "597f303fcc2dc97cde26a8",
        "pluseUser": "true",
        "showMe": "male",
        "ageRange": "18-25",
        "maximumDistance": "250km",
        "notificationNewMatches": "true",
        "notificationMessages": "true",
        "notificationMessagesLikes": "true",
        "notificationSuperLikes": "true"
    }
}
````