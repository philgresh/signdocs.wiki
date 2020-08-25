## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (_main component goes here_)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash` (not signed in)
  + `Home`   (signed in)
+ `/signin`
  + `SigninFormContainer`
    + `SessionForm`
+ `/signup`
  + `SignupFormContainer`
    + `SessionForm`
+ `/documents/`
  + `DocsIndexContainer`
    + `DocsIndex`
      + `DocsIndexItem`
+ `/documents/new`
  + `CreateDocContainer`
    + `DocForm`
+ `/documents/:docId`
  + `ShowDocContainer`
    + `DocShow`
+ `/documents/:docId/edit`
  + `EditDocContainer`
    + `DocForm`
+ `/users/`
  + `UsersIndexContainer`
    + `UsersIndex`
      + `UsersIndexItem`
+ `/users/:userId`
  + `UserShowContainer`
    + `UserShow`
+ `/profile`
  + `ProfileContainer`
    + `Profile`
      + `FontFamilySelection`
      + `SigPad`