## _Below are the detailed steps for testing the following :_

### 1.  A user related to another user:
* Steps to send message to  user
  * Login as a buyer using username: alice and password: alice.
  * After successful login, you will land on buyer’s home page where you will find a search box to search for books using its title or ISBN-13. Let’s search a book by its title: da vinci code. Click on `Buy Book` button.
  * You will find a list of books with title ‘da vinci code’ if it is available for sale. Click on the `title` of the book.
  * You can see a detailed description of the book with a list of sellers at the bottom of the page. Click on the `username` of the seller with whom you want to contact.
  * You will find the profile of the seller with a message box at the botton to start a conversation with the seller.
  * Compose your message with subject and body and click on `Send Message` button.
  * You can view the message by clicking on `Go to inbox folder` that will be shown after the message is sent or by directly going to the `Inbox` tab on the navigation bar at the top.
  * You can now add message to this conversation or you can start a completely new conversation by going to seller's profile page as stated above.
***




1. _A user searches for list of domain objects that match a criteria_:

1. _A user views details of a particular domain object listed in the search results_:

4. _A user views all domain objects related to the user_:

5. _A user views all other users related to the user_:

6. _A user related to a domain object_:

7. _A domain object related to another domain object_:
8. _An admin creates a user_:
 * Login as admin, using the username: admin and password: admin.![Admin Screen](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/AdminLoginScreen.png)
* After login click on Add User link in the extreme right corner. ![Add User Button](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/AddUserButton.png)
* You'll be redirected to a form for adding the user, (form has basic validations) after filling the form just click on Add User Button on the screen and the user is created.![Add User Form](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/AddUserForm.png)
* The new user can be seen by going on search user and by either searching the user by firstname/username or by viewing all users.![Search User Screen](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/SearchUserScreen.png)
9. _An admin lists all users_:
 * Login as admin, using the username: admin and password: admin.![Admin Screen](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/AdminLoginScreen.png)
* After login click on Search User Link.![Search User Tab](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/SearchUser.png)
* Now you can either search user (Search User) or view all the users (View All Users).![Search Screen Options to View User](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/SearchUserScreen.png)
* For searching user by their first name or user name:
   - Write the username / first name in the search box and  click on Search User to view the user with the given username/ first name.![Search User Alice](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/SearchUserAlice.png)![Results of search](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/searchUserAliceResult.png)
* For viewing all the users, simply click on View All Users to populate the list of all users (except the logged in admin).![View All Users](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/ViewAllUserButton.png)![View All User Results](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/ViewAllUsersResult.png)
10. _An admin edits/updates a particular user_:
* Follow above mentioned steps to listing the user(s). ![View All User Results](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/ViewAllUsersResult.png)
* Once the user(s) are listed, the following edits/updates can be made by the admin for a particular user. 
   - User Profile : Information that can be updated are either of the following : 
     + Profile Picture, First Name, Last Name, Email, Phone Number, Primary Address.![Edit Profile Link](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/EditProfile.png)![Profile Edit Button](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/ProfileScreen_EditButton.png)![Edit Profile Form](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/EditProfileForm.png)
   - User Password![Change Password Button](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/ProfileScreen_ChangePasswordButton.png)![Change password form](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/ChangePasswordForm.png)
   - Remove or update quantity of a book in cart/wishlist.
     + For Cart: 
![Cart Link](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/EditCart.png)![Alice's Cart](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/Alice'sCart.png)![Update Book Quantity](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/Alice'sCartQuantityUpdate.png)![After Update Cart](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/UpdatedAlice'sCartResult.png)
    + For Wishlist : 
![Wishlist](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/EditWishList.png)![Charlie's Wishlist](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/Charlie'sWishList.png)
   - Enable/disable user account.![Enable/Disable User](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/EnableDisable.png)
11. _An admin removes a user_:
* Follow above mentioned steps to listing the user(s). ![View All User Results](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/ViewAllUsersResult.png)
* Once the user(s) are listed, only the inactive users can be deleted. 
   - Trying to delete active user Charlie : 
![Delete user](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/DeleteUserQuestion.png)![Active User](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/ActiveUser.png)
   - Trying to delete inactive user Alice : 
![Delete user](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/DeleteUserQuestion.png)![Inactive User](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/InactiveUser.png)