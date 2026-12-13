# PS2 Launcher Compiler (PCSX2) — Windows GUI

<p align="center">
  <img src="./preview.jpg" alt="PS2 Launcher Compiler GUI" width="700" />
</p>

Aplikasi Windows GUI standalone untuk membuat file launcher executable (`.exe`) yang menjalankan image **PlayStation 2** (`.iso`, `.chd`, `.cso`, `.gz`, `.bin`, `.img`, `.mdf`, `.nrg`, `.zso`) secara langsung melalui emulator **PCSX2** menggunakan path relatif.

> **Catatan:** Repositori ini hanya berisi utilitas pembuat launcher (compiler GUI & skrip rebuild). Tidak ada file game, ISO, atau file BIOS konsol yang disertakan.

---

## Fitur Utama

- **Standalone (Tanpa File `.cs` Terpisah):** Template sumber C# untuk PCSX2 sudah tertanam langsung di dalam `Launcher_kompilasi.exe` dan otomatis mendukung `pcsx2.exe` maupun `pcsx2-qt.exe`. *(Jika ingin kustomisasi, letakkan `PS2Launcher.cs` di folder yang sama sebagai override opsional.)*
- **3 Mode Lokasi Konten:**
  - **Folder Isos (`Isos\`):** Memindai file image PS2 di dalam folder `Isos\` (`Isos\[NamaFile.iso]`).
  - **Folder Games (`games\`):** Untuk struktur `games\[NamaFile.iso]`.
  - **Path Relatif Kustom:** Input bebas atau browse langsung file target di dalam folder PCSX2.
- **Opsi Peluncuran PCSX2:**
  - `Tanpa GUI (--nogui)`
  - `Fullscreen (--fullscreen)`
  - `Full Boot (--fullboot)`
  - `Keluar via Stik (Select + Start)` menggunakan pemantauan XInput Player 1
- **Icon Multi-Resolusi Hybrid (Fit Tanpa Crop):** Mengonversi `.png`, `.jpg`, `.bmp`, atau `.ico` menjadi `.ico` berisi 7 ukuran (`16–48 px` DIB/BMP 32-bit + AND mask, dan `64–256 px` PNG) secara proporsional tanpa memotong gambar.
- **Rincian Properti Program Windows (Tab Details):** Mengisi *File Description*, *File Version*, *Product Name*, *Product Version*, *Copyright*, *Language* (LCID resmi seperti Indonesia `0x0421`, English US `0x0409`, Bahasa Netral `0x0000`, dll.), *Company*, dan *Comments*.
- **Drag & Drop & Auto-Save Preset:** Seret gambar atau file image langsung ke jendela GUI; pengaturan terakhir tersimpan di `%LocalAppData%\PS2LauncherCompiler\settings.ini`.

---

## Daftar File

| File | Fungsi |
| :--- | :--- |
| `Launcher_kompilasi.exe` | Aplikasi GUI utama (standalone) untuk mengompilasi launcher `.exe`. |
| `Rebuild_Launcher_kompilasi.bat` | Skrip opsional untuk mengompilasi ulang `Launcher_kompilasi.exe` dari kode sumber. |
| `icon.png` | Ikon default dari folder root yang otomatis dimuat oleh GUI. |
| `Launcher_readme.pdf` | Panduan pemakaian versi PDF. |

---

## Persyaratan Sistem

- Windows 10 / Windows 11 (64-bit atau 32-bit).
- **.NET Framework v4.0.30319** (bawaan Windows) dengan `csc.exe` di `C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe` (atau `Framework\`).
- Saat menjalankan file `.exe` hasil kompilasi, tempatkan bersama `pcsx2.exe` (atau `pcsx2-qt.exe`) di folder root PCSX2:

```text
Folder_PCSX2/
├── pcsx2.exe
├── MyAppLauncher.exe                <-- Output launcher hasil kompilasi
├── Bios/                            <-- Folder BIOS pribadi
├── portable.ini
└── Isos/
    └── MyDiscImage.iso              <-- File image (.iso / .chd / .cso)
```

---

## Cara Pakai

1. Jalankan **`Launcher_kompilasi.exe`**.
2. Pilih mode lokasi (`Folder Isos`, `Folder Games`, atau `Path Relatif Kustom`) lalu ketik atau pilih file image.
3. Masukkan nama output `.exe` (atau klik **`= Nama Game`**) dan pilih opsi PCSX2 (`--nogui`, `--fullscreen`, `--fullboot`, `Select + Start`).
4. Atur ikon (default `icon.png` atau `Browse...`) serta isi properti program Windows.
5. Klik **`Kompilasi Launcher (.exe)`**, lalu pindahkan file `.exe` hasil kompilasi ke folder root PCSX2.

### Rebuild GUI Compiler (Opsional)

Jika Anda memodifikasi kode sumber di dalam `Rebuild_Launcher_kompilasi.bat`:
1. Tutup `Launcher_kompilasi.exe` jika sedang terbuka.
2. Jalankan `Rebuild_Launcher_kompilasi.bat` (mendukung flag CLI `--launch` dan `--no-pause`).

---

## Disclaimer

Proyek ini dibuat semata-mata sebagai alat bantu kompilasi launcher untuk emulator PCSX2. Pengguna bertanggung jawab penuh atas legalitas konten dan file cadangan pribadi yang digunakan bersama emulator.
