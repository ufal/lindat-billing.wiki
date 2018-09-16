This page describes the technical aspect of the project. It does not go into detail but tries to provide an idea on the functionality. For details on implementation, see the comments within the source code.

# Server

The backend of the app is written in node.js



# Client



# Database
ID_U and ID_L are automatically and gradually assigned to new users / logs. ID_S is pre-defined in a .json file since the names of all services provided are known.

### Table **Users** - Saves information about users.

Columns: ID_U (int, PK), IP (inet), owner (string)

Saves information which *IP* is owned by which *owner*. A similar table for tokens will exist [not yet implemented].

### Table **Logs** - Stores information about logs.

Columns: ID_L (int, PK), ID_U (int), ID_S (int), datetime (timestamp), request (string)

Saves log line *ID_L*, which states that user *ID_U* used service *ID_S* at *datetime* with *request*. The request part is subject to modification when unit measures are introduced into the logs.

### Table **Accounts** - Keeps information about accounts for the app (not lindat).

Columns: username (string, PK), pass (string), admin (boolean)

User *username* has password *pass* (saved as hash) and is (not) *admin*.
For adding new admin to the app, the preferred way is to use the *create-admin-account.sh* script, which automatically sets admin = true.

### Table **Logins** - Stores info about logins into the app.

Columns: username (string, PK), datetime (bigint) 

User *username* logged in at *datetime*.

###  Table ** Pricing** - Maintains information about prices - the pricing for each user is a separate .json file.

Columns: username (string, PK), pricing (json)

User *username* will pay according to the *pricing*. New pricing can be added with the *new-pricing-entry.sh* script, where the default values for a new entry can be set.

