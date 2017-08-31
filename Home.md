
# # # Welcome to the In Class -01  API Development wiki!


**Group-5**
 Nitin
 Sunand
 Ushaswini

 Microsoft - ASP.NET Identity Framework is used to manage user logins and details.
 Web API and Database are hosted in Microsoft Azure.

> Link for demo of API using ASP.NET web application - (apidevelopment-inclass01.azurewebsites.net)
 

## **Tables used:**

* AspNetUsers - Default table to store login information 
* UserDetails - Table to store personalized user info like- Name, Age, Weight and Address

## API Design
### Login
* Route : /Token
* When user tries to login, if it's a successful attempt, sends a token with key "access-token" in response.

### Register
* Route: api/Account/Register
* When first time user tries to register, user should provide email, name, age, weight, address, password and confirm password as inputs.
* API creates an ApplicationUser(which is customized version of identity user) and which is then saved to Database - Entity framework is used here

### UserInfo
* Route: api/Account/UserInfo
* User needs to have a valid token for requesting this api. Otherwise Unauthorized exception is thrown.
* Token must be included in headers - Authorization of request.

### Logout
* Route: api/Account/Logout
* When user tries to logout, api uses Signout of Authorization.

### UpdateProfile
* Route: api/Account/UpdateProfile
* Email provided by user is used as username which cannot be edited.
* User can edit his details like Name, Age, Number and Address. If requested parameters are invalid, Api returns BadRequest message. Api finds user with id and tries to update database. Returns Http Ok if successful or sends Error result.

### ChangePassword
* Route: api/Account/ChangePassword
* User must provide current password, new password and confirm new password to change password. Api identifies the user and changes password. Returns Http Ok if successful or sends Error result.


Assuming user would provide valid data for fields and not providing any data restrictions.

### Test Data
* User Name : itcs6010@gmail.com
* Password : Advmad@6010
* Name : ITCS-6010
* Age : 1
* Weight : 1
* Address : UNC Charlotte

> You can refer  demo video in this repository to understand the features of this API

