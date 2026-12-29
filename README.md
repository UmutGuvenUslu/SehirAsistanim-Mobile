# Şehir Asistanım – Mobile Prototype

A Flutter prototype of the mobile interface for Şehir Asistanım ("My City Assistant"), a platform where citizens report problems in their city on a map.

> **Status:** Prototype. The screens run on sample data and are not connected to an API yet. Submitting a report, uploading a photo and the AI analysis exist only as interface.

## Screens

- **Home:** summary cards, quick report categories and recent reports
- **Map:** sample reports on OpenStreetMap, with zoom and a detail card
- **Report an issue:** a form with photo, category, location and description
- **Notifications** and **Profile**

The map uses the device's real location if permission is given.

## Packages

| Package | Used for |
| :--- | :--- |
| `flutter_map` | Map |
| `latlong2` | Coordinates |
| `geolocator` | Location permission and device location |

## Getting started

You need the [Flutter SDK](https://docs.flutter.dev/get-started/install) with Dart 3.8.1 or later.

```bash
git clone https://github.com/UmutGuvenUslu/SehirAsistanim-Mobile.git
cd SehirAsistanim-Mobile/proje
flutter pub get
flutter run
```

## Project structure

```text
proje/lib/
├── main.dart            Entry point and theme
├── main_wrapper.dart    Bottom navigation and page switching
├── constants.dart       Shared constants
├── screens/             Screens
└── widgets/             Reusable widgets
```

## Related projects

- [Web app (React)](https://github.com/UmutGuvenUslu/SehirAsistanim-Frontend)
- [Backend (ASP.NET Core)](https://github.com/UmutGuvenUslu/SehirAsistani-Backend)

## License

The source code is available under the [MIT License](LICENSE).
