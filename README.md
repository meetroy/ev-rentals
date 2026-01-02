# HUM – EV Rentals Marketplace 🔋
*A comprehensive 3-module ecosystem for the electric vehicle rental market.*

## 🌟 Key Engineering Achievements
- **Persistent Tracking:** Engineered a background service for **live location tracking** that remains active even if the application is killed by the OS.
- **Automated KYC:** Integrated **Cashfree Verification Suite** to automate identity verification (DL & Aadhaar), reducing onboarding friction.
- **Geospatial Visualization:** Implemented full-day route history using **Polyline** for partner-side monitoring.

## 🏗 Architecture & Tech Stack
- **Architecture:** MVVM with Provider for scalable state management.
- **Backend:** Firebase (Firestore for data, FCM for real-time notifications).
- **Payment Gateway:** Easebuzz for secure booking and security deposits.
