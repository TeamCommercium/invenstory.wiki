#Amazon MWS Configuration Variables
`MWS_ACCESS_KEY_ID`

`MWS_SECRET_KEY`

`MWS_MERCHANT_ID`

`MWS_MARKETPLACE_ID` defaults to "ATVPDKIKX0DER" (US)

##Login With Amazon Configuration Variables
`AUTH_CLIENT_ID`

`AUTH_CLIENT_SECRET`

`AUTH_CALLBACK_URL`

`AUTH_REDIRECT_URL`

##Application Configuration Variables
`NODE_ENV` development (default), staging (for testing), or production

`PORT` Port to listen for HTTP connections, defaults to 8080

`HTTPS_PORT` Port to listen for HTTPS connections, defaults to 8443

`InvenAMZN` Include your Login with Amazon Profile Id when seeding data with `knex seed:run`

`FETCH_SVC_FREQ` How often (in milliseconds) to run the update price data script, which fetches updated price data for up to a batch of 10 ASINs,

`FETCH_PROD_MAX` The minimum amount of time (in milliseconds) which must elapse before the update price data script will fetch new data for a given product.