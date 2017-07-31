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
    "newUser":false,
    "token":"EAAEMsCZB1sRYBAAnkYzJyiVxCXS6ZAdg5jdbsfPMs0M1rnZBKdEZBIQDLTaZAmXdTsXml7SZBQG4FCNBjZAV..."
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

## 2. Edit User Details
Send `POST` request to `/editUser` 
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
    "message": "User details updated successfully"
}
````
