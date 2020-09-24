Welcome to the Small-Business-Platform wiki!

Here is our Schema

Users(UserID, First Name, Last Name, Username, Email, HashedPassword)
Auth(Token, UserID, ExpireTime)
BusinessProfile(BusinessID, OwnerID, BusinessName, BusinessEmail, Logo, WebsiteLink)



### Users
User-specific info
UserID | FirstName | LastName | Username | Email | HashedPassword
---|---|---|---|---|---
Unique ID to represent the user -- **Primary Key**| First name | Last Name | Username of the User | User's Email | the password stored in a hash 

### Auth
Stores auth tokens
Token | UserID | ExpireTime
---|---|---
A unique string -- **Primary Key**|Unique ID to represent the user -- **Foreign Key**|A DATETIME object of when the token expires

### Business Profile
BusinessID* | OwnerID* | BusinessName | BusinessEmail | Logo | WebsiteLink
---|---|---|---|---|---
Unique ID -- **Primary Key**|This represents the UserID -- **Foreign key**|The name of the business|Email of the business|Logo reference to the business|Link to website, linkedIn, something

### Portfolio
Collection of items
BusinessID* | ItemID | Title | Description | Content | Thumbnail
---|---|---|---|---|---
Unique key of the item **Primary Key**|Unique ID to the business -- **Foreign key**|The title of the item|The desciption of the item|The content of the item (Stored as a blob)| A thumbnail to the item