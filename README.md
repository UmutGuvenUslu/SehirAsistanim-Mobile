<div align="center">

# 🏙️ Şehir Asistanım (Flutter)

**Vatandaşlar ve şehir sakinleri için akıllı navigasyon, yerel hizmet rehberi ve dinamik belediye/şehir etkileşimi sunan modern mobil asistan.**

[![Build Status](https://img.shields.io/badge/Build-Passing-brightgreen?style=for-the-badge)](https://github.com/UmutGuvenUslu/sehirasistani-flutter/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)
[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev/)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen.svg?style=for-the-badge)](CONTRIBUTING.md)
[![GitHub Stars](https://img.shields.io/github/stars/UmutGuvenUslu/sehirasistani-flutter?style=for-the-badge&color=blue)](https://github.com/UmutGuvenUslu/sehirasistani-flutter/stargazers)

<p align="center">
  <a href="#-neden-şehir-asistanım">Neden Şehir Asistanım?</a> •
  <a href="#-uygulama-mimari-akışı-architecture-flow">Mimari Akış</a> •
  <a href="#-vatandaş-talep--bildirim-akış-şeması-issue-reporting-flow">Talep Akışı</a> •
  <a href="#-harita-ve-lokasyon-işleme-akışı-gis--maps-flow">Harita Akışı</a> •
  <a href="#-temel-özellikler">Özellikler</a> •
  <a href="#-kurulum-ve-çalıştırma">Kurulum</a> •
  <a href="#-proje-dizin-yapısı">Dizin Yapısı</a>
</p>

</div>

---

## 🎯 Neden Şehir Asistanım?

> **Problem:** Şehir yaşamının karmaşasında yerel hizmetleri bulmak, etkinlikleri takip etmek ve belediye/şehir hizmetlerine yönelik talep veya sorun bildirimlerini iletmek parçalanmış ve verimsiz bir süreçtir. Merkezi ve harita tabanlı bir platform olmadan vatandaşların şehirle etkileşimi kopuk kalır.

**Çözüm:** **Şehir Asistanım**, Flutter ile geliştirilmiş hepsi bir arada bir kentsel yaşam asistanıdır. Temel şehir bilgilerini merkezileştirir, akıllı harita navigasyonu sunar, konum tabanlı talep/şikayet bildirimini kolaylaştırır ve vatandaşın şehirle bağını güçlendirir.

---

## 🧠 Uygulama Mimari Akışı (Architecture Flow)

Uygulamanın katmanlar arası veri iletimi ve durum yönetimi (State Management) mimarisi:

```mermaid
flowchart TD
    subgraph UI_Katmanı["📱 Sunum Katmanı (Presentation)"]
        A[Home / Map / Profile Views]
        B[Custom Widgets & Map Overlays]
    end

    subgraph State_Katmanı["🧠 Durum Yönetimi (State Management)"]
        C[Provider / ChangeNotifiers]
        C1[LocationProvider]
        C2[EventProvider]
        C3[ReportProvider]
    end

    subgraph Servis_Katmanı["⚙️ Servis & Veri Katmanı (Data & Services)"]
        D[CityApiService / Dio]
        E[LocationService / Geolocator]
        F[AuthRepository / Firebase]
        G[LocalStorage / Hive / SharedPrefs]
    end

    subgraph Backend_Katmanı["🌐 Dış Servisler & API"]
        H[(City REST API / Node-RED / PostGIS)]
        I[Google Maps API]
        J[Firebase Auth & Firestore]
    end

    A <--> C
    B <--> C
    C --> C1 & C2 & C3
    C1 <--> E
    C2 <--> D
    C3 <--> D & G
    D <--> H
    E <--> I
    F <--> J
```

---

## 📋 Vatandaş Talep / Bildirim Akış Şeması (Issue Reporting Flow)

Vatandaşın konum tabanlı talep, arıza veya şikayet bildiriminin sisteme işlenme adımları:

```mermaid
flowchart TD
    Start([👤 Kullanıcı 'Sorun Bildir' Butonuna Basar]) --> LocCheck{📍 Konum İzni Var mı?}
    
    LocCheck -- Hayır --> ReqLoc[Konum İzni İste]
    ReqLoc --> LocGranted{İzin Verildi mi?}
    LocGranted -- Hayır --> ManualPin[Haritadan Manuel Konum Seç]
    LocGranted -- Evet --> AutoGPS[GPS ile Mevcut Konumu Al]
    
    LocCheck -- Evet --> AutoGPS
    
    AutoGPS --> FormFill[Fotoğraf Ekle, Kategori Seç & Açıklama Yaz]
    ManualPin --> FormFill
    
    FormFill --> NetCheck{📶 İnternet Bağlantısı Var mı?}
    
    NetCheck -- Evet --> SendAPI[City API'ye POST İsteği Gönder]
    SendAPI --> SuccessModal[✅ Talep Numarası ve Başarı Bildirimi Göster]
    
    NetCheck -- Hayır --> CacheLocal[💾 Veriyi Yerel Hafızaya Kaydet / Offline Queue]
    CacheLocal --> SyncWait[Bağlantı Kurulduğunda Otomatik Senkronize Et]
    SyncWait --> SendAPI
    
    SuccessModal --> End([🏁 İşlem Tamamlandı])
```

---

## 🗺️ Harita ve Lokasyon İşleme Akışı (GIS & Maps Flow)

Harita üzerindeki dinamik filtreleme, rota ve marker yükleme akışı:

```mermaid
flowchart LR
    A[📱 MapScreen Açılır] --> B[📍 Cihaz Koordinatları Alınır]
    B --> C[🗺️ Harita Kamerası Odaklanır]
    C --> D[🌐 Bounding Box / Radius API Sorgusu]
    D --> E[📦 JSON Verisi Gelir: Eczaneler, Etkinlikler, Talepler]
    E --> F[📍 Özel İkonlu Marker'lar Haritaya Eklenir]
    F --> G{Kullanıcı Bir Marker'a Tıkladı mı?}
    G -- Evet --> H[📄 Alt Bilgi Kartı / BottomSheet Açılır]
    H --> I[🧭 'Yol Tarifi Al' Butonu ile Rota Çizilir]
    G -- Hayır --> J[Haritayı Keşfetmeye Devam Et]
```

---

## ✨ Temel Özellikler

* 🗺️ **Akıllı Şehir Haritası & Navigasyon:** Canlı yönlendirmeler, toplu taşıma noktaları ve optimize edilmiş rotalar.
* 📍 **Konum Tabanlı Talep & Sorun Bildirimi:** Fotoğraf ve GPS koordinatıyla anlık sorun/talep iletme.
* 🗓️ **Etkinlik Keşfi ve Hatırlatıcılar:** Şehirdeki kültürel aktiviteler, konserler ve buluşmalar için anlık bildirimler.
* 💊 **Nöbetçi Hizmetler & Rehber:** Nöbetçi eczaneler, resmi kurumlar ve acil noktaların anlık listesi.
* 💬 **Topluluk & Vatandaş Etkileşimi:** Şehir sakinlerinin geri bildirim paylaşabildiği dinamik yapı.
* 📶 **Offline Desteği:** Bağlantı koptuğunda verileri yerel kuyruğa alma ve internet gelince iletme.

---

## 🛠️ Teknik Altyapı & Kütüphaneler

| Teknoloji / Paket | Kullanım Amacı | Temel Avantaj |
| :--- | :--- | :--- |
| **Flutter** | Çapraz Platform UI Çerçevesi | Tek kod tabanı ile hızlı ve akıcı performans |
| **Dart** | Programlama Dili | Güçlü tip güvenliği ve optimize edilmiş derleme |
| **Provider** | Durum Yönetimi (State Management) | Hafif, reaktif ve test edilebilir durum akışı |
| **Google Maps API** | Harita & Konum Servisleri | Hassas GPS takibi, özel markerlar ve rota çizimi |
| **Dio** | HTTP İstemcisi | Gelişmiş ağ istekleri, interceptor ve hata yönetimi |
| **Firebase** | BaaS Altyapısı | Kimlik doğrulama (Auth) ve bildirim altyapısı |

---

## 📂 Proje Dizin Yapısı

```plaintext
sehirasistani-flutter/
├── 📄 LICENSE
├── 📄 README.md
└── 📁 proje/
    ├── 📁 android/                       # Android platform yapılandırmaları
    ├── 📁 ios/                           # iOS platform yapılandırmaları
    ├── 📁 lib/                           # Flutter kaynak kodları
    │   ├── 📄 main.dart                  # Uygulama giriş noktası
    │   └── 📁 src/
    │       ├── 📁 api/                   # API servisleri ve HTTP istemcisi
    │       │   └── 📄 city_api.dart
    │       ├── 📁 auth/                  # Kimlik doğrulama yönetimi
    │       │   └── 📄 auth_repository.dart
    │       ├── 📁 models/                # Veri modelleri (Event, Place, Report vb.)
    │       │   ├── 📄 event_model.dart
    │       │   └── 📄 place_model.dart
    │       ├── 📁 providers/             # State Management sağlayıcıları
    │       │   ├── 📄 event_provider.dart
    │       │   └── 📄 location_provider.dart
    │       ├── 📁 services/              # Harita, GPS ve bildirim servisleri
    │       │   ├── 📄 location_service.dart
    │       │   └── 📄 notification_service.dart
    │       ├── 📁 views/                 # Ekranlar (Home, Map, Report, Settings)
    │       │   ├── 📄 home_screen.dart
    │       │   ├── 📄 map_screen.dart
    │       │   └── 📄 settings_screen.dart
    │       ├── 📁 widgets/               # Yeniden kullanılabilir UI bileşenleri
    │       │   └── 📄 custom_app_bar.dart
    │       └── 📁 utils/                 # Sabitler ve yardımcı fonksiyonlar
    │           └── 📄 app_constants.dart
    ├── 📁 test/                          # Widget ve birim testleri
    ├── 📁 web/                           # Web derleme dosyaları
    ├── 📄 pubspec.yaml                   # Proje bağımlılıkları ve varlıklar
    └── 📄 pubspec.lock
```

---

## 🚀 Kurulum ve Çalıştırma

### Gereksinimler

* **Flutter SDK:** Sürüm 3.x veya üzeri ([Flutter İndir](https://docs.flutter.dev/get-started/install))
* **Dart SDK:** Flutter ile birlikte gelir.
* **IDE:** Android Studio veya VS Code (Flutter & Dart eklentileri ile)
* **Git:** [Git İndir](https://git-scm.com/downloads)

---

### Kurulum Adımları

1. **Repoyu Klonlayın:**
   ```bash
   git clone [https://github.com/UmutGuvenUslu/sehirasistani-flutter.git](https://github.com/UmutGuvenUslu/sehirasistani-flutter.git)
   ```

2. **Proje Dizinine Geçin:**
   ```bash
   cd sehirasistani-flutter/proje
   ```

3. **Bağımlılıkları Yükleyin:**
   ```bash
   flutter pub get
   ```

4. **Uygulamayı Başlatın:**
   ```bash
   # Bağlı bir cihaz veya emülatörde çalıştırma
   flutter run
   ```

---

## 🤝 Katkıda Bulunma

Projeye katkıda bulunmak için:

1. Repoyu Fork'layın (`Fork`)
2. Yeni bir özellik dalı açın (`git checkout -b feature/YeniOzellik`)
3. Değişikliklerinizi commit edin (`git commit -m 'feat: Yeni harita filtresi eklendi'`)
4. Dalınıza push yapın (`git push origin feature/YeniOzellik`)
5. Bir **Pull Request** açın

---

<div align="center">

Geliştirici: **[Umut Güven Uslu](https://github.com/UmutGuvenUslu)**

⭐ Projeyi beğendiyseniz yıldız vermeyi unutmayın!

</div>
