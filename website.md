# OpenSesame Reads - Developer Website Specification

This document contains the complete layout, design guidelines, page structure, and text copy for the **OpenSesame Reads** developer website. It is designed to be fully copy-pasteable so that you can easily generate the actual website in another directory (using HTML/CSS or a lightweight framework).

---

## 1. Design & Aesthetic Guidelines

* **Theme:** Light, simple, and minimalist.
* **Fonts (Google Fonts):**
  * Headings: **Outfit** (Weights: 500, 700)
  * Body Text: **Inter** (Weights: 400, 500, 600)
* **Color Palette:**
  * **Primary Accent:** Indigo (`#4f46e5` / HSL `243, 75%, 59%`) — used for buttons, links, and highlights.
  * **Accent Hover:** Darker Indigo (`#4338ca` / HSL `244, 75%, 53%`)
  * **Main Background:** Slate Light (`#f8fafc` / HSL `210, 40%, 98%`)
  * **Card Background:** Pure White (`#ffffff`)
  * **Text Color (Primary):** Slate Dark (`#0f172a` / HSL `222, 47%, 11%`)
  * **Text Color (Secondary):** Slate Gray (`#475569` / HSL `215, 25%, 40%`)
  * **Border/Divider Color:** Light Gray (`#e2e8f0` / HSL `214, 32%, 91%`)
* **Layout Style:** Clean borders, spacious layouts (generous padding/margins), subtle shadows (`box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.05), 0 2px 4px -2px rgb(0 0 0 / 0.05)`), and modern flat card interfaces.

---

## 2. File & Routing Structure

The website should consist of three main pages:
1. `index.html` (Landing Page & Support Contact)
2. `privacy.html` (Privacy Policy - required for Google Play / App Store listing)
3. `terms.html` (Terms of Service)

All pages should share a consistent, simple header navigation:
* **Logo:** OpenSesame Reads (icon + text link to Home)
* **Nav Links:** Features, Support, Privacy Policy, Terms of Service

---

## 3. Page Content & Copy

### Page 1: `index.html` (Home / Landing Page)

#### Navigation Header
* **Brand:** OpenSesame Reads
* **Links:** [Features](#features) | [Support](#support) | [Privacy Policy](privacy.html) | [Terms of Service](terms.html)

#### Hero Section
* **Headline:** Read Your Favorite Comics, Seamlessly.
* **Sub-headline:** OpenSesame Reads is a clean, modern, and lightweight comic reader designed to give you the ultimate distraction-free reading experience on your device.
* **Call to Action Button:** Download on Google Play (Placeholder badge or button linking to store page)

#### Features Section (`id="features"`)
* **Section Heading:** Designed for Comic Lovers

* **Feature 1: Universal Format Support**
  * **Icon Idea:** Document/File stack icon
  * **Title:** Read CBZ, CBR, ZIP & RAR
  * **Description:** OpenSesame Reads parses and opens your archive files instantly. No manual extraction or file conversions needed.

* **Feature 2: PDF-like Vertical Scrolling**
  * **Icon Idea:** Vertical double arrow or continuous page icon
  * **Title:** Continuous Vertical Reading
  * **Description:** Enjoy an uninterrupted reading flow. Scroll vertically through pages smoothly, just like reading a modern web article or PDF.

* **Feature 3: Normal Panel View**
  * **Icon Idea:** Book open or single panel layout icon
  * **Title:** Classic Panel View
  * **Description:** Read your comics the traditional way. Enjoy a classic page-by-page viewing layout tailored to showcase beautiful illustration panels.

* **Feature 4: Manga Mode**
  * **Icon Idea:** Arrow pointing left icon
  * **Title:** Reverse Horizontal Scrolling
  * **Description:** Love Manga? Toggle Manga Mode to enable standard right-to-left horizontal page scrolling for an authentic manga-reading experience.

* **Feature 5: Organize by Shelves**
  * **Icon Idea:** Library bookshelf icon
  * **Title:** Smart Virtual Shelves
  * **Description:** Keep your digital library organized. Easily categorize and group your downloaded comic archives into clean, custom shelves.

#### Support & Contact Section (`id="support"`)
* **Section Heading:** Get Support & Feedback
* **Sub-text:** Have a suggestion, found a bug, or need help importing your comics? Drop us an email and we'll get back to you.
* **Contact Information:**
  * **Email:** support@opensesamereads.com *(or your developer email address)*
  * **Response Time:** We aim to reply to all inquiries within 48 hours.

#### Footer
* **Copyright:** © 2026 OpenSesame Reads. All rights reserved.
* **Quick Links:** [Privacy Policy](privacy.html) | [Terms of Service](terms.html) | [Support](#support)

---

### Page 2: `privacy.html` (Privacy Policy)

#### Header
* **Brand:** OpenSesame Reads
* **Navigation Links:** [Home](index.html) | [Terms of Service](terms.html)

#### Content Text
```markdown
# Privacy Policy

**Last updated: June 24, 2026**

OpenSesame Reads ("we", "our", or "us") operates the OpenSesame Reads mobile application for Android. We are committed to protecting your privacy and ensuring you have a secure experience when using our app.

This Privacy Policy explains how we handle information when you use our application.

### 1. Information Collection and Use

OpenSesame Reads is designed to be a local utility comic reader. 

* **Local Comic Files:** The app opens, parses, and displays comic book archives (CBZ, CBR, ZIP, RAR) directly from your device's storage. We do **not** upload, transfer, copy, or store your comic files or reading progress to any external servers. All processing and storage of reading progress occur strictly on your local device.
* **Device Permissions:** To import and read your files, the app requests storage access permissions (such as via the Android Storage Access Framework). These permissions are used exclusively to locate, read, and cache the comic books you choose to open in the app.

### 2. Third-Party Services

To support development, improve stability, and provide ads, our app utilizes third-party services that may collect information used to identify you. 

These third-party providers include:

* **Google Mobile Ads (AdMob):** Used to display ads within the app. AdMob may collect and use device identifiers (such as the Android Advertising ID) to serve personalized or non-personalized ads.
* **Firebase Analytics & Crashlytics:** Used to monitor app stability, analyze usage behavior, and log crash reports. This data is fully anonymized and helps us identify and fix bugs to improve the reader's performance.

We encourage you to review the privacy policies of these third-party service providers:
* [Google Play Services Privacy Policy](https://policies.google.com/privacy)
* [AdMob Privacy Policy](https://support.google.com/admob/answer/6128543)
* [Google Analytics for Firebase Privacy Policy](https://firebase.google.com/support/privacy)

### 3. Security of Your Data

We take the security of your data seriously. Because all your comic books, files, and library layouts are stored locally on your device, their security depends on your device's overall safety. We recommend keeping your operating system updated and using security locks.

### 4. Children’s Privacy

Our services do not address anyone under the age of 13. We do not knowingly collect personally identifiable information from children. If you are a parent or guardian and you are aware that your child has provided us with personal information, please contact us so we can take necessary actions.

### 5. Changes to This Privacy Policy

We may update our Privacy Policy from time to time. We will notify you of any changes by posting the new Privacy Policy on this page. You are advised to review this Privacy Policy periodically for any changes.

### 6. Contact Us

If you have any questions or suggestions about our Privacy Policy, do not hesitate to contact us at:
* **Email:** support@opensesamereads.com
```

---

### Page 3: `terms.html` (Terms of Service)

#### Header
* **Brand:** OpenSesame Reads
* **Navigation Links:** [Home](index.html) | [Privacy Policy](privacy.html)

#### Content Text
```markdown
# Terms of Service

**Last updated: June 24, 2026**

Please read these Terms of Service ("Terms", "Terms of Service") carefully before using the OpenSesame Reads mobile application (the "Service") operated by OpenSesame Reads ("us", "we", or "our").

Your access to and use of the Service is conditioned on your acceptance of and compliance with these Terms. These Terms apply to all users and readers who access or use the Service.

### 1. Use of the App

* OpenSesame Reads is a local file viewer/reader utility. It does not provide or host any comic books, manga, or reading materials. You are solely responsible for obtaining legal copies of the files (CBZ, CBR, ZIP, RAR) that you import and read using this app.
* You agree not to use the app for any illegal purposes or to load copyrighted content that you do not own or have a legal license to view.

### 2. Intellectual Property

The application and its original content (excluding user-imported files), features, and functionality are and will remain the exclusive property of OpenSesame Reads and its licensors. The Service is protected by copyright, trademark, and other laws.

### 3. Advertising and Third-Party Links

Our app displays advertisements provided by third-party ad networks (AdMob). The Service may also contain links to third-party web sites or services that are not owned or controlled by us. 

We have no control over, and assume no responsibility for, the content, privacy policies, or practices of any third-party websites or services.

### 4. Termination

We may terminate or suspend access to our Service immediately, without prior notice or liability, for any reason whatsoever, including without limitation if you breach the Terms.

### 5. Limitation of Liability

In no event shall OpenSesame Reads, nor its developers or affiliates, be liable for any indirect, incidental, special, consequential, or punitive damages, including without limitation, loss of profits, data, use, goodwill, or other intangible losses, resulting from:
* Your access to or use of or inability to access or use the Service;
* Any content loaded, stored, or read using the Service.

The Service is provided on an "AS IS" and "AS AVAILABLE" basis, without warranties of any kind, either express or implied.

### 6. Governing Law

These Terms shall be governed and construed in accordance with the laws of your country of residence, without regard to its conflict of law provisions.

### 7. Changes

We reserve the right, at our sole discretion, to modify or replace these Terms at any time. What constitutes a material change will be determined at our sole discretion. By continuing to access or use our Service after those revisions become effective, you agree to be bound by the revised terms.

### 8. Contact Us

If you have any questions about these Terms, please contact us:
* **Email:** support@opensesamereads.com
```
