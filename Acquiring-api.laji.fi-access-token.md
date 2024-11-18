1. Browse to [api.laji.fi](https://api.laji.fi/explorer/#/APIUser)
2. Scroll down to APIUser and click on it to show the API Endpoints
3. Click on the "POST /api-users" endpoint.
4. Add `{
"email": "TYPE_YOUR_EMAIL_HERE"
}` to the "Value" and press "Try it out!"
5. If succesfully done, the access token will be sent to your provided email address.
6. Insert the provided access token to your .env file in the following format:
`LAJI_ACCESS_TOKEN=YOUR_ACCESS_TOKEN_HERE`
