# Panduan Install Aplikasi Kasapro sebagai PWA

Panduan lengkap untuk menginstall aplikasi Kasapro sebagai Progressive Web App (PWA) di berbagai perangkat.

---

## Apa itu PWA?

Progressive Web App (PWA) adalah aplikasi web yang dapat diinstall dan berfungsi seperti aplikasi native di perangkat Anda. Keuntungan PWA:

- ✅ **Installable**: Dapat diinstall tanpa app store
- ✅ **Offline Support**: Dapat bekerja tanpa internet (terbatas)
- ✅ **Fast Loading**: Loading cepat berkat caching
- ✅ **Native Feel**: Tampil seperti aplikasi native (tanpa address bar browser)
- ✅ **Auto Update**: Update otomatis tanpa install ulang
- ✅ **Home Screen Access**: Bisa diakses langsung dari desktop/home screen

---

## Install di Chrome Desktop

### Metode 1: Install Button

1. Buka aplikasi Kasapro di browser Chrome
2. Cari tombol **"Install App"** di header halaman (jika tersedia)
3. Klik tombol **"Install App"**
4. Di dialog install, klik **"Install"**
5. Aplikasi akan terinstall dan muncul di desktop/start menu

### Metode 2: Browser Menu

1. Buka aplikasi Kasapro di browser Chrome
2. Klik icon **"Install"** di address bar (ikon + atau download)
3. Atau buka menu (⋮) → **"Install Kasapro..."**
4. Di dialog install, klik **"Install"**
5. Aplikasi akan terinstall dan muncul di desktop/start menu

### Verifikasi Install

- ✅ Aplikasi muncul di desktop/start menu dengan nama "Kasapro"
- ✅ Aplikasi membuka di window terpisah (tanpa address bar)
- ✅ Icon aplikasi sesuai dengan manifest

---

## Install di Chrome Mobile (Android)

### Metode 1: Install Prompt

1. Buka aplikasi Kasapro di browser Chrome Android
2. Setelah beberapa kali menggunakan, akan muncul banner **"Add to Home screen"**
3. Klik **"Add"** atau **"Install"**
4. Aplikasi akan terinstall dan muncul di home screen

### Metode 2: Browser Menu

1. Buka aplikasi Kasapro di browser Chrome Android
2. Buka menu (⋮) → **"Add to Home screen"** atau **"Install app"**
3. Di dialog, klik **"Add"** atau **"Install"**
4. Aplikasi akan terinstall dan muncul di home screen

### Verifikasi Install

- ✅ Aplikasi muncul di home screen dengan icon "Kasapro"
- ✅ Aplikasi membuka di fullscreen (tanpa browser UI)
- ✅ Aplikasi dapat di-launch dari home screen

---

## Install di Edge Desktop

1. Buka aplikasi Kasapro di browser Edge
2. Klik icon **"App available"** di address bar
3. Atau buka menu (⋯) → **"Apps"** → **"Install this site as an app"**
4. Di dialog install, klik **"Install"**
5. Aplikasi akan terinstall dan muncul di start menu

### Verifikasi Install

- ✅ Aplikasi muncul di start menu dengan nama "Kasapro"
- ✅ Aplikasi membuka di window terpisah
- ✅ Icon aplikasi sesuai dengan manifest

---

## Install di Safari (iOS)

**Catatan**: Safari iOS memiliki dukungan PWA terbatas. Install via "Add to Home Screen".

1. Buka aplikasi Kasapro di browser Safari iOS
2. Klik icon **"Share"** (kotak dengan panah ke atas)
3. Scroll ke bawah dan pilih **"Add to Home Screen"**
4. Edit nama jika perlu, lalu klik **"Add"**
5. Aplikasi akan muncul di home screen

### Verifikasi Install

- ✅ Aplikasi muncul di home screen dengan icon "Kasapro"
- ✅ Aplikasi membuka di fullscreen (tanpa Safari UI)
- ✅ Aplikasi dapat di-launch dari home screen

---

## Troubleshooting

### Masalah: Install Button Tidak Muncul

**Penyebab**: PWA belum memenuhi kriteria installability

**Solusi**:
1. Pastikan menggunakan HTTPS (atau localhost untuk development)
2. Pastikan manifest.json valid dan accessible
3. Pastikan service worker terdaftar dan aktif
4. Pastikan icons tersedia (192x192 dan 512x512)
5. Refresh halaman dan coba lagi

### Masalah: Install Dialog Tidak Muncul

**Penyebab**: Browser belum mendeteksi PWA sebagai installable

**Solusi**:
1. Gunakan browser yang support PWA (Chrome, Edge, Safari)
2. Pastikan sudah mengunjungi halaman beberapa kali
3. Check browser console untuk error messages
4. Coba install via browser menu (metode alternatif)

### Masalah: Aplikasi Tidak Bisa Dibuka Setelah Install

**Penyebab**: Service worker atau manifest issue

**Solusi**:
1. Uninstall aplikasi
2. Clear browser cache
3. Reinstall aplikasi
4. Check browser console untuk error messages

### Masalah: Icon Tidak Muncul atau Salah

**Penyebab**: Icon files tidak ditemukan atau format salah

**Solusi**:
1. Pastikan icon files ada di path yang benar
2. Pastikan format PNG dan ukuran sesuai
3. Check manifest.json untuk path icon yang benar
4. Clear browser cache dan reinstall

### Masalah: Update Tidak Muncul

**Penyebab**: Service worker tidak update atau cache issue

**Solusi**:
1. Check notification update di aplikasi
2. Klik "Update Sekarang" jika ada
3. Atau uninstall dan reinstall aplikasi
4. Clear browser cache dan service worker cache

---

## Tips & Best Practices

1. **Bookmark Aplikasi**: Bookmark aplikasi di browser untuk akses cepat
2. **Allow Notifications**: Izinkan notifikasi untuk update alerts
3. **Keep Updated**: Update aplikasi saat ada notifikasi update
4. **Clear Cache**: Clear cache jika aplikasi bermasalah
5. **Check Console**: Check browser console untuk error messages

---

## System Requirements

### Minimum Requirements

- **Browser**: Chrome 90+, Edge 90+, Safari 14+ (iOS), Firefox 90+
- **OS**: Windows 10+, macOS 10.15+, Android 8+, iOS 14+
- **Storage**: Minimal 10MB untuk cache
- **Internet**: Required untuk first load, optional untuk offline mode

### Recommended

- **Browser**: Chrome/Edge terbaru
- **OS**: Windows 11, macOS 12+, Android 10+, iOS 15+
- **Storage**: 50MB+ untuk cache dan data
- **Internet**: Stable connection untuk best experience

---

## Support

Jika mengalami masalah yang tidak teratasi:

1. Check [Troubleshooting](#troubleshooting) section di atas
2. Check browser console untuk error messages
3. Clear browser cache dan reinstall
4. Hubungi support dengan detail:
   - Browser dan versi
   - OS dan versi
   - Error message (jika ada)
   - Screenshot (jika ada)

---

**Butuh bantuan lebih lanjut?** Lihat [Troubleshooting](../07-troubleshooting.md) atau hubungi support.

