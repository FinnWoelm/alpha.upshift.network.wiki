# Models

## User

### Attributes

* **Email**
* **Username**
  * composed only of upper- and lowercase letters (a-z), numbers (0-9), and underscores
  * must be a unique, _case-insensitive_ combination (ABC and abc and aBc are all the same combination)
  * must start and end with a letter or number
  * at least 3 characters long, at most 26 characters long
* **Password**
* **Name**
  * ~~Should this be split up into first and last name? Or name and nickname?~~
  No. Let's stick with name and use the name or username to greet someone.
    * ~~Generally, an open name field is sufficient rather than forcing users into
    the `first_name` `last_name` structure. In China, for example, the last name
    precedes the first name. The downside is that we cannot greet users in a
    colloquial way.~~
- **Last Seen**
  - When was the user last seen?

### Relations

- Has one **profile**
- Has many **posts**
- Has many **notifications**
- Has many **posts_user_is_tagged_in**  
  Stores the posts a user is tagged in.
- Has and belongs to many **friendships**
- Has and belongs to many **upvotes**

## Post

## Comment

## Likes

Can apply both to posts and comments.

### Relations

- Belongs to **user**
- Belongs to **post** / **comment**

### Open Questions

Do we use the same model to also count likes on visions and projects? See
[polymorphic assocations](http://guides.rubyonrails.org/association_basics.html#polymorphic-associations).

## Notification

## Other

Do we need a model for shares?
