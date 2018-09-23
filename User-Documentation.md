# Client

For the client side, a user must log in. He can also register and then log in. Any registration leads to an empty account; Ips/tokens must be added manually.

## Admin
- Info-box – Multiple info: for now username, version, status, time when the server was started, admin status.
- Home – Overview of logins (all users).
- Data – Overview of info extracted from access.log. Time period can be specified. It is grouped by services (expandable) and shows the total price per service. Admin can display data for any customer; if left blank, it shows data for all customers.
- Accounts – Overview of customers (= non-admin!). Shows account names expandable to display Ips/tokens, too.
- Pricing – Adjustable per-unit pricing of services. The unit is set same for everyone, but price should be customizable for each customer individually [not yet implemented]. Other missing things are adding an IP/token or a user; all can be achieved via accessing directly the database.


## Customer
- Info-box – Multiple info: for now username, registered IPs, registered tokens.
- Home – Recent logins of the user.
- Data - Overview of info extracted from access.log. Time period can be specified. It is grouped by services (expandable) and shows the total price per service. Customer can view only data related to his Ips/tokens either all of them or select only one in a dropdown menu [not implemented – at the moment he can access only his but no dropdown]. He can ask for registering another token/IP [not implemented – was disputed if needed].
- My Account – Information about the IPs/tokens linked to the user. Allows to change password [not yet implemented] and report an IP/token to be wrongly associated [not yet implemented – blocked by the lack of dynamic dropdown]. 
- Pricing – Shows the current pricing for the customer.