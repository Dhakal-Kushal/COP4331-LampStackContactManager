# Suntacts

Suntacts is a personal contact manager built by Team 6 for COP4331. The web interface includes a home page, account registration, and sign-in. The PHP API stores users and contacts in MySQL and supports adding, listing, searching, updating, and deleting contacts.

The project uses the LAMP stack (Linux, Apache, MySQL, and PHP) with plain HTML, CSS, and JavaScript in the browser.

## Run locally

Use PHP with the `mysqli` extension and a running MySQL server. Use a local database and test credentials for this course project.

1. Create a MySQL database and give a local database user permission to read and write its tables. The repository has no schema migration. The following is a compatible starting schema inferred from the PHP queries. Run it while connected to your local database.

   ```sql
   CREATE TABLE Users (
       ID INT AUTO_INCREMENT PRIMARY KEY,
       FirstName VARCHAR(100) NOT NULL,
       LastName VARCHAR(100) NOT NULL,
       Login VARCHAR(255) NOT NULL UNIQUE,
       Password VARCHAR(255) NOT NULL
   );

   CREATE TABLE Contacts (
       ID INT AUTO_INCREMENT PRIMARY KEY,
       UserID INT NOT NULL,
       FirstName VARCHAR(100) NOT NULL,
       LastName VARCHAR(100) NOT NULL,
       Email VARCHAR(255) NOT NULL,
       Phone VARCHAR(50) NOT NULL,
       DateCreated TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
       FOREIGN KEY (UserID) REFERENCES Users(ID)
   );
   ```

2. In your local copy of [`api/db.php`](api/db.php), set `$host`, `$username`, `$password`, and `$database` for your MySQL instance.
3. In your local copy of [`code.js`](code.js), set `const urlBase = './api';` so browser requests go to the PHP routes in this checkout.
4. From the repository root, start the PHP development server with `php -S 127.0.0.1:8000` and open `http://127.0.0.1:8000/`.

Successful registration and sign-in redirect to `contacts.html`, which is missing from this checkout. Use the endpoints directly to try contact management. The registration or sign-in response includes the account `id`, which is passed as `userId` in contact requests.

## API

Send `POST` requests with `Content-Type: application/json`. With the local server above, the endpoints are under `http://127.0.0.1:8000/api/`.

| Endpoint | JSON fields | Operation |
| --- | --- | --- |
| `/api/Register.php` | `firstName`, `lastName`, `login`, `password` | Create a user and return the account ID. The browser form expects an email address for `login`. |
| `/api/Login.php` | `login`, `password` | Sign in and return the account ID and name. |
| `/api/AddContact.php` | `userId`, `firstName`, `lastName`, `email`, `phone` | Add a contact. |
| `/api/SearchContact.php` | `userId`, optional `search` | List contacts or search by first or last name. |
| `/api/UpdateContact.php` | `userId`, `id`, `firstName`, `lastName`, `email`, `phone` | Update a contact by its ID. |
| `/api/DeleteContact.php` | `userId`, `id` | Delete a contact by its ID. |

The repository includes a [Swagger 2.0 definition](api/swagger.yaml). Use your local server URL when making requests against a local checkout.

## Project files

| Files | Purpose |
| --- | --- |
| [`index.html`](index.html), [`login.html`](login.html), [`register.html`](register.html) | Home, sign-in, and registration pages |
| [`code.js`](code.js), [`style.css`](style.css) | Browser logic and page styling |
| [`api/`](api/) | PHP endpoints, database connection, JSON response helpers, and Swagger definition |

## Team

Attila, Arther, Kushal, Jacob, and Akash.
