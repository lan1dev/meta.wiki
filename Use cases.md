# Use Cases

## #1 Register with email

|||
|---|---|
|Actors| Regular user|
|Pre condition| Regular User is on the Register page|
|Flow of Events| 1. Regular User enters an email and a password<br> 2. Regular User clicks on register<br> 3. System adds the user to the database<br> 4. System informs the users that an activation email has been sent to the Regular User <br> 5. Regular User clicks on the link in the email|
|Alternative Flow|3a. System informs Regular User that an user with the email adress already exists<br>3b. System informs the Regular User that the password isn't secure enough (no special chars etc)<br> 3c. System informs Regular User that the email adress is invalid<br> 5a. Regular User user never clicks on the link, and the activation link becomes invalid after 24hrs|
|Post condition| Regular User is now registered and signed in|

## #2 Register with Google+

|||
|---|---|
|Actors| Regular user|
|Pre condition| Regular User is on the Register page|
|Flow of Events| 1. Regular User clicks on the Google+ button<br> 2. Regular grant access<br> 3. Regular chooses Google+ account to use<br> 4. System is given an Authorization Code from Google+|
|Alternative Flow|3a. Regular User abort the authentication, and System informs Regular User that he did so<br>4a. Something goes wrong with the authentication, system tells the user to try again)|
|Post condition| Regular User is now registered and signed in|

## #3 Register with Facebook

|||
|---|---|
|Actors| Regular user|
|Pre condition| Regular User is on the Register page|
|Flow of Events| 1. Regular User clicks on the Facebook button<br> 2. Regular grant access<br> 3. System is given an Authorization Code from Facebook<br> 4. System asks Regular User if he would like to use the email associated with his Facebook account or change it<br> 5. Regular User choose to use the email adress associated with his Facebook account <br> 6. System send a activation link to the Regular User email<br>7. System informs Regular User that a email has been sent<br> 8. Regular User clicks on the link|
|Alternative Flow|2a. Regular User abort the authentication, and is informed that he did so<br>3a. Something goes wrong with the authentication, system tells the user to try again)<br>5a. Regular User changes his email<br> 8a. Regular User never clicks on the link and it becomes inactive after 24hrs|
|Post condition| Regular User is now registered and signed in|

## #4 Login with Facebook

|||
|---|---|
|Actors| Regular user|
|Pre condition| Regular User is on the Login page|
|Flow of Events| 1. Regular User clicks on the Facebook button<br> 2. Regular user grant access<br> 3. System is given an Authorization Code from Facebook|
|Alternative Flow|2a. Regular User abort the authentication, and is informed that he did so<br>3a. Something goes wrong with the authentication, system tells the user to try again)|
|Post condition| Regular User is now signed in|

## #5 Login with Google+

|||
|---|---|
|Actors| Regular user|
|Pre condition| Regular User is on the Login page|
|Flow of Events| 1. Regular User clicks on the Google+ button<br> 2. Regular user grant access<br> 3. System is given an Authorization Code from Google+|
|Alternative Flow|2a. Regular User abort the authentication, and is informed that he did so<br>3a. Something goes wrong with the authentication, system tells the user to try again)|
|Post condition| Regular User is now signed in|

## #6 Login with Email & Password

|||
|---|---|
|Actors| Regular user|
|Pre condition| Regular User is on the Login page|
|Flow of Events| 1. Regular User enters an email and a password<br> 2. Regular User clicks on login<br> 3. System checks the provided information against the database with success|
|Alternative Flow|3a password is incorrect, System informs Regular user that password or email is incorrect<br> 3b. email is incorrect, System informs Regular user that password or email is incorrect|
|Post condition| Regular User is now signed in|

## #7 Reset Password

|||
|---|---|
|Actors| Regular user|
|Pre condition| Regular User is on the Login page|
|Flow of Events| 1. Regular User clicks on forgot password<br> 2. Regular User enters his email adress and click on reset<br> 3. System sends a reset email to the provided email <br> 4. Regular User clicks on the link in the email <br> 5. Regular Users enters a new password and clicks save<br> 6. System updates the password in the database|
|Alternative Flow|3a. System informs Regular User that a Registered User with provided email does not exist <br> 4a. Regular User never clicks on the link and it becomes inactive after 24hrs<br> 6a. The password is not secure enough and the System informs Regular User about it. <br> 6b. Provided passwords does not match, and System informs Regular User about it |
|Post condition| Password is updated|

## #8 Admin Register/Login with Google+

|||
|---|---|
|Actors| Admin|
|Pre condition|  Admin is on the Admin Register/Login page|
|Flow of Events| 1.  Admin clicks on the Google+ button<br> 2.  Admin chooses Google+ account to use<br> 3. System is given an Authorization Code from Google+|
|Alternative Flow|1a.  Regular user is the first who tries to login as admin, and therefore becomes admin<br>2a.  Admin abort the authentication, and System informs  Admin that he did so<br>3a. Something goes wrong with the authentication, system tells the  Admin to try again)|
|Post condition|  Admin is now registered/login and signed in|

## #9 Admin Register/Login with Facebook

|||
|---|---|
|Actors| Admin, Regular User|
|Pre condition| Admin is on the Admin Login/Register page|
|Flow of Events| 1. Admin clicks on the Facebook button<br> 2. Admin grant access<br> 3. System is given an Authorization Code from Facebook<br> 4. System asks Admin if he would like to use the email associated with his Facebook account or change it<br> 5. Admin choose to use the email adress associated with his Facebook account <br> 6. System send a activation link to the Admins email<br>7. System informs Admin that a email has been sent<br> 8. Admin clicks on the link|
|Alternative Flow|1a.  Regular user is the first who tries to login as admin, and therefore becomes admin<br>2a. Admin abort the authentication, and is informed that he did so<br>3a. Something goes wrong with the authentication, system tells the Admin to try again)<br>5a. Admin changes his email<br> 8a. Admin never clicks on the link and it becomes inactive after 24hrs|
|Post condition| Admin is now registered/signed in and is redirected to the Admin Dashboard|

## #10 Create News

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on the News page in Admin Dashboard|
|Flow of Events| 1. Admin clicks on Create News button <br> 2. Admin fills in a Title and some content <br> 3. Admin clicks save button<br> 4. System stores the news in the database|
|Alternative Flow|2a. Admins fills in a Title and some content and check the checkbox to share to Facebook<br> 3a. Title or Content is missing, the System informas the Admin about it <br> 4a System stores the news in the database and shares it to Facebook|
|Post condition| News is created|


## #11 Delete News

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on the News page in Admin Dashboard|
|Flow of Events| 1. Admin clicks on the delete button for a specific news <br> 2. A popup is shown asking for confirmation <br> 3. Admin clicks yes<br> 4. System removes the news from the database|
|Alternative Flow|3a. Admin clicks no<br> 4a. Action is aborted|
|Post condition| News is deleted|

## #12 Admin View All news

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is in Admin Dashboard|
|Flow of Events| 1. Admin clicks on news in the sidebar <br> 2. System gets all news from the database <br> 3. A list of all news are displayed|
|Alternative Flow|-|
|Post condition| News is shown|


## #13 Edit News

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on the News page in Admin Dashboard|
|Flow of Events| 1. Admin clicks on the edit button for a specific news <br> 2. Admins makes some updates to the news <br> 3. Admin clicks save<br> 4. System updates the news in the database|
|Alternative Flow|-|
|Post condition| News is updated|

## #14 Create Table Layout

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on the Table Layouts page in Admin Dashboard|
|Flow of Events| 1. Admin fills in a name for the table layout <br> 2. Admin set a size of the gird <br> 3. Admin clicks on the Table button and draws a table in the grid <br> 4. Admin clicks on the Pen button and draw out some line in the gird <br> 5. Admin clicks on the Text button and types some text in the layout <br> 6. Admin clicks on a table, and then on the Rotate button to rotate the table <br> 7. Admin clicks on the save button <br> 8. System stores the table layout in the database <br> 9. Admin is redirected back to the Table Layout Page|
|Alternative Flow|-|
|Post condition| Table layout is created|

## #15 Delete Table Layout

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on the Table Layouts page in Admin Dashboard|
|Flow of Events| 1. Admin clicks on the delete button for a specific Table Layout <br> 2. A popup is shown asking for confirmation <br> 3. Admin clicks yes<br> 4. System removes the Table Layout from the database|
|Alternative Flow|3a. Admin clicks no<br> 4a. Action is aborted|
|Post condition| Table Layout is deleted|


## #16 Edit Table Layout

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on the Table Layout page in Admin Dashboard|
|Flow of Events| 1. Admin clicks on the edit button for a specific Table Layout <br> 2. Admins makes some updates to the Table Layout <br> 3. Admin clicks save<br> 4. System updates the Table Layout in the database|
|Alternative Flow|-|
|Post condition| Table Layout is updated|


## #17 Create Tournament

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on the Tournament page in Admin Dashboard|
|Flow of Events| 1. Admin fills in a name, date, description for the tournament and uploads a image <br> 2. Admin clicks save button <br> 3. System stores the tournament in the database|
|Alternative Flow|1a. Admin fills in a  date, description for the tournament and uploads a image <br> 1b. Admin fills in a name, description for the tournament and uploads a image <br> 1c. Admin fills in a name, data for the tournament and uploads a image <br> 3a. System informs Admin that name is missing <br> 3b. System informs Admin that date is missing<br> 3c. System informs Admin that description is missing|
|Post condition| Tournament is created|

## #18 Cancel Tournament

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on the Tournament page in Admin Dashboard|
|Flow of Events| 1. Admin clicks on the cancel button for a specific Tournament <br> 2. A popup is shown asking for confirmation <br> 3. Admin clicks yes<br> 4. System removes the Tournament from the database<br> 5. System send email to everyone who is comming to a LAN where the Tournament should have taken place, informing them that it has been canceled|
|Alternative Flow|3a. Admin clicks no<br> 4a. Action is aborted|
|Post condition| Tournament is Canceled|


## #19 Edit Tournament

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on the Tournament page in Admin Dashboard|
|Flow of Events| 1. Admin clicks on the edit button for a specific Tournament <br> 2. Admins makes some updates to the Tournament <br> 3. Admin clicks save<br> 4. System updates the Tournament in the database|
|Alternative Flow|-|
|Post condition| Tournament is updated|


## #20 Create LAN

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on the LAN page in Admin Dashboard|
|Flow of Events| 1. Admin clicks on the create LAN button <br> 2. Admin fills in a name, date, description, GPS cordinates, vacancies for the LAN and uploads a image, chooses a ticket type and rules and adds a few tournaments <br> 3. Admin clicks save button <br> 4. System stores the LAN in the database<br> 5. System sends out push notifcation that a new LAN has been created|
|Alternative Flow|2a. Admin forgets to fill in a name, vacancies, date, location, ticket type, description or to add tournaments <br> 3a. System informs Admin about the missing fields |
|Post condition| LAN is created|

## #21 Cancel LAN

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on the LAN page in Admin Dashboard|
|Flow of Events| 1. Admin clicks on the cancel button for a specific LAN <br> 2. A popup is shown asking for confirmation <br> 3. Admin clicks yes<br> 4. System removes the LAN from the database<br> 5. System send email to everyone who is comming to a LAN where the  informing them that it has been canceled|
|Alternative Flow|3a. Admin clicks no<br> 4a. Action is aborted|
|Post condition| LAN is Canceled|


## #22 Edit LAN

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on the LAN page in Admin Dashboard|
|Flow of Events| 1. Admin clicks on the edit button for a specific LAN <br> 2. Admins makes some updates to the LAN <br> 3. Admin clicks save<br> 4. System updates the LAN in the database|
|Alternative Flow|-|
|Post condition| LAN is updated|


## #23 LAN Overview

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on the LAN page in Admin Dashboard|
|Flow of Events| 1. Admin clicks on the View button for a specific LAN <br> 2. Admin is redirected to LAN Overview Page <br> 3. System displays a diagram showing the attendents interest in different tournaments and information about how many tickets have beens sold and how many who have bought tickets has allergies and a QR code associated with the LAN|
|Alternative Flow|-|
|Post condition| Information is displayed|


## #24 Create Sponsor

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on the Sponsor page in Admin Dashboard|
|Flow of Events| 1. Admin clicks on the create Sponsor button <br> 2. Admin fills in a name and uploads a logo <br> 3. Admin clicks save button <br> 4. System stores the Sponsor in the database|
|Alternative Flow|2a. Admin forgets to fill in a name or image <br> 3a. System informs Admin about the missing fields |
|Post condition| Sponsor is created|

## #25 Delete Sponsor

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on the Sponsor page in Admin Dashboard|
|Flow of Events| 1. Admin clicks on the delete button for a specific Sponsor <br> 2. A popup is shown asking for confirmation <br> 3. Admin clicks yes<br> 4. System removes the Sponsor from the database|
|Alternative Flow|3a. Admin clicks no<br> 4a. Action is aborted|
|Post condition| Sponsor is removed|

## #26 Booking

|||
|---|---|
|Actors| Registered User|
|Pre condition| Registered User is on the page for a Specific LAN|
|Flow of Events| 1. Registerd User clicks on the "Get Ticket"-button<br> 2. Registerd User fills in information about Social Security Number, email, ICE number, phone number, address, zip code, city<br>  3. Registerd User clicks the "Next"-button<br> 4. Registerd User fills in information about allergies <br> 5. Registerd User clicks "next"-button<br> 6. Registerd User accepts the rules of the LAN and that photos are allowed to be taken <br> 7. Registerd User clicks "Next"-button<br> 8. Registerd User choose to pay by Swish<br> 9. When the payment is Registerd User is redirected to a Payment Success page<br> 10. System sends the ticket in PDF format to the Registerd User mail<br> 11. Registerd User click "next"-button<br> 12. Registerd User hovers over the table to see where his friends are sitting <br> 13. Registerd User chooses a place at the table <br> 14. Registerd User clicks the "next"-button<br>15. Registerd User chooses which Tournaments he wishes to enter <br> 16. Registerd User clicks the "next"-button <br>|
|Alternative Flow|2a Registered User is underage so he also fills in guardians email and phone number<br> 2b Registerd User already has all the information in his profile so the fields are pre-filled <br> 2c. Registerd User already has alla the information in his profile so the fields are pre-filled but the user choose to update them, so the profile is updated as well<br> 2d. Registerd User is under the age of 13 and is denied buying a ticket<br> 2e The user enter a email which he has not confirmed yet, so he has to confirm it first<br> 6a Registerd User does not check the checkboxes so the next button is disabled <br> 6b. Registerd User clicks the rules link and are displayed the rules for the LAN<br> 8a. Registerd User choose to pay by VISA/Mastercard<br> 9a. Registerd Users payment fails and is redirected to a payment failure page|
|Post condition| Booking is done|

## #27.1 Packing List - View

|||
|---|---|
|Actors| Registered Users|
|Pre condition| Registered Users is on the Profile Page|
|Flow of Events| 1. Registered Users clicks on "Packinglists" in the Sidebar<br> 2. System displays all the packinglists in the database <br> 3. Registered Users clicks on "view"-link for a specific packinglist<br> 4. System displays the default recommended items|
|Alternative Flow|-|
|Post condition| Packinglist is displayed|

## #27.2 Packing List - Remove

|||
|---|---|
|Actors| Registered Users|
|Pre condition| Registered Users is viewing a specific packing list|
|Flow of Events| 1. Registered Users clicks on the "remove"-link<br> 2. System removes the item from the list|
|Alternative Flow|-|
|Post condition| Packinglist item is removed|

## #27.3 Packing List - Add

|||
|---|---|
|Actors| Registered Users|
|Pre condition| Registered Users is viewing a specific packing list|
|Flow of Events| 1. Registered Users clicks on "Add Item"-button<br> 2. System displays a popup <br> 3. User adds a name for the item and clicks the "add"-button<br> 3. System adds the item to the list|
|Alternative Flow|-|
|Post condition| Item is added|

## #28.1 Manage Packinglist - Add

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on the Packinglist page in Admin Dashboard|
|Flow of Events| 1. Admin clicks on the "Add item"-button <br> 2. System displays a popup <br> 3. Admin enters a name for the item and clicks "Add"-Button <br> 4. System adds the item to the list|
|Alternative Flow|-|
|Post condition| Packinglist is updated|

## #28.2 Manage Packinglist - Remove

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on the Packinglist page in Admin Dashboard|
|Flow of Events| 1.  Admin clicks the "Remove"-link for a specific item <br> 2. System removes the item from the list |
|Alternative Flow|-|
|Post condition| Packinglist is updated|

## #29 Tickets

|||
|---|---|
|Actors| Registered Users|
|Pre condition| Registered Users is on the Profile Page|
|Flow of Events| 1. Registered Users clicks on "Tickets" in the Sidebar<br> 2. System displays all the Tickets the Registered Users  has bought <br> 3. Registered Users clicks on "view"-link for a specific Ticket<br> 4. System displays a QR code, Google Maps and information about which table tha ticket is for|
|Alternative Flow|-|
|Post condition| Ticket is viewed|

## #30 Refund

|||
|---|---|
|Actors| Registered Users|
|Pre condition| Registered Users is on the page for a specific Ticket|
|Flow of Events| 1. Registered Users clicks on "Refund"-button<br> 2. System sends the money to Registered User in the same way he payed |
|Alternative Flow|1a. It is less then a week left before the LAN starts, so the button is removed|
|Post condition| Refund Requested|

## #31 Change Hero image

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on the Settings page in Admin Dashboard|
|Flow of Events| 1. Admin upload a image <br> 2. Admin clicks on the "save"-button <br> 3. System updates the hero image|
|Alternative Flow||
|Post condition| Hero images changed|

## #32 Change Color Scheme

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on the Settings page in Admin Dashboard|
|Flow of Events| 1. Admin changes the colors <br> 2. Admin clicks on the "save"-button <br> 3. System updates the colors|
|Alternative Flow||
|Post condition| Colors images changed|

## #33 Change Logo image

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on the Settings page in Admin Dashboard|
|Flow of Events| 1. Admin upload a image <br> 2. Admin clicks on the "save"-button <br> 3. System updates the logo image|
|Alternative Flow||
|Post condition| Logo images changed|


## #34 Export User Data

|||
|---|---|
|Actors| Registered Users|
|Pre condition| Registered Users is on the Profile Page|
|Flow of Events| 1. Registered Users clicks on "Exports user data"-button <br> 2. System generates a link to download user data|
|Alternative Flow|-|
|Post condition| User Data Link Generated|

## #35 Change Profile Picture

|||
|---|---|
|Actors| Registered Users|
|Pre condition| Registered Users is on the Profile Page|
|Flow of Events| 1. Registered Users hovers over the profile picture <br> 2. Registered Users click on change picture <br> 3. Registered Users uploads a picture <br> 4. System updates the profile picture|
|Alternative Flow|-|
|Post condition| Profile Picture is updated|

## #36 QR Scanner

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on the QR-scanner page in Admin Dashboard|
|Flow of Events| 1. Admin starts QR Scanner <br> 2. Admin hold the phones camera over a QR code <br> 3. System gets and displays Ticket associated with the QR code|
|Alternative Flow|-|
|Post condition| Ticket Displayed|


## #37 Get Analytics

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on the Analytics page in Admin Dashboard|
|Flow of Events| 1. System gets analytics data and displays it|
|Alternative Flow||
|Post condition| Analytics data is displayed|


## #38 Create Feedback Forms

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on the Feedback page in Admin Dashboard|
|Flow of Events| 1. Admin fills in questions in the forms <br> 2 Admin whishes to add more questions and clicks "Add question"-button <br> 3. System saves the questions in the database <br> 4. When a LAN is over the System sends out email with link to question forms to all who attended a LAN|
|Alternative Flow||
|Post condition| Feedback forms are created|


## #39 Create Ticket

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on the Ticket page in Admin Dashboard|
|Flow of Events| 1. Admin clicks on Create News ticket <br> 2. Admins fills in a name and a price <br> 3. Admin clicks save button<br> 4. System stores the ticket in the database|
|Alternative Flow||
|Post condition| Ticket is created|

## #40 Edit Ticket

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on the Ticket page in Admin Dashboard|
|Flow of Events| 1. Admin clicks on the edit button for a specific Ticket <br> 2. Admins makes some updates to the Ticket <br> 3. Admin clicks save<br> 4. System updates the Ticket in the database|
|Alternative Flow|-|
|Post condition| Ticket is updated|

## #41 Delete Ticket

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on the News page in Admin Dashboard|
|Flow of Events| 1. Admin clicks on the delete button for a specific Ticket <br> 2. A popup is shown asking for confirmation <br> 3. Admin clicks yes<br> 4. System removes the Ticket from the database|
|Alternative Flow|3a. Admin clicks no<br> 4a. Action is aborted|
|Post condition| Ticket is deleted|


## #42 Create LAN Rules

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on the LAN Rules page in Admin Dashboard|
|Flow of Events| 1. Admin clicks on Create LAN Rules button <br> 2. Admins fills in a name and some rules <br> 3. Admin clicks save button<br> 4. System stores the LAN Rules in the database|
|Alternative Flow||
|Post condition| LAN Rules is created|

## #43 Edit LAN Rules

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on the LAN Rules page in Admin Dashboard|
|Flow of Events| 1. Admin clicks on the edit button for a specific LAN Rules <br> 2. Admins makes some updates to the LAN Rules <br> 3. Admin clicks save<br> 4. System updates the LAN Rules in the database|
|Alternative Flow|-|
|Post condition| LAN Rules is updated|

## #44 Delete LAN Rules

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on the LAN Rules page in Admin Dashboard|
|Flow of Events| 1. Admin clicks on the delete button for a specific LAN Rules <br> 2. A popup is shown asking for confirmation <br> 3. Admin clicks yes<br> 4. System removes the LAN Rules from the database|
|Alternative Flow|3a. Admin clicks no<br> 4a. Action is aborted|
|Post condition| LAN Rules is deleted|


## #45 Search for user

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on the User page in Admin Dashboard|
|Flow of Events| 1. Admin fills in a name, email or social security number to search for <br> 2. System gets matching users <br> 3. System displays all the users found|
|Alternative Flow|2a. System can't find a match<br> 3a. System displays "No users found"-message|
|Post condition| Show search result|

## #46 Ban user

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on a specific User page|
|Flow of Events| 1. Admin clicks on ban-button <br> 2. System disables the account <br> 3. System bans the users ip-adress <br> 4. Regular User tries to login from another ip adress <br> 5. System bans that ip-adress as well|
|Alternative Flow|-|
|Post condition| User is banned|

## #47 Make user admin

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on a specific User page|
|Flow of Events| 1. Admin clicks on "make admin"-button <br> 2. System gives the account admin privileges |
|Alternative Flow|-|
|Post condition| Regular User is now Admin|

## #48 Remove User

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on a specific User page|
|Flow of Events| 1. Admin clicks on "remove"-button <br> 2. System removes the user from the database |
|Alternative Flow|-|
|Post condition| Regular user is now removed|

## #49 View Printable Receipts

|||
|---|---|
|Actors| Admin|
|Pre condition| Admin is on Receipts page|
|Flow of Events| 1. Admin clicks on a Receipts <br> 2. System displays the Receipt <br> 3. Admin prints the page |
|Alternative Flow|-|
|Post condition| Receipt is printed|

## #50 Write in Guestbook

|||
|---|---|
|Actors| Registered User|
|Pre condition| Register User is on another Users Profile page|
|Flow of Events| 1. Registered Users clicks on "Guestbook"-button <br> 2. System displays the Guestbook <br> 3. Registered User writes something in the guestbook and clicks "Submit"-button |
|Alternative Flow|-|
|Post condition| Registered User has writtens something in the Guestbook|

## #51 User adds Bio

|||
|---|---|
|Actors| Registered User|
|Pre condition| Register User is his Profile page|
|Flow of Events| 1. Registered Users clicks on "Add bio"-button <br> 2. System displays a popup <br> 3. Registered User enters a bio and clicks "Submit"-button |
|Alternative Flow|-|
|Post condition| User Bio Added|

## #52 User Search

|||
|---|---|
|Actors| Registered User|
|Pre condition| Register User on the Search Page|
|Flow of Events| 1. Registered Users enters a user to search for en clicks "Search"-button <br> 2. System displays matched users |
|Alternative Flow|2b. "No users found"-message displayed|
|Post condition| List of matched users displayed|

## #53 User Privacy Settings

|||
|---|---|
|Actors| Registered User|
|Pre condition| Register User on the Settings Page|
|Flow of Events| 1. User sets which information should be visable to other Users <br> 2. System update settings |
|Alternative Flow| - |
|Post condition| Settings Updated|

## #54 Change Language

|||
|---|---|
|Actors| Registered User|
|Pre condition| Register User is logged in|
|Flow of Events| 1. Registered User clicks on the User Menu <br> 2. Registered User uses the dropdown to change Language <br> 3. System changes the language |
|Alternative Flow| - |
|Post condition| Language Changed|

## #55 Change Language

|||
|---|---|
|Actors| Regular User|
|Pre condition| Regular User has entered the application with IE 6|
|Flow of Events| 1. System detects that the Regular User use a browser which isn't supported <br> 2. System displays a popup. Telling the user that the browser isn't supported. Recommending it do upgrade it.|
|Alternative Flow| - |
|Post condition| Browser not supported popup displayed|
