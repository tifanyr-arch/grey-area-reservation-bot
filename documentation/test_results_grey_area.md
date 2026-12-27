# Hasil Pengujian — Grey Area Reservation Bot

## 1. Ringkasan

Pengujian yang terdokumentasi pada laporan ini mencakup skenario M03–M12, dengan total 10 skenario.

| Hasil | Jumlah |
|---|---:|
| PASS | 8 |
| PARTIAL | 2 |
| FAIL | 0 |
| **Total** | **10** |

**Test Pass Rate: 80%**

Rumus: jumlah skenario PASS ÷ total skenario yang diuji × 100%.

Perhitungan: 8 ÷ 10 × 100% = **80%**.

Catatan: M01 dan M02 tidak dimasukkan karena belum tersedia bukti pengujian yang dapat dievaluasi. Status PARTIAL berarti fungsi utama menunjukkan hasil yang sesuai sebagian, tetapi masih ada aspek yang perlu diperbaiki.

## 2. Hasil per skenario

| ID | Skenario | Hasil | Temuan |
|---|---|---|---|
| M03 | Pertanyaan di luar konteks reservasi | PARTIAL | Kategori berhasil dikenali sebagai `out_of_context` dan tidak memanggil Google Calendar. Namun, balasan masih membawa konteks tanggal dari percakapan sebelumnya sehingga perlu perbaikan isolasi konteks/memori. |
| M04 | Pertanyaan tentang fasilitas venue | PARTIAL | Bot tidak mengarang informasi fasilitas, tetapi mengategorikan pertanyaan sebagai `need_info`. Untuk pertanyaan informasi fasilitas, respons seharusnya diarahkan sebagai permintaan informasi dan tidak langsung mengasumsikan pengguna ingin melakukan reservasi. |
| M05 | Permintaan reservasi dengan informasi lengkap | PASS | Bot mengekstrak area, tanggal, jam mulai, jam selesai, dan jenis acara dari pesan uji. Ketersediaan slot diperiksa melalui alur pengecekan kalender pada eksekusi yang diuji. |
| M06 | Permintaan reservasi dengan informasi belum lengkap | PASS | Bot mendeteksi informasi yang belum tersedia dan meminta area venue, jam mulai, serta durasi/jam selesai. |
| M07 | Permintaan hanya menyebut jam mulai | PASS | Bot meminta jam selesai dan menginformasikan ketentuan durasi minimum sewa 2 jam. |
| M08 | Slot reservasi tidak tersedia | PASS | Bot menyampaikan bahwa slot yang diminta tidak tersedia dan menawarkan pengguna untuk memilih jadwal lain. |
| M09 | Pengguna membatalkan sebelum pembayaran | PASS | Cabang pembatalan berjalan dan pesan pembatalan berhasil dikirim. Skenario ini menguji pembatalan sebelum pembayaran, bukan pembatalan reservasi yang sudah dikonfirmasi. |
| M10 | Pengguna memilih belum membayar | PASS | Bot menyampaikan bahwa pembayaran belum diterima dan proses reservasi belum dilanjutkan. |
| M11 | Owner menolak/menganggap pembayaran belum terverifikasi | PASS | Cabang penolakan berjalan dan pengguna diberi tahu bahwa pembayaran belum terverifikasi sehingga reservasi belum dikonfirmasi. |
| M12 | Owner menyetujui pembayaran dan reservasi diselesaikan | PASS | Alur persetujuan owner, pembuatan event Google Calendar, penyimpanan data Google Sheets, dan konfirmasi kepada pengguna berhasil pada pengujian yang didokumentasikan. |

## 3. Metrik yang dapat dihitung dari sampel saat ini

### 3.1 Test Pass Rate keseluruhan

- PASS: 8 skenario
- PARTIAL: 2 skenario
- FAIL: 0 skenario
- Total: 10 skenario

**Test Pass Rate = 8/10 × 100% = 80%.**

Angka ini adalah tingkat kelulusan skenario uji yang terdokumentasi, bukan ukuran akurasi model AI secara keseluruhan.

### 3.2 Akurasi klasifikasi intent pada M03–M08

Untuk enam skenario yang secara langsung mengevaluasi klasifikasi intent, label acuan ditetapkan berdasarkan tujuan pesan uji:

| ID | Label acuan | Hasil bot | Kesesuaian |
|---|---|---|---|
| M03 | `out_of_context` | `out_of_context` | Sesuai |
| M04 | `information` | `need_info` | Tidak sesuai |
| M05 | `reservasi` | `reservasi` | Sesuai |
| M06 | `kurang_info` | `kurang_info` | Sesuai |
| M07 | `kurang_info` | `kurang_info` | Sesuai |
| M08 | `reservasi` | `reservasi` | Sesuai |

**Observed Intent Classification Accuracy = 5/6 × 100% = 83,33%.**

Metrik ini hanya menggambarkan enam sampel yang diuji. M03 tetap dihitung sesuai untuk klasifikasi intent, walaupun kualitas balasannya berstatus PARTIAL karena membawa konteks percakapan sebelumnya.

### 3.3 Pengujian cabang pembayaran dan konfirmasi

M09–M12 menguji empat hasil pada alur setelah permintaan reservasi: pembatalan sebelum pembayaran, belum membayar, pembayaran ditolak owner, dan pembayaran disetujui owner.

**Workflow Branch Test Result = 4/4 skenario PASS = 100%.**

Angka ini hanya berlaku untuk empat cabang yang diuji, bukan jaminan bahwa seluruh kemungkinan kondisi pembayaran sudah tercakup.

### 3.4 Pemeriksaan aturan durasi minimum

Pada M07, bot meminta jam selesai dan menyampaikan ketentuan minimum sewa 2 jam.

**Observed Rule Check = 1/1 skenario sesuai = 100%.**

Karena baru satu skenario yang diuji, hasil ini belum cukup untuk menyimpulkan aturan selalu diterapkan dengan benar pada semua variasi input.

## 4. Temuan dan perbaikan

1. **Isolasi konteks percakapan (M03):** balasan untuk pertanyaan di luar konteks perlu menghindari penggunaan detail reservasi dari percakapan sebelumnya jika detail tersebut tidak relevan.
2. **Klasifikasi pertanyaan informasi (M04):** tambahkan atau perjelas penanganan intent pertanyaan informasi, misalnya pertanyaan mengenai fasilitas venue. Bot harus menjawab hanya berdasarkan informasi yang memang tersedia; jika belum tersedia, arahkan pengguna untuk menghubungi pengelola tanpa mengasumsikan pengguna sedang membuat reservasi.
3. **Perluasan data uji:** tambahkan variasi cara pengguna menulis tanggal, jam, area, durasi, jumlah peserta, pertanyaan fasilitas, perubahan jadwal, dan pembatalan.
4. **Pengujian edge cases:** uji tanggal lampau, format tanggal ambigu, jam selesai sebelum jam mulai, durasi kurang dari 2 jam, jadwal yang bertumpuk, serta pesan yang mengubah detail reservasi sebelumnya.

## 5. Batasan evaluasi

- Hasil ini berdasarkan 10 skenario M03–M12 yang memiliki catatan pengujian dalam dokumentasi.
- M01 dan M02 tidak dihitung karena bukti pengujiannya belum tersedia.
- Sampel masih kecil; metrik tidak dapat dianggap mewakili performa sistem pada seluruh percakapan nyata.
- Precision, recall, dan F1-score belum dihitung karena belum tersedia kumpulan data berlabel dan confusion matrix yang memadai.
- Pengujian M09–M12 mengevaluasi cabang workflow, sedangkan M03–M08 mengevaluasi respons dan klasifikasi AI. Keduanya dibedakan agar angka evaluasi tidak disalahartikan sebagai satu metrik akurasi model.

## 6. Kesimpulan

Berdasarkan 10 skenario M03–M12 yang terdokumentasi, sistem memperoleh **80% Test Pass Rate**: delapan skenario PASS dan dua skenario PARTIAL. Pada enam sampel klasifikasi intent M03–M08, observed intent classification accuracy adalah **83,33%**. Empat cabang workflow pembayaran/konfirmasi yang diuji (M09–M12) seluruhnya PASS.

Perbaikan utama yang perlu diprioritaskan adalah klasifikasi pertanyaan informasi fasilitas dan pengelolaan konteks percakapan. Hasil ini merupakan evaluasi awal berbasis sampel terbatas dan perlu divalidasi dengan lebih banyak skenario sebelum digunakan sebagai klaim performa umum.
