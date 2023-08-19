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
# Querying the Crowd Bypass Server for a URL
To query the crowd bypass server for a url, send an `application/x-www-form-urlencoded` **POST** request with the domain and path to `crowd.fastforward.team/crowd/query_v1`

## Example
To query for "https://shortlinksite.example/9njv3", send the POST request `domain=shortlinksite.example&path=9njv3` to `crowd.fastforward.team/crowd/query_v1`

This will return text/plain response `asitenotrelatedtopiracy.example`

⚠️ Note how the protocol (https://) and the first "/" are not included in the form 

## Responses
The server will return one of the following responses
| Status Code | Response   | Description                                     |
|-------------|------------|-------------------------------------------------|
| 200         | text/plain | The link was found in the database and returned |
| 204         | empty      | The link was not found in the database          |

There is a one in 10 chance that the server will return a `204` when the link is found in the database. This is done to have the target verified occasionally.
## Errors
The FastForward server uses the following error codes:
| Error Code | Meaning                                                                             |
|------------|-------------------------------------------------------------------------------------|
| 400        | Bad Request - Your request is invalid or malformed                                  |
| 404        | Not Found - The specified endpoint could not be found                               |
| 500        | Internal Server Error - The server experienced an error. Please inform the admin(s) |
| 503        | Service Unavailable - The server is offline. Please inform the admin(s)             |

