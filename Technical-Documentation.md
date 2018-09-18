This page describes the technical aspect of the project. It does not go into detail but tries to provide an idea on the functionality. For details on implementation, see the comments within the source code.

# Server

The backend of the app is written in node.js.

- **app** is the core; sets the routes, cors, paths, ...
- **database** handles all the database queries.
- **logger** makes logging nicer.
- **notifier** is a base for future expansion of the service. It should send emails to admins whenever there is a problem of any sort - overuse of services, too many new users, ... [not yet implemented]
- **tools** include functions checking for validity of some objects.

### bin

**www** is the entry point into the appliacation.

### log_management

This directory contains file used to deal with logs. **manage-logs** contains the main logic - it reads the directory with logs, uses **parser** to parse them and sets **tail** to watch if they changed. **log-info** handles setters and getters for the **log-files.json**, which contains information about how much of the log files has already been read. The **services.json** contains the translation between service names and indices.

There has been some issues with the log-info functions being called twice instead of once in some cases, which typically was not a problem (but it is worth mentioning). 

Initially, manage-logs had a *checkContent* method that was supposed to examine the files to be valid logs, but that part is not used at the moment and likely the code is obsolete.

Parser uses two methods to parse, depending if it is a whole file (reading line by line) or a string (splitting on \n and then going 'line by line'). This part could likely be unified.

### public

Not really used; space for public stuff.

### routes
Routes for the application. 
- **login** takes care of authentication, working with the *Home* page and adding new user. 
- **users** handle the _Data_ page and most of communication with the database; also in terms of adding new IPs and other content. The idea was 'all the user-related operations', but now clearly that should be split into multiple files. 
- **pricing** takes care of requests on pricing and changes done to it.
- **Other** serves for all the really important things :))
- **logging** simply handles logging of frontend in backend terminal/file.

# Client

The client is written in Angular 2 and mostly contained in the **/src/app** folder.

### components
The respective component folders contain a *.ts* file with the code, an *.html* file with the related html and a *.css* file with the styling.

- **accounts-management** - Managing accounts. Adding IP is disabled on purpose (jm), reporting works and changing password is not yet implemented.
- **home** - Home page showing logins.
- **info-box** - Two versions - one for admin, one for customer.
- **login** - Login and authentication.
- **navigation_bar** - Top navigation bar.
- **register** - Page to register new account.
- **service-pricing** - Page with service pricing and related logic.
- **users** - Page with data of user accesses to the services. The idea is to have for the customer not an input field, but a dropdown menu with his IPs/tokens as items. However, I failed to make such a menu with dynamically loaded items to work. Also the daterange picker is not fitting bootstrap well. There are alternatives such as https://www.npmjs.com/package/ng2-daterangepicker

### directives

- **alert** - Introduces a top-page alert banner that can either show warnings or errors.

### guards

- **auth** - Authentication.

### models

- **user** - The user data model.

### services

Services providing data from backend to frontend and between components.

- **account-data** - Information about accounts.
- **alert** - Serving data to the alert component.
- **authentication** - Authentication of user (done via jwt token in local storage). Token also contains information whether the user is an admin.
- **basic-info** - Provides admin info-box contents.
- **home-data** - Data about logins for the *home* page.
- **logger** - Logging frontend events in backend.
- **pricing** - Pricing getter and setter.
- **user-data** - Provides data about service usage of the user.

# Database
ID_U and ID_L are automatically and gradually assigned to new users / logs. ID_S is pre-defined in a .json file since the names of all services provided are known.

### **Users**
Saves information about users.

Columns: ID_U (int, PK), IP (inet), owner (string)

Saves information which *IP* is owned by which *owner*. A similar table for tokens will exist [not yet implemented].

### **Logs**
Stores information about logs.

Columns: ID_L (int, PK), ID_U (int), ID_S (int), datetime (timestamp), request (string)

Saves log line *ID_L*, which states that user *ID_U* used service *ID_S* at *datetime* with *request*. The request part is subject to modification when unit measures are introduced into the logs.

### **Accounts**
Keeps information about accounts for the app (not lindat).

Columns: username (string, PK), pass (string), admin (boolean)

User *username* has password *pass* (saved as hash) and is (not) *admin*.
For adding new admin to the app, the preferred way is to use the *create-admin-account.sh* script, which automatically sets admin = true.

### **Logins** 
Stores info about logins into the app.

Columns: username (string, PK), datetime (bigint) 

User *username* logged in at *datetime*.

### **Pricing** 
Maintains information about prices - the pricing for each user is a separate .json file.

Columns: username (string, PK), pricing (json)

User *username* will pay according to the *pricing*. New pricing can be added with the *new-pricing-entry.sh* script, where the default values for a new entry can be set.


# Testing

For some parts of the application there are unit tests in **test/test.js**. Some of those work, but those operating with the database will likely fail on new setup. Also, they are all disabled when the app is run in *travis*. There was an unsuccessful attempt to do unit testing also on frontend.

# Notes

Although being mentioned throughout the documentation, the app does not support the usage of tokens (embedded in the service request) in any way. It is prepared to do so, though. Upon knowing how will such tokens look like, a table can be added to the database and whenever IPs are fetched for user, his tokens would be fetched, too. The rest of the functionality should be ready for this.