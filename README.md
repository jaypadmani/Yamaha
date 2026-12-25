<div align="center">

# Yamaha Admin

**An Android admin app for managing a motorcycle showroom's bikes, parts, stock and sales.**

![Platform](https://img.shields.io/badge/Platform-Android-3DDC84)
![Language](https://img.shields.io/badge/Language-Java-ED8B00)
![Backend](https://img.shields.io/badge/Backend-Firebase-FFCA28?logo=firebase&logoColor=black)
![Min SDK](https://img.shields.io/badge/Min%20SDK-21-blue)

</div>

## About

Yamaha Admin helps showroom staff keep records in one place. Staff sign in, open a section from the dashboard or side menu, and add or view entries stored in Firebase.

This is a student project and is not affiliated with Yamaha.

## Features

- **Staff sign-in** with password reset by email
- **Bikes:** add motorcycles and scooters with details, price and photo
- **Parts and accessories:** separate lists for models such as R15 V4, MT-15, FZ-S FI, FZ-X, Fascino, Aerox and RayZR
- **Stock:** record item name, quantity, price and date
- **Sales:** save customer and sale details with a photo
- **Users:** add, update and remove customer records
- **Dashboard and side menu** for quick access

## Tech stack

| Area | Used |
|---|---|
| Language | Java 8 |
| Interface | XML layouts, Material Components, Navigation Drawer |
| Sign-in | Firebase Authentication |
| Data and photos | Firebase Realtime Database, Firebase Storage |
| Images and animation | Picasso, CircleImageView, Lottie |
| Build | Gradle 7.0.2, Android Gradle Plugin 7.0.0 |

## Getting started

**You need:** Android Studio, JDK 11, Android SDK 32, and an emulator or phone running Android 5.0 or later.

1. Clone the repository:

   ```bash
   git clone https://github.com/jaypadmani/Yamaha.git
   ```

2. Create a Firebase project with Authentication, Realtime Database and Storage turned on.
3. Replace `app/google-services.json` with the file from your Firebase project.
4. Add a staff account under Authentication in Firebase.
5. Open the project in Android Studio, let Gradle sync, then press **Run**.

## Project structure

```text
app/src/main/java/com/krish/yamaha_admin/
├── Bike/       Bike list and add screen
├── Login/      Sign-in and password reset
├── Parts/      Parts for each model
├── Payment/    Payment screen
├── Sales/      Sales records
├── Stock/      Stock records
├── User/       Customer records
└── MainActivity.java
```

## Contributing

Ideas, bug reports and pull requests are welcome.
