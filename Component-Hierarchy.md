# F00px Component Hierarchy

## General
* `App`
  * `NavBar`
    * `SessionButtonsContainer` + `SessionButtons`
      * State: `session`
  * `MainPage`
  * `Footer`

## Login Modal 
* `MainPage` 
  * `SessionForm`


## Sign Up Modal 
* `MainPage`
  * `NewUserForm` 

## Dashboard 
* `NavBar`
* `MainPage`
  * `PhotoIndexContainer` 
    * `PhotoIndex`
      * `PhotoIndexItem` 
* `Footer` 

## User Profile 
* `NavBar`
* `MainPage`
  * `UserProfileContainer` 
    * State: `session.currentUser[:id]`
    * State: `session.currentUser[:followers]`
    * State: `session.currentUser[:following]`
  * `PhotoIndexContainer`
    * `PhotoIndex`
      * `PhotoIndexItem`
        * State: `photos[:id]`
* `Footer` 

## Photo Upload Page
* `NavBar`
* `MainPage`
  * `PhotoUploadContainer` 
  * `PhotoInformationContainer`
    * `PhotoDescriptionForm`
    * `UploadButtonsContainer`
* `Footer` 

## Following/Followers Page 
* `NavBar`
* `MainPage`
  * `FollowingUsersContainer` 
    * `UserIndex`
      * `UserIndexItem`
  * `FollowerUsersContainer`
    * `UserIndex`
      * `UserIndexItem`
* `Footer` 


 










