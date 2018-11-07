# T.A.R.A.L.L.O. APIv1

## Introduction
The T.A.R.A.L.L.O. inventory system comes with a fancy API that lets you obtain and update information about the items, add and delete items via HTTP requests.  
The API uses JSON format for gathering requests contents and for giving responses.  

## Index
1. [Managing the session](https://github.com/WEEE-Open/tarallo/wiki#1-managing-the-session)  
1.1 [Checking the session status](https://github.com/WEEE-Open/tarallo/wiki#11-checking-the-session-status)  
1.2 [Login](https://github.com/WEEE-Open/tarallo/wiki#12-login)  
1.3 [Logout](https://github.com/WEEE-Open/tarallo/wiki#13-logout)  
2. [Finding an Item](https://github.com/WEEE-Open/tarallo/wiki#2-finding-an-item)  
2.1 [Using the Item code](https://github.com/WEEE-Open/tarallo/wiki#21-using-the-item-code)  
3. [Adding a new Item](https://github.com/WEEE-Open/tarallo/wiki#3-adding-a-new-item)


## 1. Managing the session
### 1.1 Checking the session status
Do a GET request at `/v1/session`.  
In case of session expired or user not authenticated the response will look like this:  
```json
{
  "status": "error",
  "message": "Not authenticated or session expired",
  "code": "AUTH401",
  "data": {
    "notes": "Try POSTing to /session"
  }
}
```
If the session is valid the response will look like this:  
```json
{
  "status": "success",
  "data": {
    "username": "John Doe"
  }
}
```

Response codes:  
`200` - The user is authenticated (valid session)  
`403` - The user is not authenticated (session expired)  

### 1.2 Login
Do a POST request at `/v1/session`.  
In the request headers place this JSON:  
```json
{
  "username": "John Doe",
  "password": "knockknock"
}
```
In case of successful login, the API will provide you with a cookie  
that you must use to authenticate any further requests.  

Response codes:  
`204` - Login successful  

### 1.3 Logout
Do a DELETE request at `/v1/session`.  
You must use the session cookie to authenticate this request.  

Response codes:  
`204` - Logout successful 
## 2. Finding an Item
### 2.1 Using the Item code
## 3. Adding a new Item