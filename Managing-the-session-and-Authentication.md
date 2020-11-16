## Checking the session status

Do a GET request to `/v2/session`.  
In case of session expired or user not authenticated the response will look like this:  
```json
{
  "exception": "WEEEOpen\\Tarallo\\HTTP\\AuthenticationException",
  "message": "Not authenticated or session expired"
}
```
If the session is valid the response will look like this:  
```json
{
  "username": "John.Doe",
  "cn": "John Doe",
  "level": 0
}
```

Response codes:  
`200` - The user is authenticated (valid session)  
`401` - The user is not authenticated or session has expired  
## Authentication
For authenticating yourself, you need to put in the Header of the request the Key "Authentication"  
and in the value the Authorization Token obtained from TARALLO