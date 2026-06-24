# 📄 Merged Data Export — Panduan Penggunaan

**Skrip:** `Merged data export.jsx`  
**Aplikasi:** Adobe InDesign  
**Fungsi:** Export setiap halaman dokumen InDesign menjadi file PDF terpisah, dengan nama file diambil otomatis dari teks berformat *Paragraph Style* `PDF_name`.

---

## ✅ Persyaratan Sebelum Digunakan

### 1. Paragraph Style `PDF_name`
Setiap halaman yang ingin di-export **wajib** memiliki minimal satu *Text Frame* dengan teks yang menggunakan **Paragraph Style bernama `PDF_name`** (huruf besar-kecil harus persis sama).

> Teks yang menggunakan style `PDF_name` ini akan menjadi **nama file PDF** yang dihasilkan.
>
> **Contoh:** Jika teks bertuliskan `Fanny Widia Maharani`, maka file yang dihasilkan adalah `Fanny Widia Maharani.pdf`

### 2. Tidak Ada *Overset Text*
Pastikan tidak ada teks yang meluber (*overset*) di halaman manapun. Skrip akan memberikan peringatan dan berhenti jika ditemukan *overset text*.

### 3. Tidak Ada *Link* yang Hilang atau Kadaluarsa
Semua gambar/aset yang di-link harus dalam kondisi **up-to-date** dan tidak hilang. Periksa melalui panel **Links** di InDesign.

---

## 🚀 Cara Menjalankan Skrip

1. Buka dokumen InDesign yang ingin di-export.
2. Buka panel **Scripts** melalui menu:
   `Window` → `Utilities` → `Scripts`
3. Di panel Scripts, cari file **`Merged data export.jsx`** di dalam folder **User**.
4. **Double-klik** pada nama skrip untuk menjalankannya.

---

## 📋 Langkah-langkah Penggunaan

### Langkah 1 — Pilih Folder Tujuan
Setelah skrip dijalankan, jendela pemilih folder akan muncul.  
Pilih folder tempat file-file PDF akan disimpan, lalu klik **OK**.

> Jika menekan **Cancel**, skrip akan berhenti.

---

### Langkah 2 — Pilih Mode Export

Dialog akan muncul dengan dua pilihan:

| Pilihan | Keterangan |
|---|---|
| **Export All Pages** | Mengekspor **semua halaman** dalam dokumen secara otomatis |
| **Export Select Pages** | Memilih halaman tertentu yang ingin di-export |

Klik **OK** untuk melanjutkan, atau **Cancel** untuk membatalkan.

---

### Langkah 3A — (Jika memilih *Export All Pages*)
Skrip langsung berjalan dan mengekspor semua halaman satu per satu.  
Tidak diperlukan interaksi tambahan.

---

### Langkah 3B — (Jika memilih *Export Select Pages*)
Sebuah dialog daftar halaman akan muncul.

- Klik satu halaman untuk memilihnya.
- Tahan **Ctrl** dan klik untuk memilih beberapa halaman sekaligus.
- Tahan **Shift** dan klik untuk memilih rentang halaman.
- Klik **OK** untuk mulai export, atau **Cancel** untuk membatalkan.

---

### Langkah 4 — Proses Export
Skrip akan mengekspor setiap halaman menjadi file PDF terpisah menggunakan preset **`[High Quality Print]`**.

Nama setiap file PDF diambil dari teks dengan *Paragraph Style* `PDF_name` pada halaman tersebut.

---

### Langkah 5 — Notifikasi Selesai

Setelah semua halaman selesai diproses, akan muncul salah satu dari notifikasi berikut:

#### ✅ Semua berhasil (tidak ada duplikat)
```
Done Exporting Pdf's!
```

#### ⚠️ Ada halaman yang dilewati karena duplikat
```
Selesai Export PDF!

Peringatan: 2 halaman dilewati karena nama PDF sudah pernah di-export (duplikat):

Halaman 22 – "Fanny Widia Maharani"
Halaman 19 – "Naufal Ananda"
```

> Halaman duplikat yang dilewati berarti ada dua atau lebih halaman yang memiliki **nama PDF yang sama persis**. Hanya yang pertama kali ditemukan yang akan di-export.

---

## ⚠️ Pesan Error & Cara Mengatasinya

| Pesan Error | Penyebab | Solusi |
|---|---|---|
| *Document contains overset text on page(s): X* | Ada teks meluber di halaman | Perbaiki *overset text* di halaman yang disebutkan |
| *This document contains links to files that are missing or modified* | Ada gambar/aset yang hilang atau berubah | Perbarui atau relink aset melalui panel Links |
| *The Paragraph Style "PDF_name" is not applied...* | Ada halaman tanpa teks bergaya `PDF_name` | Pastikan semua halaman memiliki text frame dengan style `PDF_name` |
| *No page#'s were selected* | Tidak ada halaman yang dipilih di mode Select Pages | Pilih minimal satu halaman sebelum menekan OK |

---

## 💡 Tips & Catatan Penting

- **Nama file otomatis:** Nama PDF sepenuhnya ditentukan oleh teks dengan style `PDF_name` di setiap halaman. Pastikan teksnya sudah benar sebelum export.
- **Nama duplikat:** Jika ada beberapa halaman dengan nama yang sama (misalnya dari *Data Merge* dengan nama peserta yang sama), skrip akan otomatis melewati halaman duplikat dan menampilkan daftar yang dilewati di notifikasi akhir.
- **File sudah terbuka:** Jika muncul error dari InDesign (bukan dari skrip) yang menyatakan file sudah terbuka (*file is already open*), tutup file PDF yang bersangkutan dari aplikasi lain (seperti Acrobat Reader, Chrome, dll.) lalu coba lagi.
- **PDF Preset:** Skrip menggunakan preset `[High Quality Print]`. Pastikan preset ini tersedia di instalasi InDesign Anda.
- **Urutan export:** Halaman di-export sesuai urutan nomor halaman di dokumen InDesign.

---

## 📁 Lokasi File

```
C:\Users\[Username]\AppData\Roaming\Adobe\InDesign\Version 19.0\en_US\Scripts\Scripts Panel\
└── Merged data export.jsx    ← Skrip utama
└── README - Merged Data Export.md    ← File ini
```
