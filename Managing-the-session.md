## 1. Managing the session
### 1.1 Checking the session status
Do a GET request to `/v1/session`.  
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
`403` - The user is not authenticated or session has expired  

### 1.2 Login
Do a POST request to `/v1/session`.  
In the request headers place this JSON:  
```json
{
  "username": "John Doe",
  "password": "knockknock"
}
```
In case of successful login, the API will provide you with a cookie that you must use to authenticate any further request.  

Response codes:  
`204` - Login successful  
`400` - Wrong username or password  

### 1.3 Logout
Do a DELETE request to `/v1/session`.  
You must use the session cookie to authenticate this request.  

Response codes:  
`204` - Logout successful  
`403` - The user is not authenticated or session has expired  
