Welcome to the Small-Business-Platform wiki!

Here is our Schema

### Users
User-specific info
UserID | First Name | Last Name | Username | Email | HashedPassword
---|---|---|---|---|---
Unique ID to represent the user -- **Primary Key**| First name | Last Name | Username of the User | User's Email | the password stored in a hash 

### Auth
Stores auth tokens
UserID | Token | ExpireTime
---|---|---
Unique ID to represent the user -- **Foreign Key**|A unique string -- **Primary Key**|A DATETIME object of when the token expires

### Business Profile
OwnerID* | BusinessID* | BusinessName | BusinessEmail | Logo | WebsiteLink
---|---|---|---|---|---
This represents the UserID -- **Foreign key**|Unique ID -- **Primary Key**|The name of the business|Email of the business|Logo reference to the business|Link to website, linkedIn, something

### Portfolio
Collection of items
BusinessID* | ItemID | Title | Description | Content | Thumbnail
---|---|---|---|---|---
Unique ID to the business -- **Foreign key**|Unique key of the item **Primary Key**|The title of the item|The desciption of the item|The content of the item (Stored as a blob)| A thumbnail to the item