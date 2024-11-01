## /register_external_user

Used to register a player on the server with a player token. Each token is unique and generated upon server startup, the admin can also re-generate the tokens using the ```/regenerate_user_token``` enpoint.\

The endpoints is a POST endpoints where the body needs to have one field like this.
```json
{
    "player_token": "user_token"
}
```
The server will answer with a response body following this structure
```json
{
    "status": true,
    "message": "A message showing details of the request result"
}
```