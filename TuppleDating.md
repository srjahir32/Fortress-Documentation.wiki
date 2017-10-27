
## Facebook apis

### 1. Login using facebook token
Send `POST` request to `https://tuppledating.herokuapp.com/signin` 
#### Parameter
* accessToken(String)

**Example:**
````
curl -X POST \
-H 'Content-Type: application/x-www-form-urlencoded' \
-H "AUTHORIZATION:  \
https://tuppledating.herokuapp.com/signin
````
**Response:**
````    
 {
    "code": 200,
    "status": 1,
    "message": "New user created.",
    "newUser": true,
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpX....",
    "data": {
        "facebookUserId": "1567673073446854",
        "name": "Bhavesh Kumbhani",
        "email": "kumbhanibhavesh1@gmail.com",
        "gender": "male",
        "phone": null,
        "dob": "30/04/1994",
        "age": 23,
        "work": "Software/Web Developer",
        "imgData": [],
        "about_me": "I'm going to change the World using  a-z,A-z,0-9 and special characters.",
        "location": "",
        "locationLatitude": "",
        "locationLongitude": "",
        "interest": "Epic Facts, Central De Desbloqueio Apple, કિસાન હેલ્પ લાઈન ગુજરાત, Eliseu Fermino, Loom, CoDesign, Gujarat Pariwar, Nielsen, Cisco, Carbon Black Inc., Modern Tribe, eyeo GmbH, Automattic, YOGA by Mitul Lathiya, Top App Creators, Web designer, I am an It expert, but not Geek, Website Design In India, Anne Filippi Pro, Dream Broker, Iskcon Narasaraopet, ScoopNow, UET's Einsteins, anwalt.de - Karriere, જલ્સા કરોને જેંતીલાલ Jalsa Karo ne Jentilal",
        "education": "BCA collage sabargam",
        "isDeleted": false,
        "_id": "59e09ae96038aa02927d97c6"
    }
}
````



## Phone api

### 1. Login using phone number
Send `POST` request to `https://tuppledating.herokuapp.com/phoneSignin` 
#### Parameter
* phone(String/Number)

**Example:**
````
curl -X POST \
-H 'Content-Type: application/x-www-form-urlencoded' \
-H "AUTHORIZATION:  \
https://tuppledating.herokuapp.com/phoneSignin
````
**Response:**
````    
 {
    "code": 200,
    "status": 1,
    "message": "New user created.",
    "newUser": true,
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6Imt1bWJoYW5pYmhhdmVzaDFAZ21haWwuY29tIiwiaWF0IjoxNTA3ODkxOTQ1LCJleHAiOjE1MTA0ODM5NDV9.5xWGzjKhmGXjfjxC4hJCtV--KoKiEyFJq-Q0no8vEes",
    "data": {
        "name": "",
        "email": "",
        "gender": "",
        "phone": "9876543210",
        "dob": "",
        "age": "",
        "work": "",
        "imgData": [],
        "about_me": "",
        "location": "",
        "locationLatitude": "",
        "locationLongitude": "",
        "interest": "",
        "education": "",
        "isDeleted": false,
        "_id": "59e09ae96038aa02927d97c7"
    }
}
````
## For Both

### 1. Edit User Details
Send `POST` request to `https://tuppledating.herokuapp.com/api/editUser` 
#### Parameter
* token(String)*
* name 
* gender
* dob
* location
* about_me 
* locationLatitude 
* locationLongitude
* education
* work
* interest
* user_type 
* lastonline 
* numberoflikes 
* isDeleted

**Example:**
````
curl -X POST \
-H 'Content-Type: application/x-www-form-urlencoded' \
-H "AUTHORIZATION:  \
https://tuppledating.herokuapp.com/editUser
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
            "name": "Tejas Raiyani"
        }
    ]
}
````
### 2. Get User Details
Send `GET` request to `https://tuppledating.herokuapp.com/api/viewDetails` 
#### Parameter
* token(String)

**Example:**
````
curl -X GET \
-H "token:token(String)  \
https://tuppledating.herokuapp.com/api/viewDetails
````
**Response:**
````    
{
    "code": 200,
    "status": 1,
    "message": "User details get.",
    "data": {
        "_id": "59e09ae96038aa02927d97c6",
        "facebookUserId": "1567673073446854",
        "name": "Bhavesh Kumbhani",
        "email": "kumbhanibhavesh1@gmail.com",
        "gender": "male",
        "phone": "",
        "dob": "30/04/1994",
        "age": 23,
        "work": "Software/Web Developer",
        "imgData": [],
        "about_me": "I'm going to change the World using  a-z,A-z,0-9 and special characters.",
        "location": "",
        "locationLatitude": "",
        "locationLongitude": "",
        "interest": "Epic Facts, Central De Desbloqueio Apple, કિસાન હેલ્પ લાઈન ગુજરાત, Eliseu Fermino, Loom, CoDesign, Gujarat Pariwar, Nielsen, Cisco, Carbon Black Inc., Modern Tribe, eyeo GmbH, Automattic, YOGA by Mitul Lathiya, Top App Creators, Web designer",
        "education": "BCA collage sabargam",
        "isDeleted": false
    }
}
````
### 3. Settings
Send `POST` request to `https://tuppledating.herokuapp.com/api/settings` 
#### Parameter
* token(String)*
* pluseUser(String)* [true/false]
* showMe(String)* [male/female/both]
* ageRange(String)* [18-25]
* distance(String)* [250km] 
* notificationNewMatches(String)* [true/false]
* notificationMessages(String)* [true/false]
* showMymobile(String)* [true/false]
* showMylocation(String)* [true/false]
* showMyage(String)* [true/false]

**Example:**
````
curl -X POST \
-H 'Content-Type: application/x-www-form-urlencoded' \
-H "AUTHORIZATION:  \
https://tuppledating.herokuapp.com/api/settings
````
**Response:**
````    
{
    "code": 200,
    "status": 1,
    "message": "setting updated successfully... ",
    "newData": false,
    "data": {
        "userID": "59e09ae96038aa02927d97c6",
        "ageRange": "18-25",
        "pluseUser":"false",
        "showMe":"both",
        "distance": "500km",
        "notificationNewMatches": "true",
        "notificationMessages": "true",
        "showMymobile": "false",
        "showMylocation": "true",
        "showMyage": "true"
    }
}
````

### 4. Get Settings
Send `GET` request to `https://tuppledating.herokuapp.com/api/getsettings` 
#### Parameter
* token(String)*

**Example:**
````
curl -X GET \
-H "token:token(String) \
https://tuppledating.herokuapp.com/api/getsettings
````
**Response:**
````    
{
    "code": 200,
    "status": 1,
    "message": "setting data get successfully...",
    "data": {
        "_id": "59e09ae96038aa02927d97c7",
        "userID": "59e09ae96038aa02927d97c6",
        "pluseUser":"false",
        "showMe": "both",
        "ageRange": "18-25",
        "distance": "500km",
        "notificationNewMatches": "true",
        "notificationMessages": "true",
        "showMymobile": "false",
        "showMylocation": "true",
        "showMyage": "true"
    }
}
````

### 5. Upload image
Send `POST` request to `https://tuppledating.herokuapp.com/api/uploadPhoto` 
#### Parameter
* token(String)*
* file(String)* ["/9j/4AAQSkZJRgABAQAAAQABAAD/2wBDAAEBAQEBAQEBAQ..."] Byte64 code of image , image type must be jpg

**Example:**
````
curl -X POST \
-H 'Content-Type: application/x-www-form-urlencoded' \
-H "AUTHORIZATION:  \
https://tuppledating.herokuapp.com/api/uploadPhoto
````
**Response:**
````    
{
    "code": 200,
    "status": 1,
    "message": "image inserted successfully...",
    "data": {
        "userID": "597f18d121745465ca4358a3",
        "img": "https://shaadiswipe.s3.ca-central-1.amazonaws.com/profilePhotos/1501655708_597f18d121745465ca4358a3.jpg",
        "_id": "598172a5aad0c03c197417d9"
    }
}
````

### 6. Delete image
Send `POST` request to `https://tuppledating.herokuapp.com/api/deletePhoto` 
#### Parameter
* token(String)*
* imgId(String)* 

**Example:**
````
curl -X POST \
-H 'Content-Type: application/x-www-form-urlencoded' \
-H "AUTHORIZATION:  \
https://tuppledating.herokuapp.com/api/deletePhoto
````
**Response:**
````    
{
    "code": 200,
    "status": 1,
    "message": "Image deleted successfully..."
}
````

### 7. Search users
Send `GET` request to `https://tuppledating.herokuapp.com/api/search` 
#### Parameter
* token(String)*

**Example:**
````
curl -X GET \
-H "AUTHORIZATION:  \
https://tuppledating.herokuapp.com/api/search
````
**Response:**
````    
{
    "code": 200,
    "status": 1,
    "message": "User data get successfully...",
    "data": [
        {
            "_id": "5982adb9cf35e000110209ef",
            "phone": "1111111111",
            "name": "new",
            "gender": "male",
            "aboutYou": "I m new",
            "language": "Gujarati, Hindi, Kannada, Kashmiri",
            "maritalStatus": "Single",
            "cast": "patel",
            "physicalDisability": "None",
            "education": "Bachelors",
            "educationIn": "Architecture",
            "hobbies": "new",
            "profession": "nee",
            "height": "4' 10\"",
            "sibling": "2",
            "annualIncome": "<1,00,000",
            "smoke": "No",
            "drink": "No",
            "diet": "Veg",
            "familyValues": "Conservative",
            "isUpdated": 1,
            "locationLatitude": "20.647210",
            "locationLongitude": "72.684723",
            "age": 23,
            "dob": "01/16/1994"
        },
        {
            "_id": "5982d043d0fd613cdb076864",
            "facebookUserId": "1575184835866452",
            "name": "Tejas Raiyani",
            "email": "traiyani75@gmail.com",
            "gender": "male",
            "birthday": "01/16/1993",
            "phone": null,
            "age": 24,
            "isUpdated": 1,
            "dob": "01/16/1993",
            "locationLatitude": "21.198368",
            "locationLongitude": "72.852539"
        }
    ]
}
````

### 8. Action image // Like, Unlike or Superlike
Send `POST` request to `https://tuppledating.herokuapp.com/api/action` 
#### Parameter
* token(String)*
* action(Integer)* [0/1/2] 0=like ,1=unlike,2=superlike
* userId(String)* 

**Example:**
````
curl -X POST \
-H 'Content-Type: application/x-www-form-urlencoded' \
-H "AUTHORIZATION:  \
https://tuppledating.herokuapp.com/api/action
````
**Response:**
````    
{
    "code": 200,
    "status": 1,
    "message": "Action perform successfully...",
    "data": {
        "_id": "5982adb9cf35e000110209ef",
        "phone": "1111111111",
        "name": "new",
        "gender": "male",
        "aboutYou": "I m new",
        "language": "Gujarati, Hindi, Kannada, Kashmiri",
        "maritalStatus": "Single",
        "cast": "patel",
        "physicalDisability": "None",
        "education": "Bachelors",
        "educationIn": "Architecture",
        "hobbies": "new",
        "profession": "nee",
        "height": "4' 10\"",
        "sibling": "2",
        "annualIncome": "<1,00,000",
        "smoke": "No",
        "drink": "No",
        "diet": "Veg",
        "familyValues": "Conservative",
        "isUpdated": 1,
        "locationLatitude": "20.647210",
        "locationLongitude": "72.684723",
        "age": 23,
        "dob": "16/01/1994",
        "action": {
            "like": [
                "5982aa03cf35e000110209eb",
                "5982d283f3c982001126b003"
            ],
            "unlike": [],
            "superlike": [
                "5982c867da7d6237671b30e2",
                "5982d043d0fd613cdb076864"
            ]
        }
    }
}
````

### 9. Create Report
Send `POST` request to `https://tuppledating.herokuapp.com/api/createreport` 
#### Parameter
* receiver(String)* // Report to userId
* reason(String)* // reason text 

**Example:**
````
curl -X POST \
-H 'Content-Type: application/x-www-form-urlencoded' \
-H 'token:token'\
-H "AUTHORIZATION:  \
https://tuppledating.herokuapp.com/api/createreport
````
**Response:**
````    
{
    "code": 200,
    "status": 1,
    "message": "Report created successfully..."
}
````
### 10. Unmatch Connection
Send `POST` request to `https://tuppledating.herokuapp.com/api/unmatch` 
#### Parameter
* connectionId(String)* // Connection id 

**Example:**
````
curl -X POST \
-H 'Content-Type: application/x-www-form-urlencoded' \
-H 'token:token'\
-H "AUTHORIZATION:  \
https://tuppledating.herokuapp.com/api/unmatch
````
**Response:**
````    
{
    "code": 200,
    "status": 1,
    "message": "Connection unmatch successfully..."
}
````

### 11. Block user
Send `POST` request to `https://tuppledating.herokuapp.com/api/block` 
#### Parameter
* userId(String)* 

**Example:**
````
curl -X POST \
-H 'Content-Type: application/x-www-form-urlencoded' \
-H 'token:token'\
-H "AUTHORIZATION:  \
https://tuppledating.herokuapp.com/api/block
````
**Response:**
````    
{
    "code": 200,
    "status": 1,
    "message": "User block successfully..."
}
````



### 12.Delete user
Send `POST` request to `https://tuppledating.herokuapp.com/api/deleteUser` 
#### Parameter

**Example:**
````
curl -X POST \
-H 'Content-Type: application/x-www-form-urlencoded' \
-H 'token:token'\
-H "AUTHORIZATION:  \
https://tuppledating.herokuapp.com/api/deleteUser
````
**Response:**
````    
{
    "code": 200,
    "status": 1,
    "message": "User deleted successfully..."
}
````


### 13.Whos like me
Send `POST` request to `https://tuppledating.herokuapp.com/api/whoslikeme` 
#### Parameter

**Example:**
````
curl -X POST \
-H 'Content-Type: application/x-www-form-urlencoded' \
-H 'token:token'\
-H "AUTHORIZATION:  \
https://tuppledating.herokuapp.com/api/whoslikeme
````
**Response:**
````    
{
    "code": 200,
    "status": 1,
    "message": "User found successfully",
    "data": [
        {
            "_id": "59e0abe1c26540001289206d",
            "facebookUserId": "1475397992513916",
            "name": "Nihal Desai",
            "email": "nihalde22@gmail.com",
            "gender": "male",
            "phone": "",
            ....
````
