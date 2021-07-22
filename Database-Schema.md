# `DATABASE SCHEMA`
***
## Users
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| username | string |  not null, unique|
| Email | string |  not null, unique|
| hashedPassword | string |  not null, unique|
| createdAt| datetime| not null|
| updatedAt| datetime| not null|

***
## Lists
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| title | string |  not null|
| coverPhotoLink | string |  not null|
| description| string |  not null|
| userId| integer |  not null, FK|
| createdAt| datetime| not null|
| updatedAt| datetime| not null|

*`userId` references `Users` table

***
## ListItems
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| currentRank| integer |  not null|
| title | string |  not null|
| content | string |  not null|
| imageLink| string |  not null|
| listId| integer |  not null, FK|
| createdAt| datetime| not null|
| updatedAt| datetime| not null|

*`listId` references `Lists` table

***
## Categories
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| categoryType| string |  not null|
| listId| integer |  not null, FK|
| userId| integer |  not null, FK|
| createdAt| datetime| not null|
| updatedAt| datetime| not null|

*`listId` references `Lists` table
*`userId` references `Users` table
***
## Likes
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| listId | integer |  not null, FK|
| userId | integer |  not null, FK|
| createdAt| datetime| not null|
| updatedAt| datetime| not null|

* `userId `references `Users` table
* `listId` references `Lists` table

***
## Favorite
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| listId | integer |  not null, FK|
| userId | integer |  not null, FK|
| createdAt| datetime| not null|
| updatedAt| datetime| not null|

* `userId `references `Users` table
* `listId` references `Lists` table

***
## Follows
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| followingUserID (belongs to) | integer |  not null, FK|
| followerUserID | integer |  not null, FK|
| createdAt| datetime| not null|
| updatedAt| datetime| not null|

* `followingUserID `references `Users` table
* `followerUserID ` references `Users` table
