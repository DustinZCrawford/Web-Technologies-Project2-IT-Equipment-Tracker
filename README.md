# IT Equipment Tracker

A web app for tracking an organization's IT equipment. Admins manage the full inventory, and other users can log in to see the devices assigned to them.

**Live site:** [dustinzcrawford.github.io/Web-Technologies-Project2-IT-Equipment-Tracker](https://dustinzcrawford.github.io/Web-Technologies-Project2-IT-Equipment-Tracker/)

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

1. Open the [live site](https://dustinzcrawford.github.io/Web-Technologies-Project2-IT-Equipment-Tracker/) and enter your email and password. There is no sign-up page, so accounts are created in the Firebase console.
2. The app looks up your role and opens the right page. Admins go to the equipment tracker, and everyone else goes to a list of their own devices.
3. Click **Log Out** at the top of the page when you are done.

### Demo accounts

| Role | Email | Password | What you see |
| --- | --- | --- | --- |
| Admin | `admin@webtech.com` | `Admin123` | The full equipment tracker |
| User (Jordan Smith) | `user@webtech.com` | `User123` | Only the devices assigned to Jordan Smith |

The user account belongs to a made-up employee named Jordan Smith. When you log in as him, you can only see the devices assigned to him, and you cannot change anything.

**Assigning a device to Jordan as an admin:** the **Assigned To** box accepts any name, but a device only shows up on Jordan's page if you type his name exactly like this:

```
Jordan Smith
```

Capital letters, spelling and the space all have to match. For example, `jordan smith` or `Jordan S.` will save without an error, but the device will not appear on his page.

**These are not real accounts.** The email addresses and passwords were made up for this demo. They do not belong to a real person or company, and they do not work anywhere except this app. They are shared here on purpose so that anyone can try it.

Everyone who logs in shares the same data, so please don't enter real information or delete other people's entries.

If you see "This account has no role set up", the account exists but has no matching document in the `users` collection.

## Authentication and security rules

Firebase Authentication checks the email and password and gives each account a unique user ID. Firestore security rules then decide what that account can read or change. Firebase enforces these rules on its own servers, so skipping the login page or editing the page's code does not get around them.

| Data | Not logged in | User | Admin |
| --- | --- | --- | --- |
| `users` | No access | Read their own record | Read all records |
| `devices` | No access | Read devices assigned to them | Read, add, update and delete |

- **Admins:** an account is an admin only if its document in `users` has the `role` set to `admin`.
- **Roles are locked:** nobody can change `users` from the app, not even an admin, so users cannot make themselves admins. Roles are set in the Firebase console.
- **Assigned devices:** a user can read a device only if its `assignedTo` value matches the `name` in their `users` document.

The Firebase API key in the code is not a password. It only tells the app which Firebase project to use, and the rules above are what protect the data.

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

Visit the live site and use a demo account above. To use your own Firebase project instead:

1. Create a Firebase project with Email/Password sign-in and Firestore turned on.
2. Replace `firebaseConfig` in all three HTML files with your project's config.
3. Add a user in Firebase Authentication, then add a matching `users` document with a `name` and `role`.
4. Set Firestore security rules that match the table above. The page redirects alone do not protect the data.
5. Serve the folder, for example with `python -m http.server`, and open `http://localhost:8000`.
