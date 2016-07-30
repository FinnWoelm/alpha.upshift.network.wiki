# Path to Upshift.network

This file outlines the path to the completion of Upshift.Network.

## ToDo
- [ ] Test read-based fan-out (pull-model) with ~ 1000 users
- [ ] Add project to [MaterializeCSS showcase](http://materializecss.com/showcase.html)
- [ ] Add support for Emojis (http://www.emoji-cheat-sheet.com/)
- [ ] Test suite with name with single quote --> Make sure there are no failures
- [ ] Support for line breaks in posts, comments, and messages
- [ ] Add JQuery timeago plugin
- [ ] Fix files of requests specs (should not have `request` in file name)
- [ ] Visibility should be on the user model, not the profile

## Calendar

**Legend:**  
:rocket: Milestone  
:gift_heart: Birthday  
:x::x::x: Day is a different month  
:question: TBD  

|   July  | Monday | Tuesday | Wednesday | Thursday | Friday | Saturday | Sunday |
| ------- | ------ | ------- | --------- | -------- | ------ | -------- | ------ |
| 18 - 24 | Write spec | User profiles | Friendships | Post, Comment | Comment, Like | Private messages | Private messages |
| 25 - 31 | Private messages | Private messages | Private messages | Private messages | Private messages | Private messages, Search, Feed | Account Management, Registration, Emails |

| August  | Monday | Tuesday | Wednesday | Thursday | Friday | Saturday | Sunday |
| ------- | ------ | ------- | --------- | -------- | ------ | -------- | ------ |
| 01 - 07 | Design | :rocket: alpha |           |          |        |    |        |
| 08 - 14 |        |         |   |       |        |          |        |     
| 15 - 21 | :rocket: beta | Break | Break | :gift_heart: Dad | Break | Break | Break |
| 22 - 28 | Break | Break | :question: | :question: |:question: | :question: | :question: |
| 29 - 31 | :question: | :question: | :question: | :x::x::x: | :x::x::x: | :x::x::x: | :x::x::x:  |

## Milestones

### alpha (v1.0)

**Progress:** :white_check_mark::white_check_mark::x::x::x::x::x::x::x::x: (29% | 8/27)  
**Deadline:** ~~Wednesday, July 27, 2016~~ Tuesday, August 2, 2016

- **Features** (7/14)
  - [x] Log in & log out
  - [ ] Reset password
  - [ ] Register
  - [x] Write posts (3.5h)
  - [x] Write comments (3h)
  - [x] Like posts / comments (6h)
  - [x] Create friendship with user (7h)
  - [x] Send private message to user (way too long - 20h+)
  - [ ] Feed
  - [ ] Notifications
  - [x] User profile
  - [ ] Set profile visibility
  - [ ] View & delete any personal data
  - [ ] Search for users by username and name
- **Design** (0/9)
  - [ ] User profile
  - [ ] Settings page (privacy options, password)
  - [ ] Feed
  - [ ] Home page
  - [ ] Sign up, log in, reset password
  - [ ] Private messaging
  - [ ] Welcome email
  - [ ] Recover password email
  - [ ] Delete account email
- **Other** (1/4)
  - [x] Set-up Travis CI to run automated tests
  - [ ] Set up server
  - [ ] Set up email (Mailjet, Sendgrid, ...)
  - [ ] HTTPS encryption ([Let's Encrypt](http://letsencrypt.org/))

### beta (v2.0)
