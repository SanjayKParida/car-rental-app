# 🚗 Car Rental App

A cross-platform **car rental application built with Flutter**, designed to allow users to browse available cars, manage bookings, and view pickup locations using map integration.  
The project follows **Clean Architecture** principles with **Bloc** for scalable and maintainable state management.

---

## ✨ Features

- Browse available cars with basic details
- Book and manage car rentals
- Location-based pickup and drop-off visualization
- Secure user authentication
- Clean and modular app structure for easy scalability

---

## 🛠 Tech Stack

**Frontend**
- Flutter
- Dart
- Bloc (State Management)
- Clean Architecture

**Backend / Services**
- Firebase Authentication
- Cloud Firestore

**Maps**
- OpenStreetMap (for location visualization)

---

## 🧱 Architecture

The application follows **Clean Architecture**, separating concerns into:
- Presentation (UI & Bloc)
- Domain (business logic)
- Data (repositories & services)

This improves:
- Testability
- Maintainability
- Feature scalability

---

## 📍 Map Integration

OpenStreetMap is used to display pickup and drop-off locations, helping users visualize rental locations and plan bookings more effectively.

---

## 🚀 Getting Started

1. Clone the repository  
   ```bash
   git clone https://github.com/SanjayKParida/car-rental-app.git
   
1. Install dependencies  
   ```bash
   flutter pub get

1. Run the app  
   ```bash
   flutter run

