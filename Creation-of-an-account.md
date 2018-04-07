# Creation of an account

## Description of the route

__Verb :__ POST  
__Path :__ `/accounts`

### Mandatory parameters

#### Email

__Name :__ `email`,  
__Type :__ String,  
__Constraints :__
- This field MUST have a correct email format.
- This email MUST NOT already exist in the database.

#### Password

__Name :__ `password`,  
__Type :__ String,  
__Constraints :__ none

#### Password confirmation

__Name :__ `password_confirmation`  
__Type :__ String,  
__Constraints :__
- This field MUST be identical to the `password` field.

#### Username

__Name :__ `username`,  
__Type :__ String,  
__Constraints :__
- This username MUST be at least 6 characters long.
- This username MUST NOT already exist in the database.

### Optional parameters

#### Birth date

__Name :__ `birthdate`,  
__Type :__ ISO-8601 Datetime,  
__Constraints :__ none

#### First name

__Name :__ `firstname`,  
__Type :__ String,  
__Constraints :__ none

#### Last name

__Name :__ `lastname`,  
__Type :__ String,  
__Constraints :__ none

## Nominal case

__Status :__ 201  
__Body :__  
```
{
  "message": "created",
  "account": {
    "username": <username>,
    "lastname": <lastname>,
    "firstname": <firstname>,
    "email": <email>,
    "birthdate": <birthdate>,
    "rights": [(<right>)*]
  }
}
```
Where `username`, `lastname`, `firstname`, `email` and `birthdate` are informations you gave to create the account in the first hand ; and `rights` is an array of strings representing the rights the account has.

## Errors

### Bad Request (400) errors

#### Missing parameter error

__Status :__ 400  
__Body :__ `{"message": "missing.<parameter>"}` where `<parameter>` can either be `username`, `password`,  `password_confirmation` or `email`  
__Meaning :__ You have not given a mandatory parameter. See the parameters section for more details about the mandatory parameters.

### Unprocessable entity (422) errors

#### Email already used

__Status :__ 422  
__Body :__ `{"message": "account.email.uniq"}`  
__Meaning :__ The email is already used in our database.  
__Solution :__ Provide another email in the dedicated field.

### Email with a wrong format

__Status :__ 422  
__Body :__ `{"message": "account.email.format"}`  
__Meaning :__ The email is given in a wrong format.  
__Format :__ `/\A[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}\z/`  
__Solution :__ Change the value given in the `email` field for one with the correct format, or contact us if you're giving a valid email address, but not corresponding to the given format.

#### Password confirmation not matching

__Status :__ 422  
__Body :__ `{"message": "account.password.confirmation"}`  
__Meaning :__ The `password_confirmation` field doesn't match the `password` field  
__Solution :__ Provide identical values for the `password` and `password_confirmation` fields

#### Username already used

__Status :__ 422  
__Body :__ `{"message": "account.username.uniq"}`  
__Meaning :__ The username is already used in our database.  
__Solution :__ Provide another username in the dedicated field.

#### Username too short

__Status :__ 422  
__Body :__ `{"message": "account.username.too_short"}`  
__Meaning :__ You gave a username chorter than 6 characters.  
__Solution :__ Provide a longer username in the dedicated field.

#### Username not given