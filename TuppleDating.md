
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
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6Imt1bWJoYW5pYmhhdmVzaDFAZ21haWwuY29tIiwiaWF0IjoxNTA3ODg2MTQwLCJleHAiOjE1MTA0NzgxNDB9.JtP2jJoFhgo2NjZwfnn48utTxTCpJfPLym8WV8ZHiL0",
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
        "show_me": [
            "female",
            "male"
        ],
        "interest": [
            {
                "name": "Epic Facts",
                "id": "1893257084034216",
                "created_time": "2017-10-06T01:33:48+0000"
            },
            {
                "name": "Central De Desbloqueio Apple",
                "id": "1948305982107260",
                "created_time": "2017-10-04T05:32:02+0000"
            },
            {
                "name": "કિસાન હેલ્પ લાઈન ગુજરાત",
                "id": "605860173137819",
                "created_time": "2017-09-26T12:28:37+0000"
            },
            {
                "name": "Eliseu Fermino",
                "id": "764824390367920",
                "created_time": "2017-09-21T13:51:47+0000"
            },
            {
                "name": "Loom",
                "id": "1592632684368216",
                "created_time": "2017-09-21T13:41:43+0000"
            },
            {
                "name": "CoDesign",
                "id": "703950066375192",
                "created_time": "2017-09-21T03:43:25+0000"
            },
            {
                "name": "Gujarat Pariwar",
                "id": "738144136295680",
                "created_time": "2017-09-17T06:09:26+0000"
            },
            {
                "name": "Nielsen",
                "id": "71760418978",
                "created_time": "2017-09-13T03:52:43+0000"
            },
            {
                "name": "Cisco",
                "id": "10084673031",
                "created_time": "2017-09-13T03:51:36+0000"
            },
            {
                "name": "Carbon Black Inc.",
                "id": "148826431855228",
                "created_time": "2017-09-13T03:45:00+0000"
            },
            {
                "name": "Modern Tribe",
                "id": "218733454812092",
                "created_time": "2017-09-13T03:43:21+0000"
            },
            {
                "name": "eyeo GmbH",
                "id": "464834097051546",
                "created_time": "2017-09-13T03:40:57+0000"
            },
            {
                "name": "Automattic",
                "id": "108458219324470",
                "created_time": "2017-09-13T03:30:11+0000"
            },
            {
                "name": "YOGA by Mitul Lathiya",
                "id": "1840554849490989",
                "created_time": "2017-09-12T16:19:31+0000"
            },
            {
                "name": "Top App Creators",
                "id": "583291148507498",
                "created_time": "2017-09-12T14:03:39+0000"
            },
            {
                "name": "Web designer",
                "id": "329836690773723",
                "created_time": "2017-09-12T04:18:18+0000"
            },
            {
                "name": "I am an It expert, but not Geek",
                "id": "198885603542176",
                "created_time": "2017-09-10T17:16:15+0000"
            },
            {
                "name": "Website Design In India",
                "id": "212078265922105",
                "created_time": "2017-09-07T03:44:54+0000"
            },
            {
                "name": "Anne Filippi Pro",
                "id": "165766643981081",
                "created_time": "2017-09-06T19:52:02+0000"
            },
            {
                "name": "Dream Broker",
                "id": "147119588697117",
                "created_time": "2017-09-04T06:11:43+0000"
            },
            {
                "name": "Iskcon Narasaraopet",
                "id": "118012122256670",
                "created_time": "2017-09-02T06:01:29+0000"
            },
            {
                "name": "ScoopNow",
                "id": "229616320774983",
                "created_time": "2017-08-31T04:18:48+0000"
            },
            {
                "name": "UET's Einsteins",
                "id": "1429268157375956",
                "created_time": "2017-08-30T08:56:21+0000"
            },
            {
                "name": "anwalt.de - Karriere",
                "id": "214395962347153",
                "created_time": "2017-08-28T08:27:21+0000"
            },
            {
                "name": "જલ્સા કરોને જેંતીલાલ Jalsa Karo ne Jentilal",
                "id": "217455371602626",
                "created_time": "2017-08-27T07:34:08+0000"
            }
        ],
        "education": [
            {
                "school": {
                    "id": "454767477887309",
                    "name": "gnandeep"
                },
                "type": "High School",
                "id": "1632005443680283"
            },
            {
                "school": {
                    "id": "139023606115026",
                    "name": "SVS High School"
                },
                "type": "High School",
                "id": "1386153138265516"
            },
            {
                "school": {
                    "id": "1478197995730414",
                    "name": "BCA collage sabargam"
                },
                "type": "College",
                "year": {
                    "id": "105576766163075",
                    "name": "2015"
                },
                "id": "1382799651934198"
            }
        ],
        "isDeleted": false,
        "_id": "59e0843cee2cb76e17d17338"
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
## For Both

### 1. Edit User Details
Send `POST` request to `https://tuppledating.herokuapp.com/api/editUser` 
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
* location(String)
* lastonline(String) [1506318910513]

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
### 3. Settings
Send `POST` request to `https://tuppledating.herokuapp.com/api/settings` 
#### Parameter
* token(String)*
* pluseUser(String)* [true/false]
* showMe(String)* [male/female/both]
* ageRange(String)* [18-25]
* minimumDistance(String)* [250km] 
* maximumDistance(String)* [250km]
* religion(String)*
* maritalStatus(String)*
* language(String)*
* notificationNewMatches(String)* [true/false]
* notificationMessages(String)* [true/false]
* notificationMessagesLikes(String)* [true/false]
* notificationSuperLikes(String)* [true/false]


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
        "_id": "59801501a63e0a1c9a86bb7a",
        "userID": "597f18d121745465ca4358a3",
        "pluseUser": true,
        "showMe": "female",
        "ageRange": "18-25",
        "maximumDistance": "50km",
        "notificationNewMatches": true,
        "notificationMessages": true,
        "notificationMessagesLikes": false,
        "notificationSuperLikes": true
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
