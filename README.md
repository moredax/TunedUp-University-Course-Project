# TunedUp

TunedUp is a university course project that lets users customise their cars and buy tools for them.

Built by a team of three. My part was the backend: PHP and MySQL.

## Features

- Browse tools, stickers, car colours and lights
- Filter tools by car brand, model and series
- Save favourite items
- Add items to a cart
- User accounts and profiles
- Admin panel for managing catalogue items

## Tech stack

- PHP (backend)
- MySQL (database, schema in `eigiva_tunedup.sql`)
- HTML, CSS and JavaScript (frontend)

## Team and roles

TunedUp was built by a team of three, with each person responsible for a different part of the project:

- **@moredax — backend.** Server-side development with PHP and MySQL.

- **@fronxod-f — frontend.** The user-facing side of the website: the pages and interface (HTML, CSS and JavaScript) that users see and interact with when browsing the catalogue, customising a car and using the cart.

- **@farb4 — idea and design.** Came up with the original idea for TunedUp and designed the concept and look of the project that the rest of the team then built.

## Run locally / deploy

1. Upload all project files to the public_html (or www) folder using File Manager or FTP.
2. Create a MySQL database and database user on the hosting panel.
3. Export the local database from phpMyAdmin as an .sql file.
4. Import the .sql file into the server database via phpMyAdmin.
5. Update database connection settings in the PHP config file (host, database name, user, password).
6. Open the website in a browser and check that it works.
