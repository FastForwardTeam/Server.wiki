<div align="center">
<img src="https://avatars.githubusercontent.com/u/88992224?s=200&v=4" width="128" />
<h1> FastForward </h1>
<p> Don't waste your time with compliance. FastForward automatically skips annoying link shorteners. </p>



[<img src="https://img.shields.io/github/actions/workflow/status/fastforwardteam/fastforward/main.yml?branch=main&label=Builds&style=for-the-badge" />](https://github.com/FastForwardTeam/FastForward/blob/main/.github/workflows/main.yml)
<a href="https://discord.gg/RSAf7b5njt" target="_blank"> <img alt="Discord" src="https://img.shields.io/discord/876622516607656006?label=Our%20Discord&logo=discord&style=for-the-badge"> </a>
<br> <br>
<a href="https://github.com/FastForwardTeam/FastForward#why-is-fastforward-no-longer-on-the-chrome-web-store"><img src="https://user-images.githubusercontent.com/585534/107280622-91a8ea80-6a26-11eb-8d07-77c548b28665.png" alt="Get FastForward on Chromium based browsers" width="126px"></a>
<a href="https://microsoftedge.microsoft.com/addons/detail/fastforward/ldcclmkclhomnpcnccgbgleikchbnecl"><img src="https://user-images.githubusercontent.com/585534/107280673-a5ece780-6a26-11eb-9cc7-9fa9f9f81180.png" alt="Get FastForward on Microsoft Edge" width="126px"></a>
<a href="https://addons.mozilla.org/firefox/addon/fastforwardteam/"><img src="https://user-images.githubusercontent.com/585534/107280546-7b9b2a00-6a26-11eb-8f9f-f95932f4bfec.png" alt="Get FastForward for Firefox" width="126px"></a> 
</div>

****

## Fastforward Server Administration

### Sign up
To create an admin account, access the server database and add a row in the admin_creds table with the username and password. The password should be [hashed with bcrypt, cost 10](https://gchq.github.io/CyberChef/#recipe=Bcrypt(10))

```INSERT INTO admin_creds (username, password) VALUES ('thebestadmin', '$2a$10$NBOuKT9ru6N9SVn8Obtud.IRHpon3YKEVVrvjSBzzYDoreq2azU.q')```


<br><br><br>

****
## Change Password
To change your password, send a `JSON` **POST** request with the `username`, `oldpassword` and `newpassword` keys to `crowd.fastforward.team/admin/api/changepassword`

ℹ️ Changing a user's password will resest their refresh token

### Example
```
POST crowd.fastforward.team/admin/api/changepassword

{
    "username": "thebestadmin",
    "oldpassword": "agoodpassword",
    "newpassword": "areallygoodpassword"
}
```
### Responses
| Status Code | Response | Meaning                                                                     |
|-------------|----------|-----------------------------------------------------------------------------|
| 200         | empty    | Password was changed successfully                                           |
| 201         | empty    | Username was not found or old password did not match - password not updated |
<br><br><br>
****
## Getting refresh tokens
To reduce the amount of database lookups the server uses refresh and access tokens. An access token is valid for only 15 minutes and is verified quickly, without a db lookup. However, to generate an access token a refresh token needs to be verified which does need a db lookup. This way only one lookup every 15 minutes is needed for each user.

To change your password send a `JSON` **POST** request with the username and password keys to `crowd.fastforward.team/admin/api/newreftoken` The server will send a `JSON` response with a `reftoken` key


⚠️ Only one refresh token per user can be generated, if a new one is generated the old one becomes invalid.

### Example
Request:
```
POST crowd.fastforward.team/admin/api/newreftoken`

{
    "username": "thebestadmin",
    "password": "areallygoodpassword"
}
```
Response:
```
{
  "reftoken": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJhdWQiOiJ0aGViZXN0YWRtaW4iLCJleHAiOjEwMDMwOTA0OTksImp0aSI6ImQzZjY4ODZkLTcwNmUtNGFhMC05MTZiLWM5ODVjODZhNWFkOSIsInN1YiI6InJlZl90b2tlbiJ9.vSpqFOeHTi7F4rIC9l-D-vxicZOetHvUqa1xJtQMn2OGhz_HlLuIuhsg4rYspAVrhYU-xTlcequW35VjdzR0gKO8OIaGA3CVpCg6PlYqRMXOakbVIdES35xMIGHgHp-_XVGXyZ34htkI5yAp6MI3p1E6oCD-wRdvxq9eRT0u9PjvF1CBw9YsWkUlR_5VS-AyeF8asvEqzwiq9ZRljYKbyEzbqJn-vcb1S7SU4PqSpKgxL9DriL2oC0QqO3N56Lx8gLXszbiSngveBlREzM5XczF8Ii6ap8JjfRwLjXVGmap2fgYzuJEoExIV7G7dIJkU83j3XVt7DEzus5eA6mIMEA"
}

```
### Responses
| Status Code | Response         | Meaning                                          |
|-------------|------------------|--------------------------------------------------|
| 200         | application/json | Success                                          |
| 201         | empty            | Username was not found or password did not match |

<br><br><br>
****
## Getting access tokens
To change your access token, send a `JSON` **POST** request with a reftoken key to `crowd.fastforward.team/admin/api/newacctoken` The server will send a JSON response with an acctoken key

ℹ️ Access tokens are valid for only 15 minute remember to generate and use new ones often

### Examples
Generating an access token:
```
POST crowd.fastforward.team/admin/api/newacctoken

{
  "reftoken": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJhdWQiOiJ0aGViZXN0YWRtaW4iLCJleHAiOjEwMDMwOTA0OTksImp0aSI6ImQzZjY4ODZkLTcwNmUtNGFhMC05MTZiLWM5ODVjODZhNWFkOSIsInN1YiI6InJlZl90b2tlbiJ9.vSpqFOeHTi7F4rIC9l-D-vxicZOetHvUqa1xJtQMn2OGhz_HlLuIuhsg4rYspAVrhYU-xTlcequW35VjdzR0gKO8OIaGA3CVpCg6PlYqRMXOakbVIdES35xMIGHgHp-_XVGXyZ34htkI5yAp6MI3p1E6oCD-wRdvxq9eRT0u9PjvF1CBw9YsWkUlR_5VS-AyeF8asvEqzwiq9ZRljYKbyEzbqJn-vcb1S7SU4PqSpKgxL9DriL2oC0QqO3N56Lx8gLXszbiSngveBlREzM5XczF8Ii6ap8JjfRwLjXVGmap2fgYzuJEoExIV7G7dIJkU83j3XVt7DEzus5eA6mIMEA"
}
```
Response:
```
{
  "acctoken": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJhdWQiOiJ0aGViZXN0YWRtaW4iLCJleHAiOjEwMDc5MDg0MTAsInN1YiI6ImFjY190b2tlbiJ9.X5R3VjrxEAxCNp_wLnQwRrFdq6UszPV-B-IDlVrYOzreSgpi65Hmyzh-J7kBx2RRz0NL2WZFiOv8vkQvNAjZQlstogIhoNvFbK8a8FshkimFf-sUYybh7hTzl3JvCAqwoIQ0Bom_TVHUlw988UCEZJxZZVLXcUWM_L9507g12kH9HGAfcsRvjGKpiMhUfystWoxFhLLvutkZBvWoaQ9NxNr0I8_AS5pyBPAi5h6H0RZMhn3zcULEJkOJ1suwjBnnf8MReOGHGmqKLlYadwxjy6iei98fL5l1n2kQkpQreBVyofRrPsWgYwnCRcmiynqLWJ4FzDKb2ksCMQ_eiQCexw"
}
```
### Responses
| Status Code | Response         | Meaning                          |
|-------------|------------------|----------------------------------|
| 200         | application/json | Token was refreshed successfully |
| 401         | empty            | reftoken is invalid              |
<br><br><br>
****
## Getting reported links
To get reported links send a form-urlencoded POST request with a page parameter and access token as bearer token in the Authorization header to crowd.fastforward.team/admin/api/getreported

This will return up to 20 entries at once. Use the page argument to get another set of 20 entries.

### Examples
Request:
```
> POST /admin/api/getreported

> Content-Type: application/x-www-form-urlencoded

> Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJhdWQiOiJ0aGViZXN0YWRtaW4iLCJleHAiOjE2Mzc5MDk2NjUsInN1YiI6ImFjY190b2tlbiJ9.m2PZ8Lv6KckQEC6lw3g655BgY0z1XcaeqxxGnfuP0YE-h7aU6YUbFyOAjPZedxLLhNzAcDZp806lFBAAiDGiEz79Jz_YYrISDSlb7YiwHSbarSvMZLnBOMkxbcsVAoA45Pqn0u_uHRhyeTr8d7r5dlMASZv8AUnEa_UkjfArOwRrv_hb0boC_AlLP5mL3NyGfHbVAPza7Jc9jyxCf46uvoSsR5X6zi17ROOFYytkfzUeyk6HiJ_nQ6wCfWqbDkh1cdTqsKPcCWB141UtmoNPAfqxhT-zK-MLkGGKFLQJIP0_xMYTVwB-Mya3tIFmm-CQsyPFGsy6H5LGRAsXOcRYew

| page=1
```
Response:
```
[
  {
    "id": 3,
    "domian": "shortlinksite.example",
    "path": "9njv3",
    "destination": "fishylink.example",
    "times_reported": 1,
    "hashed_IP": "64ced7e32efb08f35afccadca888750d23263a5850e62cc8846052bc93ceef7c",
    "votedfordeletion": false,
    "voted_by": ""
  },
  {
    "id": 5,
    "domian": "shortlinksite.example",
    "path": "9mj58",
    "destination": "suslink.example",
    "times_reported": 8,
    "hashed_IP": "61be55a8e2f6b4e172338bddf184d6dbee29c98853e0a0485ecee7f27b9af0b4",
    "votedfordeletion": false,
    "voted_by": ""
  },
  {
    "id": 6,
    "domian": "shortlinksite.example",
    "path": "a8dyu123",
    "destination": "imposterlink.example",
    "times_reported": 1,
    "hashed_IP": "f9cf2e767495e184a9d07523a3cd9f18faf1b4975ed632f9072009a03e1774e8",
    "votedfordeletion": true,
    "voted_by": "thebetteradmin"
  }
]
```
### Responses
| Status Code | Response         | Meaning                                |
|-------------|------------------|----------------------------------------|
| 200         | application/json | Token was refreshed successfully       |
| 401         | empty            | bearer token in auth header is invalid |
<br><br><br>
****
## Vote for deletion
Admins can vote to delete an entry. It takes 2 votes to delete an entry. The server does not prevent an admin from voting twice. For now, only the the first voter is stored in the db (Both voters do show up in logs, though).

To vote send a `JSON` **POST** request with keys for the domain and path with the access token as bearer token in the Authorization header to `crowd.fastforward.team/api/votedelete`
### Examples
Request:
```
{
    "domain": "shortlinksite.example",
    "path": "a8dyu123"
}
```
### Responses
| Status Code | Response | Meaning                                              |
|-------------|----------|------------------------------------------------------|
| 200         | empty    | Successfully voted (entry now has 1 vote)            |
| 402         | empty    | Successfully deleted, the entry already had one vote |
| 422         | empty    | domain and path not found                            |
<br><br><br>
****
## Errors
The FastForward Server API uses the following error codes on all endpoints:
| Error Code | Meaning                                                                             |
|------------|-------------------------------------------------------------------------------------|
| 400        | Bad Request - Your request is invalid or malformed                                  |
| 404        | Not Found - The specified endpoint could not be found                               |
| 500        | Internal Server Error - The server experienced an error. Please inform the admin(s) |
| 503        | Service Unavailable - The server is offline. Please inform the admin(s)             |