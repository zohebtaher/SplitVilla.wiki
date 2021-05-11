### Organization for Frontend Components:
* `Root`
  * `App`
     * `NavSidebar`
     * [Main Component]

***
The following routes will be defined in the `App` Component and will render the component as the `[Main Component]`
  * `/`
    * `SplashContent`
  * `/signup`
    * `SignupForm`
  * `/login`
    * `LoginForm`
  * `/home`
     * `BillIndex`
        * `BillIndexItem`
        * `CommentIndex`
           * `CommentIndexItem`
  * `/friends/:id`
     * `FriendIndex`
        * `FriendIndexItem` 
     * `TransactionIndexitem`
        * `BillIndexItem`
  * `/bills/new`
     * `BillForm`