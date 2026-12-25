# IT Equipment Tracker

A web app for tracking an organization's IT equipment. Admins manage the full inventory, and other users can log in to see the devices assigned to them.

## Features

**Admins** (`equipment-tracker.html`)
- Add, update and delete devices. Saving an asset tag that already exists updates that device.
- Search by asset tag, brand, model or person, and filter by device type and status
- See counts of available, assigned and in-repair devices
- Input checks for required fields, negative costs, invalid dates and warranties that end before the purchase date

**Other users** (`status.html`)
- See the devices assigned to them, with status, condition and warranty date

**Login** (`index.html`)
- Email and password sign-in that sends each user to the right page for their role

## How to log in

1. Open `index.html` and enter your email and password. There is no sign-up page, so accounts are created in the Firebase console.
2. The app looks up your role and opens the right page. Admins go to the equipment tracker, and everyone else goes to a list of their own devices.
3. Click **Log Out** at the top of the page when you are done.

### Demo accounts

| Role | Email | Password | What you see |
| --- | --- | --- | --- |
| Admin | `admin@webtech.com` | `Admin123` | The full equipment tracker |
| User | `user@webtech.com` | `User123` | Only the devices assigned to that user |

These are made-up accounts that only work in this app, not real email addresses. The data is shared by everyone who logs in, so please don't enter real information or delete other people's entries.

If you see "This account has no role set up", the account exists but has no matching document in the `users` collection.

## Built with

- HTML, CSS and JavaScript
- Firebase Authentication for sign-in
- Cloud Firestore for the database

## Data

| Collection | Fields |
| --- | --- |
| `users` (document ID is the user's Firebase UID) | `name`, `role` (`admin` for admins) |
| `devices` | `assetTag`, `deviceType`, `status`, `brand`, `model`, `serialNumber`, `assignedTo`, `condition`, `purchaseDate`, `purchaseCost`, `warrantyExpires`, `notes` |

A device appears on a user's page when its `assignedTo` value exactly matches that user's `name`.

## Run it

Download the repository and use a demo account above. To use your own Firebase project instead:

1. Create a Firebase project with Email/Password sign-in and Firestore turned on.
2. Replace `firebaseConfig` in all three HTML files with your project's config.
3. Add a user in Firebase Authentication, then add a matching `users` document with a `name` and `role`.
4. Set Firestore security rules so that only admins can change `devices`. The page redirects alone do not protect the data.
5. Serve the folder, for example with `python -m http.server`, and open `http://localhost:8000`.
