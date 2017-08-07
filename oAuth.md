[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## Background
* is an open standard for token-based auth
* first created in 2007
* created by some guy from twitter because there were no standards for api access delegation

## How is it used?
* acts as an intermediary between apps
* allows one app to share restricted resources on user data without sharing user login/passwords
* user is redirected to third party, like google or facebook
* user authenticates there, 
* facebook and google then gives your application a token you can use to get user data like name, etc


## Tips/Gotchas
* susceptible to phising attacks by emulating a third party login to gain user login/passwords 
