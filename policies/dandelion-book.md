# Privacy Policy for Dandelion Book

**Last updated:** December 27, 2026  
**Developer:** Goldfinch  
**Contact:** adamlaurajacob@gmail.com  
**Published URL:** https://goldfinch-greenfinch.github.io/app-ops/dandelion-book/

Dandelion Book is a parent-owned memory and milestone organiser designed to help parents and carers capture, organise, and celebrate their children's creative milestones — such as drawings, crafts, LEGO builds, schoolwork, and favourite books.

Dandelion Book is intended for **parents and adult carers (18+)**. Children do not create accounts or sign in to the app.

---

## 1. Information We Collect

### Account Information (Google Sign-In / Firebase Authentication)
When a parent signs in with Google, we receive and store:
- Your **Google email address**, **display name**, and a unique **Firebase user ID (UID)**.

This is used strictly to authenticate your account and isolate your private family library so only you can access it.

### Family & Milestone Data (Google Cloud Firestore)
Information you choose to enter in the app is stored privately under your parent account:
- Family display name and parent display name
- Managed child profiles (first name or nickname, date of birth used to calculate age-at-capture, avatar icon, and colour)
- Milestone metadata (titles, categories, summaries, tags, themes, dates, and favourite flags)
- Saved printable Photo Book drafts

### Photos & Media (Cloudflare R2 & On-Device Storage)
When you capture a photo or share an image into Dandelion Book:
- Originals and thumbnails are uploaded securely to private **Cloudflare R2** storage scoped strictly to your parent UID and accessed only via short-lived (15-minute) authenticated URLs.
- Copies may also be cached locally on your device for fast offline viewing.

### AI Categorisation & Book Assistant (OpenRouter)
When you capture a milestone or use the optional Photo Book assistant:
- The milestone image (or book draft text) is sent securely via our backend proxy to an AI vision/language model (via **OpenRouter**) solely to suggest a title, category, summary, tags, or book caption.
- We do **not** sell your data or use your photos for advertising.

---

## 2. Permissions We Request
- **Camera (optional):** Used only when you choose to take a photo of a creation inside the app.
- **Internet / Network State:** Used to sign in, sync your private family library, store photos, and run AI categorisation.

---

## 3. No Ads or Third-Party Ad Tracking
- **No advertising:** Dandelion Book contains no adverts and no advertising SDKs.
- **No data selling:** We never sell, rent, or trade your personal information or family photos to third parties.

---

## 4. Children's Privacy
Dandelion Book is built for parents and carers to archive their family's memories. Child profiles are managed exclusively by the signed-in parent account — children do not have logins, public profiles, or social features. All family data is private to the owning parent account.

---

## 5. Data Retention & Account Deletion
You are in full control of your data:
- **In-app deletion:** You can edit or delete individual milestones, child profiles, or Photo Book drafts directly inside Dandelion Book at any time.
- **Full account & cloud data deletion:** To permanently delete your parent account and all associated cloud data (Firebase Auth account, Firestore records, and Cloudflare R2 photos), email **adamlaurajacob@gmail.com** from your registered email address with the subject **"Delete Dandelion Book Account"**. We will complete deletion within 14 days and confirm by email.
- **Local data:** Uninstalling Dandelion Book removes all locally cached data from your device (subject to your Android device backup settings).

---

## 6. Changes to This Policy
If we update how Dandelion Book handles data, we will update this Privacy Policy and its "Last updated" date before those changes take effect.

---

## 7. Contact Us
If you have any questions about this Privacy Policy or your family's data, please email **adamlaurajacob@gmail.com**.
