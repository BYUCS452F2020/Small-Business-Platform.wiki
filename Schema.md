# Schema

Here is an overview of the database schema. Primary keys are <ins>underlined</ins>.

- User (<ins>UserID</ins>, First Name, Last Name, Username, Email, HashedPassword)

- AuthToken (<ins>Token</ins>, UserID, ExpireTime)
    - Foreign Key: UserID references User

- Business (<ins>BusinessID</ins>, UserID, Name, Handle, Email, Logo, Website, Description)
    - Foreign Key: UserID references the User
- PortfolioItem (<ins>ItemID</ins>, BusinessID, Title, Description, Content, Thumbnail)
    - Foreign Key: BusinessID references the BusinessProfile


### User

Represents a user of Spackle. A user may own zero or more buinesses and have zero or more auth tokens.

UserID* | First Name | Last Name | Username | Email | HashedPassword
---|---|---|---|---|---
Unique ID to represent the user (**Primary Key**). This will also be used as the salt for their password.| First name | Last Name | Username of the User. | User's Email | A hashed version of the user's password 

### AuthToken

Represents authentication tokens for registered users of Spackle. The token provides access to private parts of the platform. A user can have multiple authentication tokens.

Token* | UserID | ExpireTime
---|---|---
A unique string (**Primary Key**) |Unique ID to represent the user (**Foreign Key**)| The date/time when the token expires.

### Business

Represents a business listed on Spackle. A business is owned by one user and has many portfolio items.

BusinessID* | UserID | Name | Handle | Email | Logo | Website | Description
---|---|---|---|---|---|---|---
Unique ID -- **Primary Key**|This references the User table -- **Foreign key**|The name of the business|Handle of the business|Email of the business|Logo reference to the business|Link to external website, LinkedIn, something | A description of the business

### PortfolioItem

Represents a business's portfolio on Spackle. A portfolio contains many items (images, videos, etc.) that showcase a business's work. Each item is related to one business.

ItemID* | BusinessID | Title | Description | Content | Thumbnail
---|---|---|---|---|---
Unique key of the item **Primary Key**|Unique ID to the business -- **Foreign key**|The title of the item|The desciption of the item|The content of the item (Stored as a blob)| A thumbnail to the item