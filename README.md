# Stateful Widget

Proyek contoh Flutter untuk mempelajari konsep **StatefulWidget** dan pengelolaan state dengan `setState()`.

Aplikasi menampilkan sebuah teks di tengah layar dan tombol **"Perbesar"**. Saat tombol ditekan, ukuran font teks berubah dari `16.0` menjadi `32.0` dan UI diperbarui secara otomatis.

<img width="248" height="322" alt="Screenshot 2026-12-03 151021" src="https://github.com/user-attachments/assets/33df1860-1b63-4a7a-96db-0541e587352f" />


## Fitur

- Menampilkan teks dari parameter `text` pada widget kustom `BiggerText`
- Tombol "Perbesar" yang mengubah ukuran teks melalui `setState()`
- Demonstrasi perbedaan `StatelessWidget` (`MyApp`) dan `StatefulWidget` (`BiggerText`)

## Konsep yang Dipelajari

| Konsep | Penjelasan |
| --- | --- |
| `StatelessWidget` | Widget yang tidak memiliki state internal, contohnya `MyApp` |
| `StatefulWidget` | Widget yang memiliki state dan dapat berubah, contohnya `BiggerText` |
| `State` | Kelas `_BiggerTextState` yang menyimpan data `_textSize` |
| `setState()` | Memberi tahu framework bahwa state berubah sehingga widget di-render ulang |

Alur perubahan state:

```
Tombol ditekan -> setState() -> _textSize berubah -> build() dipanggil ulang -> teks diperbesar
```

## Struktur Proyek

```
lib/
  main.dart        # Entry point aplikasi dan widget BiggerText
test/
  widget_test.dart # Widget test bawaan template
pubspec.yaml       # Dependensi dan konfigurasi proyek
```

## Prasyarat

- [Flutter SDK](https://docs.flutter.dev/get-started/install) (Dart SDK `^3.14.0`)
- Editor: Android Studio, VS Code, atau IntelliJ IDEA dengan plugin Flutter

Cek instalasi:

```bash
flutter doctor
```

## Menjalankan Aplikasi

```bash
# Ambil dependensi
flutter pub get

# Jalankan di perangkat/emulator yang terdeteksi
flutter run

# Jalankan di browser (Chrome)
flutter run -d chrome

# Jalankan di Windows
flutter run -d windows
```

## Menjalankan Test

```bash
flutter test
```

> Catatan: `widget_test.dart` masih berisi test template (counter) dan belum disesuaikan dengan `BiggerText`, sehingga test tersebut akan gagal. Sesuaikan test agar mencari teks `"Hello Gilang! - Stateful Widget"` dan tombol `"Perbesar"` jika ingin menggunakannya.

## Analisis Kode

```bash
flutter analyze
```

## Dependensi

- `flutter` (SDK)
- `material_ui` `^1.1.0`
- `cupertino_icons` `^1.0.8`
- `flutter_lints` `^6.0.0` (dev)

## Referensi

- [Pengenalan StatefulWidget](https://docs.flutter.dev/get-started/codelab)
- [State management di Flutter](https://docs.flutter.dev/data-and-backend/state-mgmt/intro)
- [Dokumentasi API Flutter](https://api.flutter.dev/)
