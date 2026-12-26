# MFA Global Mart — website starter

This is a responsive bilingual storefront starter for MFA Global Mart.

## Included
- Product catalogue, category filters and search
- Shopping cart saved in the browser
- Checkout form with bKash / Bank Transfer / Cash on Delivery selection
- WhatsApp order handoff to 01517834156
- Firebase email/password registration and login (after configuration)
- Firestore product collection and admin product form (after configuration)
- Mobile-friendly layout

## Important limitations
- Firebase web configuration and the supplied admin UID have been inserted in this package.
- Product demo items are sample content. Replace them with your real products and image URLs.
- This starter records a submitted order in Firestore, then opens WhatsApp. The customer must press Send in WhatsApp.
- The order-history area is a starter placeholder, not a complete customer order-history implementation.
- Do not publish until Firestore security rules and the admin UID have been configured and tested.
- Do not collect card details in this website. Use a properly approved payment gateway if you later add online payments.

## Step 1 — Create Firebase project
1. Visit https://console.firebase.google.com/ and sign in with your Gmail.
2. Click Add project. Name it `mfa-global-mart`.
3. In Project Overview, add a Web app (`</>` icon). Register it as `MFA Global Mart`.
4. Copy the Firebase web configuration shown by Firebase.
5. In Authentication > Sign-in method, enable Email/Password.
6. In Firestore Database, create a database. Start in production mode.
7. Firebase web configuration is already inserted in `index.html`.

## Step 2 — Set your admin account
1. Run the site locally or publish it temporarily.
2. Use the website's Login button to create your own account.
3. In Firebase Console > Authentication > Users, copy your account's UID.
4. The admin UID supplied for this setup is already inserted in `ADMIN_UIDS` in `index.html`.
5. The supplied admin UID is already inserted in `firestore.rules`.
6. Publish the Firestore rules from Firebase Console > Firestore Database > Rules.

## Step 3 — Publish free with GitHub Pages
1. Create/sign in to https://github.com/.
2. Create a public repository named `mfa-global-mart`.
3. Upload `index.html` to the repository root.
4. Open Settings > Pages.
5. Under Build and deployment, choose Deploy from a branch; select `main` and `/ (root)`, then Save.
6. GitHub will provide a free address similar to `https://YOUR-USERNAME.github.io/mfa-global-mart/`.
7. In Firebase Authentication > Settings > Authorized domains, add `YOUR-USERNAME.github.io`.

## Step 4 — Add real products
After Firebase is connected and your account UID is an admin:
1. Sign in to the site with your admin account.
2. The Admin Dashboard appears below the About section.
3. Enter product name, price in BDT, category, image URL (https), and description.
4. Click Save Product.

## Step 5 — Test before sharing
- Create a customer account using a second email.
- Log in and out.
- Add products to cart and change quantities.
- Complete a test checkout and confirm the WhatsApp message details.
- Confirm that a customer cannot see the Admin Dashboard.
- Confirm that only the admin can add products.
- Test on a mobile phone.

## Free-tier notes
GitHub Pages hosting and Firebase Spark have free usage limits and terms. Free service availability and quotas can change. A custom `.com` domain, paid features, payment-gateway fees, or usage above free quotas may cost money.
