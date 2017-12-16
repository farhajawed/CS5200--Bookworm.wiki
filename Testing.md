## _Below are the detailed steps for testing the following :_

### 1.  A user related to another user:
* Steps to send message to  a Seller or Prime member
  * Login as a buyer using username: alice and password: alice.
![Buyer Login](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/Login-Buyer.PNG)
  * After successful login, you will be on buyer’s home page where you will find a search box to search for books using title or ISBN-13. Let’s search a book by its title: Da vinci code. Click on `Buy Books` button.
![Search Book](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/search-book.PNG)
  * You will find a list of books with title ‘Da vinci code’ if it is available to buy. Click on the `title` of the book.
![Search Result](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/search-result.PNG)
  * You will see a detailed description of the book with a list of sellers at the bottom of the page. Click on the `username` of the seller with whom you want to contact.
![](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/single-book.PNG)
  * You will find the profile of the seller with a message box at the botton to start a conversation with the seller.
![Buyer Profile](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/buyer-profile.PNG)
  * Compose your message with subject and body and click on `Send Message` button.
  * You will view the message by clicking on `Go to inbox folder` that will be shown after the message is sent or by directly clicking on `Inbox` tab on the navigation bar at the top of the page.
![Inbox](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/inbox.PNG)
  * You can now add message to this conversation or you can start a completely new conversation by going to seller's profile page as stated above.
![View Conversation](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/view-conversation.PNG)
* Now, Charlie can view this conversation in his inbox folder when he logs in using username: charlie and password: charlie
![Seller message](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/Seller-Message.PNG)
***

### 2. _A user searches for list of domain objects that match a criteria_:
* Steps to search books by title or ISBN-13
  * On home page, you will find a search box to search for books using its title or ISBN-13. 
![search book](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/search-book-anonymous.PNG)
  * Click on `Buy Books` button. You will see a list of books matching the title or ISBN-13 you provided.
![Search book](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/search-result-anonymous.PNG)
  * You can also search books by author or category on `Search Books` tab on navigation bar at top. 
![](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/browse-book.PNG)
* Steps to search books by ISBN-13 for book advertisement(Applicable to Seller, Prime and Admin)
  * Login as a seller using username: bob and password: bob.
  * On home page, you will find a search box to search for books by ISBN-13. Lets search by ISBN-13: `9788120350410`. The  book will be retrieved from googlebook api if available. Click on `Sell Book` button.
![](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/search-book-sell.PNG) 
  * You can view details of the book you want to sell.
  ![](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/sell-book-details.PNG)
***  

### 3. _A user views details of a particular domain object listed in the search results_:
* Steps to view book details
  * Login as a buyer using username: alice and password: alice.
  * Search for a book by it's title or ISBN-13.
  * A list of books matching the search input will be shown.
  * Clicking on the title of the book will show all the details of the book including author, publisher, reviews, and marketplace
 ![Domain details](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/domain-details.PNG)

***
### 4. _A user views all domain objects related to the user_:
* Steps to view inbox messages
   * Login as a buyer(username: alice, password: alice), seller(usename: bob, password: bob), prime(username: charlie, password: charlie) or admin(username: admin, password: admin).
   * Click on `Inbox` on navigation bar on top. A list of conversation of the user will be shown.
![Inbox](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/inbox.PNG)
   * Click on any conversation. All the messages of that conversation will be displayed.
![View Conversation](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/view-conversation.PNG)
* Steps to view wishlist
   * Login as a buyer using username: alice and password: alice.
   * Click on `My Wishlist` on navigation bar on top. alice's wishlist will be shown.
![wishlist](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/wishlist.PNG)
* Steps to view cart details
   * Login as a buyer using username: alice and password: alice.
   * Click on `My Cart` on navigation bar on top. alice's cart details will be shown.
![cart details](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/cart-detail2.PNG)
* Steps to view books advertised for sale
  * Login as a seller using username: bob and password: bob.
  * Click on `My Advertised Books` on navigation bar on top. bob's advertised books will be shown. It has the option to `update` or `delete` books.
![advertised book](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/advertised-books.PNG)
***
### 5. _A user views all other users related to the user_:
* Steps to view book reviewers and sellers by a buyer/prime 
  * Login as a buyer using username: alice and password: alice.
  * Search for a book by it's title or ISBN-13.
  * A list of books matching the search input will be shown.
  * Clicking on the title of the book will show all the details of the book including reviewers and sellers.
![reviwer/seller](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/review-seller.PNG)
  * If you click on the username of a reviewer, you will be redirected to reviewer's profile page.
  * If you click on the username of a seller, you will be redirected to seller's profile page. Clicking on `All Books Sold` on seller's profile will show all the books sold by a seller.
***
### 6. _A user related to a domain object_:
* Steps to buy a book
  * Login as a buyer(username: alice and password: alice) or prime member(username: charlie and password: charlie)
  * Search for a book by it's title or ISBN-13.
  * Click on the title of the book you want to buy.
  * Choose the seller from whom you want to buy the book and click on `Add to Cart` button.
![buy-book](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/buy-book1.PNG)
  * You will see the books with it's price and quantity. If you are a prime member, you will see a 5% discounted amount.
![buy-book](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/buy-book2.PNG)
  * You can update the quantity of book by inserting a new quantity and clicking on `Update Quantity` button. 
  * In order to continue shopping, click on `Continue Shopping` button.
  * Click on `Cart` on navigation bar. You will see all the books added to cart.
  * To finish shopping, click on `Make Payment` button.
![buy-book](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/buy-book3.PNG)
  * Insert or edit your details and click on `Pay and Place Order`.
![buy-book](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/buy-book4.PNG)
  * To view your order history, click on `Profile` from navigation bar. Then click on `View Order History` which is the rightmost button at the bottom of profile page.
![buy-book](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/buy-book5.PNG)
  * You can now view your order history.
![buy-book](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/buy-book6.PNG)
* Steps to sell a book
  * Login as a seller using username: bob and password: bob.
  * You will find a search box to find and sale a book by its ISBN-13 on home page. Alternately, you can also click on  `Sell Books` tab on navigation bar.
  * Lets search a book book by ISBN-13: 9788120350410 and click on `Sell Book`. You will find all the details of the book you searched if available on googlebook api. Click on `Want to sell?` button at the bottom of the page.
![](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/sell-book.PNG) 
  * Add price, quantity and condition of the book and click on `Sell`. Your book will be available for sale.
![sell](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/sell-book2.PNG)
  * If you now click on `My Advertised Books`, we will find the book that you just advertised.
![sell](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/sell-book3.PNG)
  * To view your sales history, click on `Profile` from navigation bar. Then click on `View Sales History` which is the rightmost button at the bottom of profile page.
![sell-book](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/sell-book4.PNG)
   * You can now view your sales history.
![sell-book](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/sell-book5.PNG)
***
### 7. _A domain object related to another domain object_:
* Steps to add books to cart
  * Login as a buyer(username: alice and password: alice) or prime member(username: charlie and password: charlie)
  * Search for a book by it's title or ISBN-13. Click on `Buy Books` button. You will see a list of books if available.
  * Click on the title of the book.
  * Choose the seller from whom you want to buy the book.
  * Click on `Add to Cart` button. Your book will be added to cart.
* Steps to add books to wishlist
  * Login as a buyer(username: alice and password: alice) or prime member(username: charlie and password: charlie)
  * Search for a book by it's title or ISBN-13 and click on `Buy Books`.
  * Click on the title of the book from search result.
  * Click on `Wishlist` shown with each seller. Your book will be added to wishlist.
***
### 8. _An admin creates a user_:
 * Login as admin, using the username: admin and password: admin.![Admin Screen](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/AdminLoginScreen.png)
* After login click on Add User link in the extreme right corner. ![Add User Button](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/AddUserButton.png)
* You'll be redirected to a form for adding the user, (form has basic validations) after filling the form just click on `Add User` Button on the screen and the user is created.![Add User Form](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/AddUserForm.png)
* The new user can be seen by going on `search user` and by either searching the user by firstname/username or by viewing all users.![Search User Screen](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/SearchUserScreen.png)
***
### 9. _An admin lists all users_:
 * Login as admin, using the username: admin and password: admin.![Admin Screen](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/AdminLoginScreen.png)
* After login click on Search User Link.![Search User Tab](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/SearchUser.png)
* Now you can either search user (`Search User`) or view all the users (`View All Users`).![Search Screen Options to View User](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/SearchUserScreen.png)
* For searching user by their first name or user name:
   - Write the username / first name in the search box and  click on Search User to view the user with the given username/ first name.![Search User Alice](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/SearchUserAlice.png)![Results of search](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/searchUserAliceResult.png)
* For viewing all the users, simply click on `View All Users` to populate the list of all users (except the logged in admin).![View All Users](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/ViewAllUserButton.png)![View All User Results](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/ViewAllUsersResult.png)
***
### 10. _An admin edits/updates a particular user_:
* Follow above mentioned steps to listing the user(s). ![View All User Results](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/ViewAllUsersResult.png)
* Once the user(s) are listed, the following edits/updates can be made by the admin for a particular user. 
   - `User Profile` : Information that can be updated are either of the following : 
     + Profile Picture, First Name, Last Name, Email, Phone Number, Primary Address.![Edit Profile Link](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/EditProfile.png)![Profile Edit Button](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/ProfileScreen_EditButton.png)![Edit Profile Form](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/EditProfileForm.png)
   - `User Password` ![Change Password Button](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/ProfileScreen_ChangePasswordButton.png)![Change password form](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/ChangePasswordForm.png)
   - Remove or update quantity of a book in cart/wishlist.
     + For `Cart`: 
![Cart Link](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/EditCart.png)![Alice's Cart](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/Alice'sCart.png)![Update Book Quantity](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/Alice'sCartQuantityUpdate.png)![After Update Cart](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/UpdatedAlice'sCartResult.png)
    + For `Wishlist` : 
![Wishlist](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/EditWishList.png)![Charlie's Wishlist](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/Charlie'sWishList.png)
   - Enable/disable user account.![Enable/Disable User](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/EnableDisable.png)
***
### 11. _An admin removes a user_:
* Follow above mentioned steps to listing the user(s). ![View All User Results](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/ViewAllUsersResult.png)
* Once the user(s) are listed, only the inactive users can be deleted. 
   - Trying to delete active user Charlie : 
![Delete user](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/DeleteUserQuestion.png)![Active User](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/ActiveUser.png)
   - Trying to delete inactive user Alice : 
![Delete user](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/DeleteUserQuestion.png)![Inactive User](https://github.com/farha-neu/cs5200-fall-2017-project-bookstore/blob/master/Images/InactiveUser.png)
***
