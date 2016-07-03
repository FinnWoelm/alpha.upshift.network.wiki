# Feature Spec: v1.0.0
Version 1.0.0 will be a rudimentary, yet fully functional social network. In this document, the features of v1.0.0 are described in detail.

## ToDo

* Test read-based fan-out (pull-model) with ~ 1000 users

## Registration

Registration will be open to the public. It will require a username, an email address, and a name. Upon registration, the user will be logged in right away.

**Usernames**  
Usernames are final. Once registered, they cannot be changed. Read more about [usernames](https://github.com/UpshiftNetwork/upshift.network/wiki/Model:-User) here.

**E-mail confirmation required**  
The user will be prompted to confirm their email address before adding friends or posting. They can take these actions but they will not be executed until the email address is confirmed.

**Deletion of unconfirmed users**  
Non-confirmed users will be deleted after seven days. A final warning is sent a day prior to the deletion.

## Login

Users can log in with either email address or their username.

Login is required for accessing and using any parts of the website.

## Profile

A user profile consists of the following elements:

* **Feature banner**, which sits across the top of the page
* **Profile picture**, which transitions from the banner into the profile page
* **Name**, displaying the user's chosen name
* **About me**, a section in which the user can write about themselves
* **Posts**, the posts of the user whose profile is being viewed
* **Befriend button**, which sends the user a friend request

## Friends

## Posts

Posts are purely text-based. There is no support for images or embedding links.

Posts can only be seen by friends.

## Comments

Because posts can only be seen by friends, comments can also only be made by friends.

## Feed

## Editing Profile

Uploading a new feature banner or profile picture or changing one's display name or about me section is done right on one's own profile page.

## Full Data Control

In settings, one can view and delete **all** user-associated data stored on the server. This data is the user profile itself as well as all posts, comments, and relationship data.

**Data deletion**  
Data can be deleted record by record or the account in its entirety. In the case of complete deletion, the user will receive an email to confirm the request and then be prompted to enter their password to initiate the process. All user-associated data will then be completely removed from the database.