## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBarContainer`
    + (main component goes here)

The following routes, defined in `App`, will render components after the `NavBarContainer`.

+ exact `/`
  + `SignupContainer`
    + `SignupForm`
    + Only rendered if there is no currentUser signed in
  + `SidebarContainer`
    + `Sidebar`
    + Rendered when there is a currentUser signed in
  + `PostFormContainer
    + `PostForm`
    + Rendered when there is a currentUser signed in
  + `PostIndexContainer`
    + `PostIndexItem`
    + Rendered when there is a currentUser signed in
+ `/users/:userId`
  + `ProfileContainer`
    + `FriendsContainer`
    + `PostFormContainer`
      + `PostForm`
    + `PostIndexContainer`
      + `PostIndexItem`
  + ProtectedRoute
+ `/posts/:postId`
  + `PostShowComponent`
