Shine API's (Version 2.0)
===========

1. [Authentication](#authentication)
  - [Client Authentication](#client-authentication)
  - [User Authentication](#user-authentication)


### Authentication ###
----------------------

There are two types of authentication that a client would require to implement in order to access the Shine API's.

#### Client Authentication ####
Client Authentication makes sure and authorizes that requests coming in are from one of the shine's clients. In order to Use client authentication you'll need to get your client registered with shine admin. Once your client is registered with shine admin, you'll be provided with a `Client API Key` and a `Client API Secret`. 

You'll then need to use the provided Api key and secret to get an `access_token`.
 This access_token then should be sent with every request you make in the `Client-Access-Token` header in order to successfully get the API response.
 
###### REQUEST
|||
|---|------|
|**URL**|`https://mapi.shine.com/api/client/access/`|
|**REQUEST METHOD**|This api only allows a `POST` request to be made|
|**PARAMETERS**|`key`(value should be your Client API Key), `secret`(value should be your Client API Secret)|

---------

###### SAMPLE RESPONSE

```
{
    "status": "SUCCESS",
    "access_token": "NRhrESAPx2zIJWUPH/TwRA4ZBWt6Qvjkk7P+on1FVnWZr1IzacAcOj0cQWmAFSjAdYv+5K1aaNh0mWvvgsBs0IJaGwGNmZ1xpR5aDDlwj+sGdPlRXtc7oAjfUQv0dNHnpwWRF7nNG3oPt/8IeRFi76Mdgr72vLqqLHsE95pDlcM=",
    "expires_on": "2015-05-01 17:24:40"
}
```

###### QUICK NOTES ######

1. _It's always a good practice to register a new client, if you've released a new version of your client app to get a new client API key and client API Secret._
2. _The `access_token` that you receive **will expire after 7 days** starting from the time you receive it. Make sure to refresh the token_


#### User Authentication ####
User Authentication makes sure and authorizes that requests coming in are from one of the valid shine users. In order to Use user authentication you'll need to get an access token for your user by having him provide his `email` and `password`. 

You'll need to send the user's `email` and `password` to get an `access_token`.
 This access_token then should be sent with every request you make in the `User-Access-Token` header in order to successfully get the API response for requests that need a user to be authenticated.
 
 ###### REQUEST
|||
|---|------|
|**URL**|`https://mapi.shine.com/api/user/access/`|
|**REQUEST METHOD**|This api only allows a `POST` request to be made|
|**PARAMETERS**|`email`(value should be user's email address), `password`(value should be user's password)|
|**HEADERS**|`Client-Access-Token` (value should be a valid client access_token)|

---------

###### SAMPLE RESPONSE

```
{
    "status": "SUCCESS",
    "access_token": "C1yUOi4Ce3zhyy9YfyAIxCb5C9ReLOAH8eIvF2sOCI0OoGeTecAGXyiUJIBUmz03zLQKVs0TVCgxTBp64NBB4g==",
    "expires_on": "2015-04-25 18:36:52"
}
```

###### QUICK NOTES ######

1. _The user `access_token` that you receive **will expire after 24 hours** starting from the time you receive it. Make sure to refresh the token_