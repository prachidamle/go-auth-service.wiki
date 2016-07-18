## Goal

The goal of the project is to refactor current Rancher Auth control as a separate go service that is launched from rancher Catalog.

## Existing Auth framework

Details of the current auth framework so as to understand how can the separation be done.

![](https://cloud.githubusercontent.com/assets/1470602/16893309/1bc5b016-4ae9-11e6-8cca-56741691fde8.png)

### Different Auth Providers supported by cattle

* OpenLDAP
* ActiveDirectory
* Github
* Azure ActiveDirectory
* Local Auth

### Current list of cattle APIs related to auth

* /ldapconfig
* /openldapconfig
* /githubconfig
* /azureadconfig
* /localAuthConfig
* /token
* /identities
* /identities?name=
* /v1/settings


### About the /*config APIs

* Each API handles specific auth provider configuration
* POST /*config saves the config in “setting” table
* Thus cattle /v1/settings API lists the auth specific settings
* Each config is treated as an abstract resource in cattle and so has a **provider specific ConfigResourceManager** backing it for every provider, which handles the create/list of config “resource"
* The config fields are defined in json files and the access control to the fields is defined in admin-auth.json

### About the /token API

* The “token” is also an abstract resource and has TokenResourceManager that handles the create/list
* TokenResourceManager delegates the call to **provider specific TokenCreator**
* TokenCreator calls the provider specific IdentityProvider to authenticate the user account with the actual auth source
* After successful authentication the TokenCreateor then creates an encrypted JWT token
* This token is stored in “auth_token” table against the accountId

### About the /identities API

* Every API to cattle is first handled by APIAuthenticator when auth is turned on
* It delegates the call to **provider specific IdentityProvider**
* The IdentityProvider checks if the JWT token is present in the request, or grabs it from the table using the accountId
* If no token is found, IdentityProvider again authenticates the user with the backend and generates new token
* From the JWT token the list of identities of the user are retrieved
* The list of identities then is looked at to figure the project memberships of the user.

### About the /identities?name= API

* Handled by each IdentityProvider, implements a search against the backend to look for a “user by name” and/or “group by name"


## Refactored auth framework

Goal is: 
Refactor this auth system to a separate microservice 
Each auth provider should be a Catalog entry - this launches the service instance for that provider


### Things to remain in cattle for backward compatibility:

* Cattle will expose the /token API, however it delegates the call to the go-service that exposes equivalent API
* Also APIAuthenticator and IdentityManager will call the service to getIdentities(Account)
* Do we keep supporting the auth config exposed in /v1/settings?  If yes, store the config in settings db for the provider that is used after auth is enabled.

### go service components:

* Auth provider specific TokenCreator implementations to handle /token and return the JWT token
* Auth provider specific IdentityProvider implementations to handle /identities?accountId=<> and /identities?name=
* Auth provider specific *config APIs to retrieve/save config
* go service will need a separate db  to store provider config and the auth_token generated for the account

