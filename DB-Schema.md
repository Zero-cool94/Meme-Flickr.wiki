# Database Schema
## Users
| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| user_name | string | Not Null, 30 chars or less |
| email | string | Not Null, Unique, 50 chars or less |
| Password | string.binary | Not Null |


### Model Associations:
* Unique index on `[email]`
* Users `one-to-many` `photos` association.
* Users `one-to-many` `comments` association.
* Users `one-to-many` `likes` association.


***
## comments
| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| user_id | integer | Foreign Key, Not Null |
| photo_id | integer | Foreign Key, Not Null |
| bio | text | Nullable |

### Model Associations:

* comments `one-to-one` `Users` association.
***
## Likes
| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| user_id | integer | Foreign Key, Not Null |
| photo_id | integer | Foreign Key, Not Null |
### Model Associations:
* Likes `one-to-many` Users association.
***

## Photos
| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null = False |
| user_id | integer | Foreign Key, Not Null |
| photo_url | string | Not Null, 1000 |
| tag | string | Not Null, 30 chars or less |

### Model Associations:

* photos `one-to-one` `Users` association.
***

## tag
| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| tag | string | Foreign Key, Not Null |
| photo_id | integer | Foreign Key, Not Null |
### Model Associations:
* tag `one-to-many` photo association.
***











![](https://github.com/Zero-cool94/Meme-Flickr/blob/master/db-schema.png)