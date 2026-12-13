ELEVATE-SDE-Task-1 — CredVault

Certificate Issuing & Verification Platform

CredVault is a frontend prototype of a digital certificate issuing and verification platform. Citizens can request certificates, track their applications, and verify certificates. Admins can manage applications and issued certificates.

Live Demo

"Open CredVault Website" (https://akashkumar09052007-cmyk.github.io/ELEVATE-SDE-TASK-2/)

Tech Stack

- HTML5
- CSS3
- JavaScript (Vanilla JavaScript)
- GitHub Pages

Features

- Home page with navigation.
- Certificate request form with basic validation.
- Automatic Application ID generation.
- Application tracking by Application ID.
- Public certificate verification by Certificate ID.
- Admin login with demo credentials.
- Admin application management.
- Issue and Reject application actions.
- Certificate management.
- Revoke issued certificates.
- Dummy data for frontend demonstration.

Pages

Route| Page
"/"| Home
"#/request"| Request Certificate
"#/track"| Track Application
"#/verify"| Verify Certificate
"#/admin-login"| Admin Login
"#/admin-applications"| Applications
"#/admin-certificates"| Certificates

Admin Login

- Username: admin
- Password: admin

Demo Data

Application IDs:

- APP-0001
- APP-0002
- APP-0003

Certificate IDs:

- CERT-0001 — Valid
- CERT-0002 — Revoked

## Screenshots

### 1. Home Page
![Home Page](home.png)

### 2. Request Certificate
![Request Certificate](request.png)

### 3. Track Application
![Track Application](track.png)

### 4. Verify Certificate
![Verify Certificate](verify.png)

### 5. Admin Login
![Admin Login](admin-login.png)

### 6. Admin Applications
![Admin Applications](admin-applications.png)

### 7. Admin Certificates
![Admin Certificates](admin-certificates.png)
Project Structure

ELEVATE-SDE-TASK-2/
│
├── index.html
├── style.css
├── script.js
├── README.md
│
├── home.png
├── request.png
├── track.png
├── verify.png
├── admin-login.png
├── admin-applications.png
└── admin-certificates.png

How to Run

1. Download or clone this repository.
2. Open the project folder.
3. Open "index.html" in a web browser.

No backend or database is required.

Data Handling

This project currently uses in-memory JavaScript dummy data. Data changes are temporary and may reset when the page is refreshed.

Future Scope

- Backend and database integration.
- Secure admin authentication.
- Permanent application storage.
- Digital certificate generation and download.

Internship Task

Program: ELEVATE SDE Internship
Task: Task 2 — Frontend Development
Project: Certificate Issuing & Verification Platform
