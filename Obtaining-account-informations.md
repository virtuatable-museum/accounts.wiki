# Obtaining account informations

## Description

__Verb :__ GET  
__Path :__ `/accounts/<id>` where `<id>` is the unique identifier of the account you want to get the informations from.

## Nominal case

__Status :__ 200
__Body :__
```
{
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
Where `username`, `lastname`, `firstname`, `email` and `birthdate` are correspond to the username, last name, first name, e-mail address and birth date of the account ; and `rights` is an array of strings representing the rights the account has.

## Errors

### Not Found (404) errors

#### Account ID not found

__Status :__ 404  
__Body :__ `{"message": "account_not_found"}`  
__Meaning :__ You provided a unique identifier as route parameter that does not belong to any account in the database.  
__Solution :__ Check the spelling of the account identifier you gave as route parameter.