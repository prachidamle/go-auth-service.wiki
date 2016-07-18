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
* Refactor this auth system to a separate microservice 
* Each auth provider should be a Catalog entry - this launches the service instance for that provider
* Cattle will orchestrate the "enable"/"disable" the auth control

### go service design:

* go service will be stateless, no db 
* The service will be started with 'provider' and 'config-file' start parameters. 
* The 'provider' parameter tells the service which auth provider is being instantiated. 
* The 'config-file' option will provide a path to a file that provides the configuration needed to connect to the backend provider.

* go service will expose following APIs:
/token
/reload
/identities

### About /token 
* This API will authenticate the user against the auth provider and generate a JWT token
* The JWT token will contain the list of identities (group ids and user id) that the user is associated with. It will also have a refresh_token which is needed to refresh the JWT token by connecting to the provider later on
* Cattle will set a "expiry" date on the token and when it expires, will call /token again to refresh the token.

### About /reload
* This will re-read the config file and refresh the configuration needed to connect to the backend

### About /identities
* This will stay as-is and provide the list of identities a user account is associated with
* It will also support the 'name' filter to search for specific user/group

### Catalog templates and misc
* Each auth provider will be packaged into a catalog template and any config data the admin needs to enter will be added as the 'questions' to the catalog template
* This will launch the provider as a microservice running in the system stack
* If the service happens to die then on relaunch, it will start back with loading the config file. Cattle needs to provide the config data that admin had entered.

### Backward Compatibility
* The existing /*config APIs will be deprecated most likely
* Also, the config data stored in "settings" will be deprecated

### Things still unknown
* The process to launch the auth provider template and providing config data (domain/user/pass/redirect url etc)
* How will cattle pass this config data back on service restart
* What will be the steps to enable/disable "auth control" in UI



  