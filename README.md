# 🏙️ Şehir Asistanım – Mobil Arayüz Prototipi

Vatandaşların şehirdeki sorunları harita üzerinden bildirmesini hedefleyen Şehir Asistanım'ın Flutter ile yazılmış mobil arayüz prototipi.

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.8+-0175C2?logo=dart&logoColor=white)

> **Durum:** Prototip. Ekranlar örnek verilerle çalışır; henüz bir API'ye bağlı değildir ve bildirim gönderme, fotoğraf yükleme ile yapay zekâ analizi yalnızca arayüz olarak gösterilir.

## Ekranlar

- **Ana sayfa:** özet kartları, hızlı bildirim kategorileri ve son bildirimler
- **Harita:** OpenStreetMap üzerinde örnek bildirimler, yakınlaştırma ve ayrıntı kartı
- **Sorun bildir:** fotoğraf, kategori, konum ve açıklama formu
- **Bildirimler** ve **Profil**

Cihazın gerçek konumu, izin verildiğinde haritada kullanılır.

## Kullanılan paketler

| Paket | Kullanım |
| :--- | :--- |
| `flutter_map` | Harita |
| `latlong2` | Koordinatlar |
| `geolocator` | Konum izni ve cihaz konumu |

## Kurulum

[Flutter SDK](https://docs.flutter.dev/get-started/install) (Dart 3.8.1 veya üzeri) gerekir.

```bash
git clone https://github.com/UmutGuvenUslu/sehirasistani-flutter.git
cd sehirasistani-flutter/proje
flutter pub get
flutter run
```

## Proje yapısı

```text
proje/lib/
├── main.dart            Uygulama girişi ve tema
├── main_wrapper.dart    Alt menü ve sayfa geçişleri
├── constants.dart       Ortak sabitler
├── screens/             Ekranlar
└── widgets/             Tekrar kullanılan bileşenler
```

## İlgili projeler

- [Web arayüzü (React)](https://github.com/UmutGuvenUslu/SehirAsistanim-Frontend)
- [Backend (ASP.NET Core)](https://github.com/UmutGuvenUslu/SehirAsistani-Backend)
