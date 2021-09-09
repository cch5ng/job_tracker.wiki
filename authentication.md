## Purpose

* Primary authentication using Google account

* Alternative authentication using email/password

------

## Setup steps

### Auth0

1 create new tenant with prod label


2 create new application on that tenant


3 update required configs on the application (get fields probably for Application URIs)


looks like the server env var, `AUTH0_DOMAIN` and client env var, `REACT_APP_AUTH0_DOMAIN` are actually defined on the Google side, as `Authorized JavaScript origins`



### Google Dev Console

1 set up new application


2 enable authentication


------

## Auth0

### Client integration

* https://auth0.com/docs/quickstart/spa/react

* https://auth0.com/docs/quickstart/spa/react/02-calling-an-api

* https://auth0.com/docs/connections/social/google

* https://marketplace.auth0.com/integrations/google-social-connection

### Server integration

* https://auth0.com/docs/quickstart/backend/nodejs


## Google

https://support.google.com/googleapi/answer/6158849
