# Vapes4All Firebase account setup

The static website account page is prepared to use Firebase Authentication and Cloud Firestore.

## Required Firebase Console steps
1. Create a Firebase project.
2. Add a Web app and copy its Firebase configuration into `firebase-config.js`.
3. In Authentication, enable the Email/Password provider.
4. In Firestore Database, create the database.
5. Publish the rules from `firestore.rules` in the Firestore Rules tab.
6. Add the live website domains to Authentication > Settings > Authorized domains (include `www.vapes4all.co.uk` and `vapes4all.co.uk`).

## What is implemented
- Email/password registration and sign-in.
- Email verification and password reset.
- Customer profile and delivery-address fields saved in Firestore.
- Customer records are restricted to the signed-in user's own UID and verified email.

## Not yet included
Order history is not connected. The current basket/checkout is browser-side and does not create a secure server-side order record. Order history needs a proper order submission/payment backend before it can be shown safely.

Do not switch on customer data collection until the Firestore rules are published and tested.
