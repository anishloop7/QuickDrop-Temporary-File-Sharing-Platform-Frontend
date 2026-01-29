# QuickDrop — Temporary File Sharing Platform

QuickDrop is a lightweight temporary file-sharing service that lets users upload files and generate shareable links without requiring an account. Files expire automatically and can be cleaned up by scheduled background jobs, making the service ideal for short-lived transfers.

## Key Features
- Upload files and generate shareable links with no mandatory account creation
- Automatic file expiration and scheduled cleanup jobs
- Secure, scalable file storage via AWS S3
- REST APIs for upload, secure access, and controlled downloads
- Credit-based usage system with Razorpay Link integration for payments
- Built with React.js (frontend), Java + Spring Boot (backend), and MySQL

## Tech Stack
- Frontend: React JS
- Backend: Java, Spring Boot, REST APIs
- Storage: AWS S3
- Database: MySQL
- Payments: Razorpay Link
