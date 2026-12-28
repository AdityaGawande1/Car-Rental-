# Car Rental Management System

> **Browse. Book. Drive.**
>
> A PHP and MySQL web application for exploring rental cars, booking vehicles, selecting available drivers and managing rental operations through customer and employee workspaces.

[![Backend](https://img.shields.io/badge/Backend-PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)](#backend)

[![Frontend](https://img.shields.io/badge/Frontend-HTML%20%7C%20CSS%20%7C%20JavaScript-E34F26?style=for-the-badge)](#frontend)

[![Database](https://img.shields.io/badge/Database-MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](#database)

[![Server](https://img.shields.io/badge/Server-PHP%20%2F%20XAMPP-43853d?style=for-the-badge)](#installation)


Car Rental Management System provides a centralised platform for customers to browse available vehicles, choose rental dates and fare options, select an available driver and manage their bookings. Employees can manage vehicle and driver information through a dedicated workspace.

## Contents

- [Why This Project?](#why-this-project)
- [Features](#features)
- [Workflows](#workflows)
- [Technology Stack](#technology-stack)
- [Frontend](#frontend)
- [Backend](#backend)
- [Database](#database)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Database Configuration](#database-configuration)
- [Run the Application](#run-the-application)
- [Application Modules](#application-modules)
- [Testing Checklist](#testing-checklist)
- [Security Considerations](#security-considerations)
- [Screenshots and Demo](#screenshots-and-demo)
- [Limitations and Future Work](#limitations-and-future-work)
- [Author](#author)

## Why This Project?

Managing rental vehicles, driver availability and customer bookings through separate records can make it difficult to coordinate rental operations.

This project brings the main activities into one web application to:

- Display vehicles that are currently marked as available.
- Let customers submit rental requests with dates and fare preferences.
- Present available drivers associated with the selected vehicle's rental provider.
- Give customers access to their booking history and return workflow.
- Let employees add vehicle and driver records and review operational information.
- Store application records in a MySQL database.

## Features

### Customer

- Customer registration and login.
- Browse the available rental car catalogue.
- View vehicle details and fare information.
- Select rental start and end dates.
- Choose AC or non-AC fare options.
- Select a fare calculation type: per kilometre or per day.
- Select from available drivers associated with the selected vehicle's provider.
- Submit a rental booking.
- View personal booking records.
- Start the vehicle return workflow.
- Access the bill/receipt page.

### Employee

- Employee registration and login.
- Employee session-based access.
- Add rental cars to the system.
- Add driver records.
- View vehicle and driver-related information through the employee control panel.
- Manage rental inventory information used by the customer booking flow.

### Booking and Fare Management

- Vehicle-specific booking page.
- Rental start and end date selection.
- AC and non-AC fare options.
- Per-kilometre and per-day pricing options.
- Driver availability filtering.
- Booking confirmation workflow.
- Return process and bill/receipt page.
- The booking interface displays a late-return charge of ₹500 per day after the due date.

### Application Foundation

- PHP server-rendered pages.
- MySQL database connectivity using the `mysqli` extension.
- PHP sessions for customer and employee login state.
- HTML, CSS and JavaScript interface.
- Bootstrap-based layout and interface components.

## Workflows

**Customer:** Open the car catalogue → select an available vehicle → choose rental dates → select AC/non-AC and fare type → choose an available driver → submit booking → view bookings → return the vehicle → access the bill.

**Employee:** Register/sign in → open the employee control panel → add vehicle details → add driver details → view operational records.

**Application:** PHP page request → session and form handling → MySQL query through `mysqli` → render the resulting page to the browser.

## Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Frontend structure | HTML5 | Page structure and content |
| Styling | CSS3 | Layout, visual styling and page presentation |
| UI framework | Bootstrap | Responsive layout and interface components |
| CSS framework | W3.CSS | Additional styling utilities |
| Client-side scripting | JavaScript | Browser-side interactions |
| JavaScript library | jQuery | DOM and interface interactions |
| JavaScript framework | AngularJS | Dynamic fare/driver selection bindings used on the booking page |
| Icons | Font Awesome | Interface icons |
| Typography | Google Fonts (Lato, Open Sans, Montserrat) | Web typography |
| Backend language | PHP | Server-side application logic |
| Database extension | MySQLi | PHP-to-MySQL connectivity and queries |
| Database | MySQL | Persistent application data |
| Session management | PHP Sessions | Customer and employee login state |
| Local runtime | PHP Development Server / XAMPP | Local application execution |
| Map integration | Google Maps JavaScript API | Map rendering code included in the application |

### Frontend

The frontend is built with HTML5, CSS3 and JavaScript. Bootstrap and W3.CSS provide styling and layout components. jQuery supports browser-side interactions, while AngularJS is used on the booking page for dynamic selection behaviour, including fare and driver-related interface updates.

The repository also includes Font Awesome icons and Google Fonts references for Lato, Open Sans and Montserrat typography.

### Backend

The backend uses Core PHP to process page requests, handle form submissions, manage login sessions and execute application workflows. The `mysqli` extension connects PHP pages to the MySQL database.

The application uses separate customer and employee session variables to control the navigation and access paths shown to each logged-in role.

### Database

The application uses MySQL with a database named `carrentalp`. The SQL export is provided in `DATABASE FILE/carrentalp.sql`.

The database supports the core rental application records, including vehicle, driver, customer/employee and booking-related information. Refer to the supplied SQL file for the exact table names, columns, keys and relationships.

## Architecture

The application follows a straightforward PHP server-rendered architecture. The browser requests a PHP page, the PHP application processes the request and interacts with MySQL through `mysqli`, and the resulting HTML is returned to the browser.

```text
┌────────────────────────────────────────────────────┐
│                    Web Browser                     │
│                                                    │
│          Customer Workspace | Employee Panel       │
│                                                    │
│       HTML5 | CSS3 | Bootstrap | JavaScript        │
│              jQuery | AngularJS                    │
└────────────────────────┬───────────────────────────┘
                         │ HTTP Request
                         ▼
┌────────────────────────────────────────────────────┐
│                    PHP Application                 │
│                                                    │
│     Login / Sessions / Forms / Booking Workflow    │
│       Vehicle Management / Driver Management      │
│                Return / Bill Pages                │
└────────────────────────┬───────────────────────────┘
                         │ MySQLi
                         ▼
┌────────────────────────────────────────────────────┐
│                    MySQL Database                  │
│                                                    │
│        Customer | Employee | Cars | Drivers        │
│                 Booking Records                    │
└────────────────────────────────────────────────────┘
```

- **Frontend:** displays the vehicle catalogue, login forms, booking forms and employee pages.
- **PHP application:** processes form data, manages sessions and coordinates rental workflows.
- **MySQLi:** provides database connectivity between PHP and MySQL.
- **MySQL:** stores the application's persistent records.
- **PHP sessions:** maintain customer and employee login state across page requests.

## Project Structure

The following structure is based on the repository's visible files and directories. It is a high-level overview; consult the repository for the complete file listing.

```text
Car-Rental-/
├── DATABASE FILE/
│   └── carrentalp.sql
├── assets/
│   ├── bootstrap/
│   ├── css/
│   ├── fonts/
│   ├── img/
│   ├── js/
│   └── w3css/
├── faq/
│   └── index.php
├── index.php
├── connection.php
├── customerlogin.php
├── customersignup.php
├── clientlogin.php
├── clientsignup.php
├── booking.php
├── bookingconfirm.php
├── mybookings.php
├── prereturncar.php
├── returncar.php
├── printbill.php
├── entercar.php
├── entercar1.php
├── enterdriver.php
├── enterdriver1.php
├── clientview.php
├── session_customer.php
├── session_client.php
├── logout.php
└── README.md
```

## Installation

### Prerequisites

- PHP 7.4.12 recommended by the project information file; the repository also lists PHP 5.6.3 as a supported version.
- PHP `mysqli` extension enabled.
- MySQL or MariaDB.
- A web browser.
- PHP CLI for the built-in development server, or XAMPP for a local Apache/MySQL environment.
- Git (optional, for cloning the repository).

### 1. Clone the repository

```bash
git clone https://github.com/AdityaGawande1/Car-Rental-.git
cd Car-Rental-
```

Alternatively, download the repository ZIP from GitHub and extract it.

### 2. Create the database

Open phpMyAdmin or your preferred MySQL client and create a database named:

```sql
CREATE DATABASE carrentalp;
```

### 3. Import the SQL file

Import the database export:

```text
DATABASE FILE/carrentalp.sql
```

In phpMyAdmin:

1. Select the `carrentalp` database.
2. Open the **Import** tab.
3. Choose `DATABASE FILE/carrentalp.sql`.
4. Start the import and confirm that the tables are created.

### 4. Configure the database connection

Open `connection.php` and verify the database host, username, password and database name.

The repository's README describes the default connection settings as intended for a local XAMPP setup. Update the values if your local MySQL configuration is different.

Do not commit real database passwords or other private credentials.

## Run the Application

### Option A — PHP built-in development server

Open a terminal in the project root directory (the folder containing `index.php`).

Start the PHP development server:

```bash
php -S 127.0.0.1:8000
```

Keep this terminal running while using the application.

Open the following address in your browser:

```text
http://127.0.0.1:8000/
```

To stop the server, press `Ctrl + C` in the terminal.

### Option B — XAMPP

1. Start **Apache** and **MySQL** from the XAMPP Control Panel.
2. Copy the project folder into XAMPP's `htdocs` directory.
3. Import `DATABASE FILE/carrentalp.sql` into the `carrentalp` database using phpMyAdmin.
4. Check the credentials in `connection.php`.
5. Open the project through the matching localhost folder URL, for example:

```text
http://localhost/Car-Rental-/
```

Use the URL that matches the actual folder name placed inside `htdocs`.

## Application Modules

| Module | Main files | Responsibility |
|---|---|---|
| Home and vehicle catalogue | `index.php` | Displays vehicles marked as available |
| Customer authentication | `customerlogin.php`, `customersignup.php`, `session_customer.php` | Customer registration, login and session handling |
| Employee authentication | `clientlogin.php`, `clientsignup.php`, `session_client.php` | Employee registration, login and session handling |
| Vehicle booking | `booking.php`, `bookingconfirm.php` | Collects rental details and processes booking confirmation |
| Booking history | `mybookings.php` | Displays customer booking records |
| Vehicle return | `prereturncar.php`, `returncar.php` | Supports the vehicle return workflow |
| Billing | `printbill.php` | Displays/prints the rental bill |
| Vehicle management | `entercar.php`, `entercar1.php` | Vehicle entry workflow |
| Driver management | `enterdriver.php`, `enterdriver1.php` | Driver entry workflow |
| Employee view | `clientview.php` | Employee-side information view |
| Database connectivity | `connection.php` | Creates the MySQL connection |
| FAQ | `faq/` | Frequently asked questions section |

## Testing Checklist

Use this checklist when validating the application locally.

| Area | Test | Expected result |
|---|---|---|
| Database | Import `carrentalp.sql` | Database tables are available |
| Connection | Open the application with valid DB settings | PHP pages connect to MySQL |
| Customer | Register a customer account | Registration workflow completes |
| Customer | Sign in with valid details | Customer session is created |
| Employee | Sign in with valid employee details | Employee workspace is available |
| Catalogue | Open the home page | Available vehicles are displayed |
| Booking | Select a vehicle and rental dates | Booking form displays the selected vehicle |
| Fare | Select AC or non-AC | Corresponding fare is displayed |
| Fare | Select per-kilometre or per-day pricing | Selected charge type is submitted |
| Driver | Select an available driver | Driver information is available for the selected vehicle/provider |
| Booking | Submit the booking form | Booking confirmation workflow runs |
| History | Open My Bookings | Customer booking records are displayed |
| Return | Start the return workflow | Return process is available for the selected booking |
| Billing | Open the bill page | Rental billing information is displayed |
| Employee | Add a vehicle | Vehicle entry workflow completes |
| Employee | Add a driver | Driver entry workflow completes |
| Session | Log out and revisit a protected page | Access follows the application's session checks |

Only mark a test as passed after checking the result in the running application.

## Security Considerations

This repository is an academic/local PHP and MySQL application. Before using it with real customer information or deploying it publicly, review and strengthen the following areas:

- Use prepared statements for database queries to reduce SQL injection risk.
- Validate and sanitise all user-controlled input on the server.
- Store passwords using a modern password-hashing API such as `password_hash()` and verify them with `password_verify()`.
- Regenerate session IDs after successful authentication and configure secure session cookie options.
- Enforce role and record ownership checks on every protected operation.
- Keep database credentials and external API keys out of public source code.
- Restrict any Google Maps API key to the required APIs and allowed websites.
- Add CSRF protection to state-changing forms.
- Use HTTPS and secure server configuration for any public deployment.

These are recommended hardening tasks and should not be interpreted as confirmation that every control is currently implemented.

## Screenshots and Demo

Add screenshots captured from the running project to the repository. Suggested structure:

```text
docs/
└── screenshots/
    ├── home-page.png
    ├── available-cars.png
    ├── customer-login.png
    ├── customer-signup.png
    ├── booking-page.png
    ├── my-bookings.png
    ├── employee-dashboard.png
    ├── add-vehicle.png
    └── add-driver.png
```

After adding the images, embed them here using their actual repository paths.

**Live Demo:** Not currently provided.

## Limitations and Future Work

Potential improvements for a future version:

- Modernise the interface and improve mobile responsiveness.
- Migrate database queries to prepared statements consistently.
- Improve password storage and session security.
- Add stronger booking-date validation and vehicle availability conflict checks.
- Add booking status history and clearer customer notifications.
- Improve billing with itemised charges and downloadable receipts.
- Add reporting for vehicle utilisation, bookings and revenue.
- Add automated tests for authentication, booking, return and billing workflows.
- Document database relationships with an ER diagram.
- Deploy with HTTPS, secure configuration and production monitoring.

## Author

**Aditya Gawande**

- GitHub: [@AdityaGawande1](https://github.com/AdityaGawande1)
- Repository: [Car-Rental-](https://github.com/AdityaGawande1/Car-Rental-)

---

<p align="center">
  <strong>Car Rental Management System — Browse. Book. Drive.</strong><br/>
  A web application for organising vehicle rentals, driver selection and booking workflows.
</p>
