# FoodBridge — Food Donation Management System

A beginner-friendly CSE370 web project built with **Python, Flask, HTML/Jinja templates and MySQL**. The application follows the basic database-web pattern taught in class:

1. A user submits an HTML form.
2. A Flask route reads and validates the values.
3. Python runs a parameterized SQL query through `database.py`.
4. MySQL stores or returns the records.
5. Flask renders the results in an HTML template.

**No ORM is used.** Database operations are written as direct SQL `INSERT`, `SELECT`, `UPDATE` and `DELETE` statements using `mysql-connector-python`.

## 1. Updated project features

The project follows the updated nine-feature list in `Project idea and features 370-GR07.pdf`.

### Samia Nazim Luba — Donor & Food Management

**Feature 1 — Donor Registration and Management**
- Donor organizations can register restaurants, cafeterias and other donor organizations.
- Administrators can view, add, edit, approve/reject, activate/deactivate and maintain donor profiles.
- Donors can update their own contact details.

**Feature 2 — Surplus Food Listing**
- Approved donors can publish available food with category, quantity and unit.
- Preparation and expiry date/time are stored.
- Donors can edit or remove a listing from availability. The record is retained for history.

**Feature 3 — Pickup Scheduling & Coordination**
- Administrators schedule a pickup against an approved allocation.
- They select the collection location, date and time, then assign an approved volunteer or a driver.
- Administrators can edit, reschedule or cancel a planned pickup.
- Donors and recipients can view their related scheduled pickups.
- This feature handles the planning stage only. It does not record arrival or collection outcomes.

### Rubayat Samee — Recipient & Donation Requests

**Feature 4 — Recipient/Volunteer Registration and Management**
- Charities, shelters and other recipient organizations can register recipient accounts.
- Administrators can review, edit and approve/reject recipient profiles.
- Volunteers can apply from a phone or computer. Administrators approve or deactivate volunteer applications.

**Feature 5 — Location Management & Volunteer Assignment**
- Administrators add and edit collection locations, addresses, area, contact information, operating hours, coordinates and status.
- Coordinates provide an Open Map link to Google Maps.
- Administrators assign approved volunteers to a location, date and time slot. Availability and duplicate conflicts are checked.
- Location pages show active upcoming volunteer assignments.
- MySQL enforces one active volunteer per location/date/time slot with a generated column and unique index.

**Feature 6 — Monetary Donation & Food Requirement Management**
- Approved recipient organizations publish food requirements, quantity and estimated cost per unit.
- Approved donors pledge money toward a requirement.
- The page calculates the target budget, total pledged and remaining amount. A pledge cannot exceed the remaining target.
- A requirement can optionally link to an existing active volunteer assignment.
- Administrators record purchased quantity and actual amount spent.
- **Important:** this is a pledge tracker, not an online payment gateway. The app does not transfer or verify money.

### Atano Singha — Distribution & Monitoring

**Feature 7 — Donation Approval and Allocation**
- Recipients request a quantity from an available food listing.
- The donor who published the listing or an administrator can approve/reject the request.
- Approval creates one allocation and reduces the listing's available quantity.
- `ALLOCATION.request_id` is unique, preventing duplicate allocation for the same request.

**Feature 8 — Collection Execution & Outcome Tracking**
- Administrators view pickups that have already been scheduled and are awaiting collection.
- They record the volunteer's or driver's arrival.
- They record a successful or unsuccessful collection and enter the actual quantity collected.
- A transaction checks the remaining allocated quantity before a successful collection is finalized.
- This feature does not create, edit, reschedule or cancel pickup schedules.

**Feature 9 — Donation History & Distribution Monitoring**
- Reads completed collection records after Feature 8 finalizes an outcome.
- The History page shows completed outcomes, total food distributed and monthly distribution progress.
- Successful collections contribute to distributed-food totals; unsuccessful attempts remain visible as completed records but add zero food to the totals.

**Pickup feature/database note:** Features 3, 8 and 9 use the existing `PICKUP` table in separate stages. This update adds separate pages and route responsibilities only; it does not require a database migration or any new columns.

## 2. Technology

- Python 3.10 or newer
- Flask and Jinja2
- MySQL 8.x or compatible MariaDB
- phpMyAdmin (database administration)
- `mysql-connector-python` (database connection)
- `python-dotenv` (read `.env` settings)
- Tailwind CSS browser CDN for styling (internet is needed for the full Tailwind styles)
- Direct SQL only; no ORM

## 3. Project files

```text
food_donation_system/
├── app.py                 # Flask routes, validation and business rules
├── database.py            # MySQL connection and SQL helper functions
├── schema.sql             # Full database schema for a new database
├── migration_v2.sql       # One-time update for an older FoodBridge database
├── seed_data.py           # Demo admin, donor, recipient, volunteers, locations and sample data
├── requirements.txt       # Python dependencies
├── .env.example           # Example local configuration
├── README.md              # Project setup and explanation
├── UPDATED_PROJECT_GUIDE.txt
├── templates/             # HTML/Jinja pages
└── static/css/app.css     # Custom styles
```

## 4. Setup on Windows with XAMPP and VS Code

### Step 1 — Start MySQL
  
1. Open XAMPP Control Panel.
2. Start **MySQL**. Start Apache too if you use phpMyAdmin through `http://localhost/phpmyadmin/`.
3. Open phpMyAdmin.

### Step 2 — Update the database

**If this is a new database:**

1. In phpMyAdmin, open Import.
2. Import the updated `schema.sql` from this project.
3. Do not run `migration_v2.sql` on this new database.

**If you already have the previous FoodBridge database:**

1. Select the existing `food_donation_db` database in phpMyAdmin.
2. Open its SQL tab (or Import tab).
3. Run `migration_v2.sql` exactly once. It adds the `recipient_other` organization type, pickup arrival/driver fields, and creates `FOOD_REQUIREMENT` and `MONEY_DONATION`.
4. Do not import the full `schema.sql` over the existing database. The existing tables and records should be retained.

### Step 3 — Open the project in VS Code

1. Extract the ZIP.
2. Open the `food_donation_system` folder in VS Code.
3. Open Terminal → New Terminal.

### Step 4 — Create and activate the virtual environment

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If PowerShell blocks activation, use Command Prompt and run:

```bat
.venv\Scripts\activate.bat
```

### Step 5 — Configure `.env`

Copy `.env.example` and name the copy `.env`. Check the MySQL username, password and port. A typical local XAMPP setup uses `root` with an empty password, but use your own settings if they differ.

```env
FLASK_SECRET_KEY=put-a-long-random-secret-here
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=root
DB_PASSWORD=
DB_NAME=food_donation_db
SESSION_COOKIE_SECURE=0
FLASK_DEBUG=0
```

Do not upload your real `.env` file or database password when sharing the project.

### Step 6 — Insert demo data

Run this after importing the new schema or running the migration:

```powershell
python seed_data.py
```

The seed script is designed to reuse its demo records when run again. It creates or updates the demo administrator, donor, recipient, approved volunteers, locations, sample food listing, approved allocation, food requirement and money pledge. If the sample allocation still has food remaining, it also creates one upcoming Tuesday-morning volunteer assignment and pickup so the schedule pages have a demonstration record. Re-running the script does not reset the sample listing's remaining quantity.

### Step 7 — Start the website

```powershell
python app.py
```

Open `http://127.0.0.1:5000` on your laptop. Keep the terminal open while using the website. Press `Ctrl + C` to stop Flask.

## 5. Demo login accounts

| Role | Email | Password |
|---|---|---|
| Administrator | `admin@foodbridge.local` | `Admin@12345` |
| Donor | `donor@foodbridge.local` | `Donor@12345` |
| Recipient | `recipient@foodbridge.local` | `Recipient@12345` |

The seeded recipient is already approved. Publicly registered donor and recipient accounts start as pending until an administrator approves them.

## 6. Suggested Viva demonstration order

1. **Admin:** open Donors and Recipients to show organization records and verification.
2. **Donor:** open Food, publish a listing with category, quantity, preparation time and expiry time.
3. **Recipient:** open Available Food, request a quantity, then open My Requests.
4. **Donor or Admin:** open Requests and approve the pending request. Explain that this creates one ALLOCATION row and reduces FOOD_LISTING.quantity_available.
5. **Admin:** open Locations and add a collection point with an address and coordinates.
6. **Volunteer:** submit an application from `/register/volunteer`. Admin opens Volunteers and approves it.
7. **Admin:** open Assignments and assign the approved volunteer to a location/date/time. Try an unavailable weekday or occupied location/time slot to demonstrate validation.
8. **Admin — Feature 3:** open **Pickup Scheduling**. Schedule a pickup using either an active volunteer assignment or a driver name. Demonstrate editing/rescheduling or cancelling a planned pickup.
9. **Donor/Recipient — Feature 3:** open **Pickups** to view the related scheduled date, time, location and assigned person.
10. **Admin — Feature 8:** open **Collection Tracking**. Record the volunteer/driver arrival, then record a successful or unsuccessful result and the actual quantity collected.
11. **Recipient:** open Requirements and publish a food requirement. **Donor:** pledge money. Show target, pledged total and remaining funds.
12. **Admin:** update purchased quantity and amount spent.
13. **Admin or donor/recipient — Feature 9:** open **Donation History** to review completed collection records, total food distributed and monthly progress. The seed data also adds one upcoming sample pickup so the schedule is not empty on first run.

## 7. Important database relationships to explain

- `ORGANIZATION` stores both donor organizations and recipient organizations. `organization_type` identifies restaurant, cafeteria, donor-other, charity, shelter or recipient-other.
- `USER` stores login credentials and role. Donor and recipient users link to their organization through `organization_id`.
- `FOOD_LISTING` belongs to a donor organization and a food category.
- `DONATION_REQUEST` links a recipient organization to a food listing.
- `ALLOCATION` links to one donation request. Its `request_id` is unique, so the same request cannot be allocated twice.
- `VOLUNTEER_ASSIGNMENT` links a volunteer to a location/date/time. Its generated `active_slot_key` is unique only for active assignments. Completed/cancelled records remain as history.
- `PICKUP` links an allocation to a collection location and optionally to a volunteer assignment. If no volunteer assignment is selected, a driver name is stored. Feature 3 manages the scheduled pickup details; Feature 8 records arrival and outcome in the same row; Feature 9 reads finalized rows for history and distribution summaries.
- `FOOD_REQUIREMENT` belongs to a recipient and can optionally link to a volunteer assignment.
- `MONEY_DONATION` links a donor pledge to one food requirement.

## 8. Beginner-friendly explanation of how a page works

Example: when a recipient requests food:

1. The recipient clicks Request on a food listing. The browser sends the quantity using a POST form.
2. Flask runs the `/food/<listing_id>/request` route in `app.py`.
3. The route checks that the recipient organization is approved and that the quantity is available.
4. The route uses SQL `INSERT INTO DONATION_REQUEST` to save the request with status `pending`.
5. The Requests page runs a SQL `SELECT` and displays the saved request.
6. When the donor or administrator approves it, the review route inserts into `ALLOCATION`, updates the available quantity in `FOOD_LISTING`, and changes the request status to `approved` in one database transaction.

This is the same general pattern used throughout the project: **HTML form → Flask route → validation → SQL query/transaction → MySQL → HTML template**.

## 9. Phone registration test

For testing a volunteer or recipient registration form from a phone on the same Wi-Fi:

1. Start MySQL and Flask on the laptop.
2. On the laptop, run `ipconfig` and find its Wi-Fi IPv4 address.
3. Connect the phone to the same Wi-Fi network.
4. Open `http://LAPTOP-IP:5000/register/volunteer` or `http://LAPTOP-IP:5000/register/recipient`, replacing `LAPTOP-IP` with the laptop's actual IPv4 address.
5. If Windows Firewall asks, allow Python on a **Private network** only.

`127.0.0.1` on a phone means the phone itself, not the laptop. This is a local classroom test; do not expose Flask's development server to the public internet.

## 10. Scope and limitations to explain honestly

- Money donations are **pledges only**. There is no bKash, Nagad, card or bank payment integration.
- Coordinates are stored and linked to Google Maps; the app does not contain a live embedded map.
- Volunteers submit applications and are managed by the administrator. Volunteers do not have separate login accounts in this version.
- Pickup arrival time is recorded manually by an administrator in Collection Tracking.
- This is a local academic project, not a production-hardened public deployment.
