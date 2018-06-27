## Actors

**Admin** - A registrerd user with admin privileges
**Registered User** - A registerd user with access to their own profile and can book tables at LANs
**Regular User** - A user who is not registered or not signed in

# Requirements

## Priority Levels

**VERY HIGH** - Will be implemented before MVP/BETA
**HIGH** - Will be implemented before RELEASE
**MEDIUM** - Can be implemented after RELEASE
**LOW** - Will be done last of all.
**VERY LOW** - Good to have, but might never be implemented

## Platform Requirements

### 1 Browser and Mobile Support

| #   | Description                 | Prio      | Fullfilled |
| --- | --------------------------- | --------- | ---------- |
| 1.1 | Responsive down to Iphone 5 | VERY HIGH |            |
| 1.2 | Tested in Chrome 69         | VERY HIGH |            |
| 1.3 | Tested in Chrome 68         | VERY HIGH |            |
| 1.4 | Tested in Chrome 67         | VERY HIGH |
| 1.5 | Tested in FireFox 60        | VERY HIGH |
| 1.6 | Tested in FireFox 61        | VERY HIGH |
| 1.7 | Tested in FireFox 62        | VERY HIGH |
| 1.8 | Tested in Safari 11.1       | VERY HIGH |
| 1.9 | Tested in Safari 12         | VERY HIGH |

## Functionality Requirements

### 2 User Login & Register

| #   | Description                                                              | Prio      | Mockups    | UC         | Fullfilled |
| --- | ------------------------------------------------------------------------ | --------- | ---------- | ---------- | ---------- |
| 2.1 | Regular Users can register using email                                   | VERY HIGH | #1, #1.1   | #1         |
| 2.2 | Regular Users can register using Facebook                                | HIGH      | #1         | #3         |
| 2.3 | Regular Users can register using Google+                                 | HIGH      | #1         | #2         |
| 2.4 | Regular Users can login                                                  | VERY HIGH | #3         | #4, #5, #6 |
| 2.5 | Regular Users needs to confirm registration through a confirmation email | VERY HIGH | #2         | #1, #3     |
| 2.6 | Regular Users can reset password if forgotten                            | VERY HIGH | #3.1, #3.2 | #7         |

### 3 Admin Login & Register

| #   | Description                                                 | Prio      | Mockup | UC     | Fullfilled |
| --- | ----------------------------------------------------------- | --------- | ------ | ------ | ---------- |
| 3.1 | First Account to register becomes admin                     | HIGH      | #4     | #8, #9 |
| 3.2 | Admin login is on a seperate route than Regular Users       | VERY HIGH | #5     | -      |
| 3.3 | Admins can only register and login with Facebook or Google+ | VERY HIGH | #4, #5 | #8, #9 |

### 4 News

| #   | Description                         | Prio   | Mockup | UC  | Fullfilled |
| --- | ----------------------------------- | ------ | ------ | --- | ---------- |
| 4.1 | Admin can create news               | HIGH   | #7, #8 | #10 |
| 4.2 | Admin can delete news               | HIGH   | #9     | #11 |
| 4.3 | Admins can edit news                | MEDIUM | #10    | #13 |
| 4.4 | News can contain headings and texts | HIGH   | #8     | #10 |
| 4.5 | News can contain images             | HIGH   | #8     | #10 |
| 4.6 | Option to autopost news to facebook | MEDIUM | #8     | #10 |
| 4.2 | Admins can list all news            | HIGH   | #7     | #12 |

### 5 Table Layout

In order to customize table layout for bookings similar to:

[Lanportal](https://beta.lanportal.se/events/3-birdie-28)
[Netsplit](https://netsplit.se/platser/plats/15)

| #   | Description                          | Prio      | Mockups  | UC  | Fullfilled |
| --- | ------------------------------------ | --------- | -------- | --- | ---------- |
| 5.1 | Admin can create table layouts       | HIGH      | #11, #13 | #14 |
| 5.2 | Admin can set the size of the layout | VERY HIGH | #13      | #14 |
| 5.3 | Admins can draw out tables           | VERY HIGH | #13      | #14 |
| 5.4 | Admins can draw out lines            | VERY HIGH | #13      | #14 |
| 5.5 | Admins can add texts                 | HIGH      | #13      | #14 |
| 5.6 | Admins can edit existing layouts     | HIGH      | #14      | #16 |
| 5.7 | Admins can delete layouts            | MEDIUM    | #12      | #15 |
| 5.8 | Admins can rotate tables             | VERY HIGH | #13      | #14 |

### 6 Tournaments

| #   | Description                                                                                               | Prio   | Mockups       | UC  | Fullfilled |
| --- | --------------------------------------------------------------------------------------------------------- | ------ | ------------- | --- | ---------- |
| 6.1 | Admin can create new tournaments                                                                          | HIGH   | #15, #17, #18 | #17 |
| 6.2 | Admin can edit tournaments                                                                                | MEDIUM | #18           | #19 |
| 6.3 | Admins can cancel tournaments                                                                             | MEIUM  | #16           | #18 |
| 6.4 | Registered Users should be notified when a tournaments has been canceled if they got tickets for that lan | MEDIUM | -             | -   | #18        |
| 6.5 | Tournaments can contain texts                                                                             | HIGH   | #17           | #17 |
| 6.6 | Tournaments can contain one image                                                                         | HIGH   | #17           | #17 |
| 6.7 | Tournaments can information about prizes                                                                  | HIGH   | #17           | #17 |
| 6.8 | Unregistered users can view upcoming tournaments                                                          | MEDIUM | #54           |

### 7 Create/View Bookings/LAN

| #    | Description                                                                                                                                                             | Prio        | Mockups  | UC  | Fullfilled |
| ---- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- | -------- | --- | ---------- |
| 7.1  | Admin can create new LANs                                                                                                                                               | HIGH        | #19, #21 | #20 |
| 7.2  | Admin can set vacancies                                                                                                                                                 | HIGH        | #20      | #20 |
| 7.3  | Admins can add an information text                                                                                                                                      | HIGH        | #20      | #20 |
| 7.4  | Admins can cancel a LAN                                                                                                                                                 | VERY HIGH   | #20      | #21 |
| 7.5  | Registered Users with tickets should be notified if a LAN is canceled                                                                                                   | VERY HIGH   | -        | #21 |
| 7.6  | Admin can add one image                                                                                                                                                 | HIGH        | #20      | #20 |
| 7.7  | Admins set which tournaments that will be held                                                                                                                          | HIGH        | #20, #21 | #20 |
| 7.8  | Regular users can view upcoming LANs                                                                                                                                    | HIGH        | #53      |
| 7.9  | Admin can set rules for the lan                                                                                                                                         | HIGH        | #20      | #20 |
| 7.10 | Registered Users get push notification that a new LAN has been created                                                                                                  | LOW         | -        | #20 |
| 7.11 | Admins can add different tickets, with different price                                                                                                                  | MEDIUM      | #22      | #20 |
| 7.12 | A created LAN-event should have a QR-code which links to the booking page                                                                                               | VERY LOW    | #68      | #23 |
| 7.13 | LAN-events should have a overview page for admin, where you can see how many tickets sold/not sold, if anyone attending has allegies, which tournaments are of interest | HIGH/MEDIUM | #68      | #23 |
| 7.14 | Enter location for the EVENT (GPS cordinates)                                                                                                                           | HIGH        | #20      | #20 |

### 8.1 Bookings - Contact Information

| #     | Description                                                                                                                    | Prio      | Mockups  | UC  | Fullfilled |
| ----- | ------------------------------------------------------------------------------------------------------------------------------ | --------- | -------- | --- | ---------- |
| 8.1.1 | All fields are prefilled if the information already exists in the users profile                                                | VERY HIGH | -        | #26 |
| 8.1.2 | If different information is entered compared to what exist on the profile, the profile will be automatically updated           | VERY HIGH | -        | #26 |
| 8.1.3 | Field to enter date of birth                                                                                                   | VERY HIGH | #23, #24 | #26 |
| 8.1.4 | If the booking is for a person under 18 there should be a field for phone number to guardians                                  | VERY HIGH | #25      | #26 |
| 8.1.5 | Field for home address                                                                                                         | VERY HIGH | #24      | #26 |
| 8.1.6 | Field for ICE number                                                                                                           | VERY HIGH | #24      | #26 |
| 8.1.7 | If the user has not confirmed his/her email yet, or choose to change it. They will have to confirm it before they can continue | VERY HIGH | -        | #26 |
| 8.1.8 | Users under the age of 13 will be denied                                                                                       | VERY HIGH | -        | #26 |

### 8.2 Bookings - Other Information

| #     | Description                                                                                           | Prio      | Mockups | UC  | Fullfilled |
| ----- | ----------------------------------------------------------------------------------------------------- | --------- | ------- | --- | ---------- |
| 8.2.1 | A checkbox if the person has any allergies                                                            | VERY HIGH | #26     | #26 |
| 8.2.2 | a text area for other information                                                                     | VERY HIGH | #26     | #26 |
| 8.2.3 | This information should be automatically removed when the lan is over, and the user informed about it | VERY HIGH | -       | -   |

### 8.3 Bookings - Rules and Agreement

| #     | Description                                                                                  | Prio      | Mockups  | UC  | Fullfilled |
| ----- | -------------------------------------------------------------------------------------------- | --------- | -------- | --- | ---------- |
| 8.3.1 | Registered User has to agree to the LAN rules                                                | VERY HIGH | #27, #28 | #26 |
| 8.3.2 | Checkboxes that the person allows for photos to be taken etc, see GDPR section for more info | VERY HIGH | #27      | #26 |

### 8.4 Bookings - Payment

| #     | Description          | Prio      | Mockups         | UC  | Fullfilled |
| ----- | -------------------- | --------- | --------------- | --- | ---------- |
| 8.4.1 | Payment using Stripe | HIGH      | #29, #30, #30.1 | #26 |
| 8.4.2 | Payment using Swish  | VERY HIGH | #29, #30, #30.1 | #26 |

### 8.5 Bookings - Table

Table layout for bookings similar to:

[Lanportal](https://beta.lanportal.se/events/3-birdie-28)
[Netsplit](https://netsplit.se/platser/plats/15)

| #     | Description                                                                | Prio      | Mockups | Fullfilled |
| ----- | -------------------------------------------------------------------------- | --------- | ------- | ---------- |
| 8.5.1 | Registered User can choose place at the tables                             | VERY HIGH | #31     | #26        |
| 8.5.2 | Registered Users can hover over a place at the table and see who booked it | VERY HIGH | #31     | #26        |

### 8.6 Bookings - Tournaments

| #     | Description                                                                           | Prio   | Mockups | UC  | Fullfilled |
| ----- | ------------------------------------------------------------------------------------- | ------ | ------- | --- | ---------- |
| 8.6.1 | By using checkboxes the a registered user can tell which tournament he plans to enter | MEDIUM | #32     | #26 |

### 9.1 My Bookings - Packing List

| #     | Description                                                       | Prio     | Mockups  | UC  | Fullfilled |
| ----- | ----------------------------------------------------------------- | -------- | -------- | --- | ---------- |
| 9.1.1 | Admins can set recommended things to pack                         | HIGH     | #66      | #28 |
| 9.1.2 | Registered Users can add things to the list                       | LOW      | #64, #65 | #27 |
| 9.1.3 | Registered Users can remove things from the list                  | LOW      | #64      | #27 |
| 9.1.4 | Registered Users can mark things on the list as packed            | VERY LOW | #64      | #27 |
| 9.1.5 | Packing List should be automatically removed when the LAN is over | VERY LOW | -        | -   |

### 9.2 My Bookings - Ticket

| #     | Description                                                        | Prio | Mockups  | UC  | Fullfilled |
| ----- | ------------------------------------------------------------------ | ---- | -------- | --- | ---------- |
| 9.2.1 | Registered Users can view Ticket with QR code                      | HIGH | #61, #60 | #29 |
| 9.2.2 | Cancel booking and get refund up to 1 week before the event starts | HIGH | #61, #60 | #30 |
| 9.2.3 | Google Map where the event will be held                            | HIGH | #61, #60 | #29 |

### 10 Sponsors

| #    | Description                | Prio | Mockups  | Fullfilled |
| ---- | -------------------------- | ---- | -------- | ---------- |
| 10.1 | Admins can add sponsors    | LOW  | #33, #34 | #24        |
| 10.2 | Admins can remove sponsors | LOW  | #33      | #25        |

### 11 Admin settings page

| #    | Description                       | Prio | Mockups | UC  | Fullfilled |
| ---- | --------------------------------- | ---- | ------- | --- | ---------- |
| 11.1 | Admin can set/change hero-image   | LOW  | #35     | #31 |
| 11.2 | Admin can set/change color scheme | LOW  | #35     | #32 |
| 11.3 | Admin can set/change logo         | LOW  | #35     | #33 |

### 12 Discord bot

| #    | Description                                                  | Prio     | Mockups | UC  | Fullfilled |
| ---- | ------------------------------------------------------------ | -------- | ------- | --- | ---------- |
| 12.1 | Bot notifies channel when a new LAN-event has been published | VERY LOW | -       | -   |
| 12.2 | Bot notifies channel when a tournament is about to start     | VERY LOW | -       | -   |

### 13 User - Profile page

| #    | Description                                                                          | Prio      | Mockups | UC  | Fullfilled |
| ---- | ------------------------------------------------------------------------------------ | --------- | ------- | --- | ---------- |
| 13.1 | Option to export all data stored about the Registered User                           | VERY HIGH | #60     | #34 |
| 13.2 | Register users can add profile picture                                               | LOW       | #60     | #35 |
| 13.3 | Gamification, gain rank the more LAN-events you attend                               | LOW       | #60     | -   |
| 13.4 | Contains a guest books which other users can write in                                | VERY LOW  | #60     |
| 13.5 | Contains a bio where users can write something short about themself                  | VERY LOW  | #60     |
| 13.6 | Search function which allows you to find other users                                 | VERY LOW  | #60     |
| 13.7 | Settings which allows the user to set which information should be publicly available | VERY LOW  | -       |

### 14 Admin Dashboard - QR Scanner

| #    | Description                                                     | Prio      | Mockups  | UC  | Fullfilled |
| ---- | --------------------------------------------------------------- | --------- | -------- | --- | ---------- |
| 14.1 | QR Scanner for tickets, gives you information about the booking | VERY HIGH | #36, #37 | #36 |

### 15 Admin Dashboard - User search & Management

| #    | Description                                                                    | Prio   | Mockups  | UC  | Fullfilled |
| ---- | ------------------------------------------------------------------------------ | ------ | -------- | --- | ---------- |
| 15.1 | Admins can search for Registered Users in the system and see their information | HIGH   | #46, #47 |     |
| 15.2 | Admin can ban Registered Users                                                 | MEDIUM | #47      |     |
| 15.3 | Admins can assign other Registered Users to become admin                       | HIGH   | #47      |     |
| 15.4 | Admins can remove Registered Users                                             | HIGH   | #47      |     |

### 16 Admin Dashboard - Invoices and Receipts

| #    | Description                            | Prio      | Mockups  | UC  | Fullfilled |
| ---- | -------------------------------------- | --------- | -------- | --- | ---------- |
| 16.1 | Printable version of each paid booking | VERY HIGH | #48, #49 |     |

### 17 LAN-event Rules

| #    | Description                               | Prio      | Mocups   | UC  | Fullfilled |
| ---- | ----------------------------------------- | --------- | -------- | --- | ---------- |
| 17.1 | Admins can create new rules for LAN-event | VERY HIGH | #38, #40 |     |
| 17.2 | Admins can edit rules for LAN event       | VERY HIGH | #41      |     |
| 17.3 | Admins can delete rules for LAN event     | VERY HIGH | #39      |     |

### 18 Ticket types

| #    | Description                        | Prio | Mockups  | UC  | Fullfilled |
| ---- | ---------------------------------- | ---- | -------- | --- | ---------- |
| 18.1 | Admins can create new ticket types | LOW  | #42, #44 |     |
| 18.2 | Admins can edit ticket types       | LOW  | #45      |     |
| 18.3 | Admins can delete ticker types     | LOW  | #43      |     |

### 19 Other Functional Requirements

| #    | Description                                                                               | Prio | Mockup        | UC  | Fullfilled |
| ---- | ----------------------------------------------------------------------------------------- | ---- | ------------- | --- | ---------- |
| 19.1 | Follow us on Facebook link/box                                                            | LOW  | #50, #51, #52 |     |
| 19.2 | Join us on Discord link                                                                   | LOW  | #50, #51, #52 |     |
| 19.3 | Multi-language Support - Swedish/English                                                  | LOW  | #52           |     |
| 19.4 | Pop-up box, if the user uses an unsupported browser recommending him/her to change/update | HIGH | #57           |     |

### 20 Feedback Process

| #    | Description                                                                              | Prio   | Mockups | UC  | Fullfilled |
| ---- | ---------------------------------------------------------------------------------------- | ------ | ------- | --- | ---------- |
| 20.1 | Admins should be able to create forms for feedback                                       | LOW    | #59     |     |
| 20.2 | Forms should be automatically sent out to everyone who was at a LAN-event when it's over | MEDIUM | #59     |     |

### 21 Contact Page

| #    | Description                                                | Prio | Mockup | UC  | Fullfilled |
| ---- | ---------------------------------------------------------- | ---- | ------ | --- | ---------- |
| 21.1 | Regular Users should be able to contact admins by email    | HIGH | #56    |     |
| 21.1 | Regular Users should be able to contact admins by facebook | HIGH | #56    |     |
| 21.1 | Regular Users should be able to contact admins by discord  | HIGH | #56    |     |

### 22 Analytics

| #    | Description                                                                        | Prio     | Mockups | UC  | Fullfilled |
| ---- | ---------------------------------------------------------------------------------- | -------- | ------- | --- | ---------- |
| 22.1 | Possibility to see where registered users come from (QR-code/Discord/Facebook etc) | VERY LOW | #58     |     |

## Non-functional requirements

### 23 GDPR

| #     | Description                                                                                                                                                    | Prio      | Mockups | UC  | Fullfilled |
| ----- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- | ------- | --- | ---------- |
| 23.1  | Remove registered users who has not logged in for a year (email first and give user 30 days period to sign in)                                                 | VERY HIGH | -       | -   |
| 23.2  | Make it not possible to add or change profile information before you have entered a LAN-envent to avoid haven data from underage users without parents concent | VERY HIGH | -       | -   |
| 23.3  | GDPR Compliance page                                                                                                                                           | VERY HIGH | -       | -   |
| 23.4  | Easy way to contact all users if the website is hacked                                                                                                         | VERY HIGH | -       | -   |
| 23.5  | Opt-in forms only                                                                                                                                              | VERY HIGH | -       | -   |
| 23.6  | Easy way for users to see all the data that is stored on them                                                                                                  | VERY HIGH | -       | -   |
| 23.7  | Privacy by design                                                                                                                                              | VERY HIGH | -       | -   |
| 23.8  | Information about who has access to the users data                                                                                                             | VERY HIGH | -       | -   |
| 23.9  | Can't access the website without accpting cookies and data processing first                                                                                    | VERY HIGH | -       | -   |
| 23.10 | Remove user who has not confirmed their email after 30 days                                                                                                    | VERY HIGH | -       | -   |

## UI Requirements

Should be similar to [Dreamhack summer](https://dreamhack.com/summer) or [Birdie](https://www.birdie.org)

### 24 Homepage

| #     | Description                                                                     | Prio | Mockups | Fullfilled |
| ----- | ------------------------------------------------------------------------------- | ---- | ------- | ---------- |
| 24.1  | Menu should contain Hem/Home                                                    | HIGH | #50     |
| 24.2  | Menu should contain LAN-events                                                  | HIGH | #50     |
| 24.3  | Menu should contain Tournaments/Turneringar                                     | HIGH | #50     |
| 24.4  | Menu should contain Kontakt/Contact Us                                          | HIGH | #50     |
| 24.5  | Menu should contain Logga in/Login                                              | HIGH | #50     |
| 24.6  | Menu should contain Registrera/Register                                         | HIGH | #50     |
| 24.7  | Menu should contain Mina Biljetter/My Tickets for Registered Users              | HIGH | #52     |
| 24.8  | Menu should contain Packlista/Packing list for Registered Users                 | HIGH | #52     |
| 24.9  | Menu should contain Profil/Profile for Registered Users                         | HIGH | #52     |
| 24.10 | Homepage should contain LAN-events section                                      | HIGH | #53     |
| 24.11 | Homepage should contain Tournament section                                      | HIGH | #54     |
| 24.12 | Homepage should contain Sponsors section                                        | HIGH | #55     |
| 24.13 | Homepage should contain Contact us section                                      | HIGH | #56     |
| 24.15 | When menu items are clicked, the site should scroll down to the correct section | HIGH | -       |
| 24.16 | Homepage should contain News section                                            | HIGH | #69     |
| 24.17 | Homepage should contain News page                                               | HIGH | #70     |
| 24.18 | Homepage should contain Tournament page                                         | HIGH | #71     |
| 24.19 | Homepage should contain Tournament page                                         | HIGH | #72     |

### 25 Layout

| #    | Description                                                  | Prio | Mockups       | UC  | Fullfilled |
| ---- | ------------------------------------------------------------ | ---- | ------------- | --- | ---------- |
| 25.1 | Header similar to [Deluisional](http://www.delusional.info/) | HIGH | #50, #51, #52 | -   |

### 26 General UI

| #    | Description                  | Prio | Mockups | UC  | Fullfilled |
| ---- | ---------------------------- | ---- | ------- | --- | ---------- |
| 26.1 | Should be visually appealing | HIGH | -       | -   |
