# 📱 Flutter Course App

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-3.0+-02569B?style=for-the-badge&logo=flutter&logoColor=white" />
  <img src="https://img.shields.io/badge/Dart-3.0+-0175C2?style=for-the-badge&logo=dart&logoColor=white" />
  <img src="https://img.shields.io/badge/Version-1.0.0-success?style=for-the-badge" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" />
</p>

---

## 👨‍🎓 Student Information

| Field       | Details              |
|-------------|----------------------|
| **Name**    | Zohaib Shamim        |
| **Roll No** | SE221007             |
| **Course**  | Mobile App Development |
| **Semester**| 6th                  |

---

## 📖 Project Overview

A fully functional Flutter mobile application for course management, featuring user authentication, a subject dashboard, and detailed course views. Built with clean architecture principles, a reusable validator class, enums for categorical values, and a dedicated controller layer that separates business logic from the UI.

---

## ✨ Features

- **🔐 Secure Registration** — Full-form validation with real-time password strength feedback
- **🔑 User Login** — Email/password authentication with show/hide toggle and remember-me session persistence
- **🏠 Dashboard** — Personalized greeting, avatar with initials, and dynamic subject listing
- **📚 Course Details** — Rich detail view with schedule, description, and learning objectives per subject
- **📦 Session Persistence** — Remember Me stores login state across app restarts using SharedPreferences
- **🎨 Clean Material Design** — Consistent theming with custom color palette and card-based UI
- **✅ Real-time Validation** — Submit buttons stay disabled until all fields pass validation

---

## 🏗️ Architecture

```
lib/
├── main.dart                        # App entry point, session restore logic
│
├── controllers/
│   └── auth_controller.dart         # Authentication business logic (ChangeNotifier)
│
├── enums/
│   └── app_enums.dart               # Gender, AuthState, ValidationState enums
│
├── models/
│   ├── user_model.dart              # User data model with toMap/fromMap
│   └── subject_model.dart           # Subject model with default course data
│
├── screens/
│   ├── login_screen.dart            # Login UI
│   ├── registration_screen.dart     # Registration UI with strength checker
│   ├── dashboard_screen.dart        # Dashboard with subject list
│   └── detail_screen.dart           # Course detail with collapsible banner
│
└── utils/
    ├── validators.dart              # Reusable Validators class + PasswordRequirement
    └── app_theme.dart               # Centralized ThemeData and color constants
```

### Design Decisions

| Concern | Solution |
|---|---|
| Business logic | `AuthController extends ChangeNotifier` — fully decoupled from UI |
| Categorical values | `Gender` and `AuthState` enums used throughout |
| Validation | Static `Validators` utility class; zero UI code in validators |
| Session | `SharedPreferences` for remember-me persistence |
| State updates | `ListenableBuilder` for reactive UI without third-party state libraries |

---

## 📱 Screens

### 1. Registration Screen
- First name, last name, email, gender dropdown, password, confirm password
- Real-time password requirements checklist (length, uppercase, special character)
- Submit button disabled until all fields are valid
- On success → shows a confirmation SnackBar and navigates back to Login

### 2. Login Screen
- Email + password with show/hide eye icon
- Remember Me checkbox persists session via SharedPreferences
- Validates credentials against registered user; shows error SnackBar on failure
- On success → navigates to Dashboard and passes user data

### 3. Dashboard Screen
- Custom SliverAppBar with gradient, user avatar (initials), full name, email, and gender badge
- Stats chips (enrolled count, semester)
- Dynamic list of 3 subjects; each card shows icon, name, timing, and day
- Tap → navigates to Detail Screen with selected subject data
- Logout button with confirmation dialog → clears session and returns to Login

### 4. Detail Screen
- Collapsible SliverAppBar with colour-coded gradient banner per subject
- Schedule card (days + time)
- Course Overview card (rich description)
- What You'll Learn card (bullet list of topics)

---

## 🔐 Validation Rules

| Field | Rule |
|---|---|
| First / Last Name | Required, minimum 2 characters |
| Email | Required, must match standard email regex |
| Password | Min 6 chars · ≥1 uppercase · ≥1 special character |
| Confirm Password | Must exactly match Password field |
| Gender | Must select an option from dropdown |

---

## 📚 Subjects

| # | Subject | Days | Time |
|---|---------|------|------|
| 1 | Mobile App Development | Mon & Wed | 9:00 AM – 10:30 AM |
| 2 | Software Re-engineering | Tue & Thu | 11:00 AM – 12:30 PM |
| 3 | Management Information Systems | Friday | 2:00 PM – 5:00 PM |

---

## 📦 Dependencies

```yaml
dependencies:
  flutter:
    sdk: flutter
  shared_preferences: ^2.2.2   # Session persistence
  cupertino_icons: ^1.0.2
```

No additional state management libraries — uses Flutter's built-in `ChangeNotifier` + `ListenableBuilder`.

---

## 🚀 Getting Started

### Prerequisites

- Flutter SDK ≥ 3.0.0
- Dart SDK ≥ 3.0.0
- Android Studio or VS Code with Flutter & Dart extensions
- Android Emulator (API 21+) or iOS Simulator (iOS 13+)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/yourusername/flutter_course_app.git
cd flutter_course_app

# 2. Install dependencies
flutter pub get

# 3. Run the app
flutter run
```

### First-Time Use

1. Open the app → you will see the **Login Screen**
2. Tap **Register** to create a new account
3. Fill in all fields and tap **Create Account**
4. You will be redirected to the Login Screen with a success message
5. Log in with your registered email and password
6. Enable **Remember Me** to stay signed in across restarts

---

## 🔧 Git Setup

```bash
# Initialise and push to GitHub
git init
git add .
git commit -m "Initial commit: Flutter Course App — SE221007"
git branch -M main
git remote add origin https://github.com/yourusername/flutter_course_app.git
git push -u origin main

# Subsequent updates
git add .
git commit -m "Describe your changes here"
git push
```

---

## 📂 Assets

Place the following in `assets/images/` (create directory if absent):

| File | Used For |
|---|---|
| `banner.png` | Default course banner fallback |
| `2045.jpg` | Mobile App Development hero |

The app renders colour-coded gradient banners even without image assets — no crashes if files are missing.

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/YourFeature`
3. Commit: `git commit -m "Add YourFeature"`
4. Push: `git push origin feature/YourFeature`
5. Open a Pull Request

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for details.

---

<p align="center">Made with ❤️ by <strong>Zohaib Shamim</strong> · SE221007</p>
