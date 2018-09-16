The technical information can be found on the **technical documentation** page. The information on what each page of the frontend does and should do in the near future is to be found on the **user documentation** page.

Further in this document, the word *client* will refer to the frontend (the client side of the app), while the different frontend functionality will be refered to as *admin* for administrators and *customer* for non-admin users. The word *user* will refer to both of them.


## Repository Contents

- *server* – Contains the server side of the app.
- *settings* – A mixture of backend settings – database setup file, default pricing for services, backend configuration.
- *setup_scripts* – Scripts to: add an admin account, setup the database (possible duplicity, will be checked), fill the database with sample data, add a pricing entry into the database.
- *src* – Client side of the app.
- *test* – Folder for unit testing.
- Rest of the root folder contains configuration files for various tools (lint, git, travis, pm2, …), readme and package.json.

Each file should contain a short summary of its content and purpose (unless obvious).