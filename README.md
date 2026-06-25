# Model Alloy: Gabara LMS Sekolah (`gabara_lms_sekolah`)

Repositori ini berisi pemodelan formal menggunakan bahasa **Alloy Analyzer** untuk menggambarkan dan memverifikasi aturan bisnis pada **Learning Management System (LMS) Sekolah** bernama **Gabara LMS**.

Model ini didefinisikan dalam berkas [alloy.txt](file:///d:/TEL-U-SM-6/metofor/alloy%20gabara/alloy.txt).

---

## Daftar Isi
1. [Tanda Tangan & Relasi (Signatures & Relations)](#1-tanda-tangan--relasi-signatures--relations)
2. [Batasan Sistem (Facts/Constraints)](#2-batasan-sistem-factsconstraints)
3. [Fungsi & Predikat (Predicates)](#3-fungsi--predikat-predicates)
4. [Verifikasi Model (Assertions & Runs)](#4-verifikasi-model-assertions--runs)

---

## 1. Tanda Tangan & Relasi (Signatures & Relations)

Model ini mendefinisikan beberapa entitas utama (`sig`) beserta hubungan antar-entitas (relasi):

### A. Pengguna (Users)
*   **`abstract sig User`**: Entitas induk abstrak untuk semua pengguna sistem.
    *   **`sig Admin extends User`**: Pengguna dengan peran Administrator (tidak memiliki relasi khusus dalam model ini).
    *   **`sig Mentor extends User`**: Pendidik atau guru.
        *   `mengampu: set MataPelajaran` (Satu mentor dapat mengampu banyak mata pelajaran atau tidak sama sekali).
    *   **`sig Siswa extends User`**: Siswa/murid.
        *   `mengikuti: set Kelas` (Satu siswa dapat mengikuti banyak kelas atau tidak sama sekali secara definisi tanda tangan, namun dibatasi oleh `fact`).

### B. Struktur Akademik
*   **`sig MataPelajaran`**: Representasi mata pelajaran yang ada di sekolah.
*   **`sig Kelas`**: Kelas aktif yang menghubungkan mata pelajaran dan pembimbingnya.
    *   `mataPelajaran: one MataPelajaran` (Setiap kelas tepat memiliki 1 mata pelajaran).
    *   `dibimbingOleh: one Mentor` (Setiap kelas tepat dibimbing oleh 1 mentor).

### C. Pembelajaran & Penugasan
*   **`sig Materi`**: Bahan ajar yang diunggah.
    *   `dikelas: one Kelas` (Setiap materi terikat pada tepat 1 kelas).
*   **`sig Tugas`**: Tugas yang diberikan kepada siswa.
    *   `dikelas: one Kelas` (Setiap tugas terikat pada tepat 1 kelas).
*   **`sig Pengumpulan`**: Lembar jawaban/tugas yang dikumpulkan oleh siswa.
    *   `oleh: one Siswa` (Pengumpulan dilakukan oleh tepat 1 siswa).
    *   `untukTugas: one Tugas` (Pengumpulan ditujukan untuk tepat 1 tugas).

---

## 2. Batasan Sistem (Facts/Constraints)

Blok `fact AturanSistemGabara` mendefinisikan 10 aturan bisnis mutlak yang harus dipenuhi oleh setiap instansiasi sistem:

1.  **Validitas Pengampu**: Mentor hanya boleh membimbing kelas yang mata pelajarannya termasuk dalam daftar yang diampunya (`k.mataPelajaran in k.dibimbingOleh.mengampu`).
2.  **Validitas Pengumpulan**: Siswa hanya bisa mengumpulkan tugas yang berasal dari kelas yang mereka ikuti (`p.untukTugas.dikelas in p.oleh.mengikuti`).
3.  **Batas Pengumpulan**: Seorang siswa hanya boleh mengumpulkan tugas maksimal 1 kali untuk setiap tugas (`lone p: Pengumpulan`).
4.  **Keunikan Kelas**: Tidak boleh ada kelas duplikat yang memiliki kombinasi mata pelajaran dan mentor yang sama persis (`all disj k1, k2: Kelas | ...`).
5.  **Relasi Tugas**: Setiap tugas wajib ditempatkan di suatu kelas yang valid.
6.  **Relasi Materi**: Setiap materi wajib ditempatkan di suatu kelas yang valid.
7.  **Siswa Aktif**: Setiap siswa wajib mengikuti minimal 1 kelas.
8.  **Kelas Berjalan**: Setiap kelas yang berjalan wajib diikuti oleh minimal 1 siswa.
9.  **Mentor Aktif**: Setiap mentor wajib mengampu minimal 1 mata pelajaran.
10. **Ketersediaan Mapel**: Setiap mata pelajaran yang terdaftar wajib dibuka minimal dalam 1 kelas.

---

## 3. Fungsi & Predikat (Predicates)

Predikat digunakan untuk mendefinisikan operasi atau kondisi transisi dalam sistem:

*   **`loginUser[u: User]`**:
    Memeriksa apakah pengguna (`u`) yang mencoba masuk merupakan bagian dari peran yang valid (Admin, Mentor, atau Siswa).
*   **`kumpulTugas[s: Siswa, t: Tugas, p: Pengumpulan]`**:
    Simulasi aksi pengumpulan tugas. Menjamin siswa `s` mengumpulkan tugas `t` melalui entitas `p` dengan syarat siswa tersebut memang mengikuti kelas tempat tugas itu berada.
*   **`tambahMateri[mn: Mentor, k: Kelas, m: Materi]`**:
    Simulasi penambahan materi pembelajaran `m` ke dalam kelas `k` oleh mentor `mn`, dengan syarat mentor tersebut adalah pembimbing dari kelas tersebut.

---

## 4. Verifikasi Model (Assertions & Runs)

Bagian ini digunakan untuk melakukan *model checking* (verifikasi formal) menggunakan Alloy Analyzer untuk membuktikan kebenaran logika desain sistem.

### Pemeriksaan Logika (Assertions)
*   **`ValidasiPembimbingan`** (Dicheck untuk scope 5):
    Memastikan tidak ada celah di mana kelas dibimbing oleh mentor yang tidak mengampu mata pelajaran terkait.
*   **`ValidasiPengumpulan`** (Dicheck untuk scope 5):
    Memastikan tidak ada siswa yang bisa menyusup dan mengumpulkan tugas di kelas yang tidak mereka ikuti.
*   **`TidakAdaPengumpulanGanda`** (Dicheck untuk scope 5):
    Memverifikasi bahwa aturan satu pengumpulan per tugas per siswa tidak pernah terlanggar.

### Simulasi Visual (Runs)
*   **`showLMSAktif`** (Dijalankan untuk scope 3):
    Menghasilkan visualisasi instansi/grafik sistem di mana terdapat minimal 1 siswa, 1 mentor, 1 pengumpulan tugas, dan 1 materi. Digunakan untuk memeriksa konsistensi model (memastikan tidak ada *deadlock* logika).
*   **`simulasiTambahMateri`** (Dijalankan untuk scope 3):
    Mensimulasikan skenario di mana seorang mentor berhasil menambahkan materi baru ke dalam kelas bimbingannya.
