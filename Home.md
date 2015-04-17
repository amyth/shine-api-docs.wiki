Shine API's
===========

1. Authentication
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
    "description": {
        "access_token": "wPGnEy9k0LUQbQJQ2tFSoNmBWjuBljutPSTrrV7zQv0::36vQ5rNfHD0VQS0wOskc8J97HzZFnAHex5FDVwbrafI::Nx4O2KqaWTxVohB44YaWz3HjFChtNf2kM7kYvel5y3k",
        "expires_on": "2015-04-24T08:37:19.165Z"
    }
}
```

###### QUICK NOTES ######

1. *It's always a good practice to register a new client, if you've released a new version of your client app to get a new client API key and client API Secret.*
2. *The `access_token` that you receive **will expire after 7 days** starting from the time you receive it. Make sure to refresh the token*