# Struktur Slide & Pembagian Tugas Presentasi: Gabara LMS Sekolah

Berkas ini berisi rancangan isi slide PowerPoint (PPT) dan pembagian tugas presenter untuk presentasi proyek **Gabara LMS Sekolah** berdasarkan spesifikasi model Alloy pada berkas [alloy.txt](file:///d:/TEL-U-SM-6/metofor/alloy%20gabara/alloy.txt).

---

## Ringkasan Pembagian Presenter

| Slide | Topik | Presenter |
| :--- | :--- | :--- |
| **Slide 1** | [Judul Proyek & Perkenalan Kelompok](#slide-1-judul-proyek--perkenalan-kelompok) | **Zulfa Mustafa Akhyar** |
| **Slide 2** | [Tujuan Sistem (Gabara LMS)](#slide-2-tujuan-sistem-gabara-lms) | **Zulfa Mustafa Akhyar** |
| **Slide 3** | [Aktor dan Entitas (Signatures)](#slide-3-aktor-dan-entitas-signatures) | **Christian Felix Saliman Sugiono** |
| **Slide 4** | [Pemetaan Relasi Sistem](#slide-4-pemetaan-relasi-sistem) | **Christian Felix Saliman Sugiono** |
| **Slide 5** | [Aturan Bisnis 1–5](#slide-5-aturan-bisnis-15) | **Zaenarif Putra Airnudin** |
| **Slide 6** | [Aturan Bisnis 6–10](#slide-6-aturan-bisnis-610) | **Zaenarif Putra Airnudin** |
| **Slide 7** | [Pemodelan Aksi (Predikat)](#slide-7-pemodelan-aksi-predikat) | **Ilham Lii Asidaq** |
| **Slide 8** | [Hasil Verifikasi (Assertion)](#slide-8-hasil-verifikasi-assertion) | **Ilham Lii Asidaq** |
| **Slide 9** | [Analisis Error](#slide-9-analisis-error) | **Reyner Atira Prasetyo** |
| **Slide 10** | [Kesimpulan](#slide-10-kesimpulan) | **Reyner Atira Prasetyo** |

---

## Detail Konten Tiap Slide

### Slide 1: Judul Proyek & Perkenalan Kelompok
*   **Presenter:** Zulfa Mustafa Akhyar
*   **Isi Slide:**
    *   **Judul Utama:** Pemodelan Formal Gabara LMS (Learning Management System) Sekolah
    *   **Sub-judul:** Analisis Validitas Aturan Bisnis Menggunakan Alloy Analyzer
    *   **Anggota Kelompok:**
        1. Zulfa Mustafa Akhyar
        2. Christian Felix Saliman Sugiono
        3. Zaenarif Putra Airnudin
        4. Ilham Lii Asidaq
        5. Reyner Atira Prasetyo
*   **Catatan Pembicara (Speaker Notes):**
    > "Halo semuanya, selamat pagi/siang. Pada kesempatan kali ini, kami akan mempresentasikan hasil pemodelan formal kami menggunakan Alloy Analyzer untuk proyek Gabara LMS Sekolah. Pemodelan ini bertujuan untuk memetakan dan memverifikasi aturan-aturan bisnis di dalam platform LMS sekolah kami secara matematis agar terhindar dari cacat logika."

### Slide 2: Tujuan Sistem (Gabara LMS)
*   **Presenter:** Zulfa Mustafa Akhyar
*   **Isi Slide:**
    *   **Apa itu Gabara LMS?** Platform pembelajaran digital terintegrasi untuk sekolah.
    *   **Tujuan Utama Pemodelan:**
        *   **Validasi Aturan Bisnis:** Menjamin tidak ada celah keamanan atau logika di sistem akademis.
        *   **Integritas Data:** Memastikan data pengumpulan tugas, pembimbingan kelas, dan hak akses aktor berjalan sinkron.
        *   **Pencegahan Anomali:** Mencegah terjadinya duplikasi data (seperti kelas ganda) atau pengumpulan tugas ilegal (oleh siswa luar kelas).
*   **Catatan Pembicara (Speaker Notes):**
    > "Mengapa kami memilih Gabara LMS? Dalam LMS sekolah, integritas data sangat krusial. Contohnya, siswa tidak boleh mengumpulkan tugas di kelas yang tidak diikutinya, dan guru tidak boleh membimbing kelas dari mata pelajaran yang tidak dia ampu. Tujuan pemodelan formal ini adalah memetakan aturan-aturan penting tersebut menjadi batasan logika matematika yang rigid menggunakan Alloy."

### Slide 3: Aktor dan Entitas (Signatures)
*   **Presenter:** Christian Felix Saliman Sugiono
*   **Isi Slide:**
    *   **Aktor Utama (Hierarki User):**
        *   `User` (Abstract): Entitas induk/general.
        *   `Admin`: Pengelola sistem.
        *   `Mentor` (Guru): Pembuat materi, tugas, dan pembimbing kelas.
        *   `Siswa` (Murid): Peserta kelas dan pengumpul tugas.
    *   **Entitas Pendukung:**
        *   `MataPelajaran`: Subjek akademik.
        *   `Kelas`: Ruang belajar aktif.
        *   `Materi` & `Tugas`: Konten di dalam kelas.
        *   `Pengumpulan`: Respons siswa terhadap tugas.
*   **Catatan Pembicara (Speaker Notes):**
    > "Untuk membangun sistem ini di Alloy, kami membaginya ke dalam beberapa entitas atau Signature. Di sini kami menggunakan konsep inheritance (pewarisan) di mana Admin, Mentor, dan Siswa adalah turunan langsung dari signature abstrak bernama User. Selain itu, kami juga mendefinisikan entitas pendukung proses belajar seperti MataPelajaran, Kelas, Materi, Tugas, dan Pengumpulan."

### Slide 4: Pemetaan Relasi Sistem
*   **Presenter:** Christian Felix Saliman Sugiono
*   **Isi Slide:**
    *   **Relasi Aktor:**
        *   `Mentor.mengampu` $\rightarrow$ `set MataPelajaran` (Satu mentor bisa mengampu beberapa mata pelajaran).
        *   `Siswa.mengikuti` $\rightarrow$ `set Kelas` (Siswa bisa bergabung ke beberapa kelas).
    *   **Struktur Kelas:**
        *   `Kelas.mataPelajaran` $\rightarrow$ `one MataPelajaran` (Setiap kelas tepat memiliki 1 mata pelajaran).
        *   `Kelas.dibimbingOleh` $\rightarrow$ `one Mentor` (Setiap kelas dibimbing oleh tepat 1 mentor).
    *   **Konten & Interaksi:**
        *   `Materi.dikelas` / `Tugas.dikelas` $\rightarrow$ `one Kelas`.
        *   `Pengumpulan.oleh` $\rightarrow$ `one Siswa` & `Pengumpulan.untukTugas` $\rightarrow$ `one Tugas`.
*   **Catatan Pembicara (Speaker Notes):**
    > "Setiap entitas tersebut dihubungkan oleh relasi dengan kardinalitas yang jelas. Misalnya, relasi `dibimbingOleh` pada signature `Kelas` memiliki kardinalitas `one Mentor`, yang berarti kelas wajib dibimbing oleh tepat satu orang guru. Demikian juga dengan `Pengumpulan` tugas yang harus terikat secara relasional dengan satu orang `Siswa` dan satu `Tugas` yang spesifik."

### Slide 5: Aturan Bisnis 1–5
*   **Presenter:** Zaenarif Putra Airnudin
*   **Isi Slide:**
    *   **Aturan 1 (Kesesuaian Pengajaran):** Mentor hanya membimbing kelas dari mata pelajaran yang ia ampu.
    *   **Aturan 2 (Hak Kumpul Tugas):** Siswa hanya bisa mengumpulkan tugas untuk kelas yang diikutinya.
    *   **Aturan 3 (Batas Pengumpulan):** Satu siswa maksimal hanya boleh mengumpulkan 1 lembar jawaban per tugas.
    *   **Aturan 4 (Kelas Unik):** Tidak boleh ada kelas duplikat (kombinasi Mentor dan Mata Pelajaran harus unik).
    *   **Aturan 5 (Tugas Valid):** Setiap tugas harus ditempatkan di suatu kelas yang valid.
*   **Catatan Pembicara (Speaker Notes):**
    > "Selanjutnya, kami mendefinisikan aturan bisnis mutlak di dalam blok 'fact'. Aturan 1 hingga 5 membatasi operasi inti. Misalnya, aturan kedua mencegah kebocoran di mana siswa menyusup untuk mengumpulkan tugas di kelas lain. Sedangkan aturan ketiga membatasi agar siswa tidak mengumpulkan tugas yang sama berkali-kali secara redundan."

### Slide 6: Aturan Bisnis 6–10
*   **Presenter:** Zaenarif Putra Airnudin
*   **Isi Slide:**
    *   **Aturan 6 (Materi Valid):** Setiap materi wajib diunggah di dalam kelas yang valid.
    *   **Aturan 7 (Siswa Aktif):** Siswa aktif minimal harus terdaftar dalam 1 kelas.
    *   **Aturan 8 (Kelas Berjalan):** Kelas yang aktif minimal harus diikuti oleh 1 siswa.
    *   **Aturan 9 (Mentor Aktif):** Mentor aktif minimal harus memiliki 1 mata pelajaran yang diampunya.
    *   **Aturan 10 (Mapel Aktif):** Mata pelajaran yang tersedia minimal dibuka dalam 1 kelas.
*   **Catatan Pembicara (Speaker Notes):**
    > "Aturan 6 hingga 10 berfokus pada keaktifan dan integritas data di sistem. Di sini kami memastikan tidak ada entitas yang menggantung atau 'orphaned'. Contohnya, tidak boleh ada kelas kosong tanpa siswa (Aturan 8), dan tidak boleh ada mata pelajaran terdaftar yang tidak diajarkan sama sekali di kelas mana pun (Aturan 10)."

### Slide 7: Pemodelan Aksi (Predikat)
*   **Presenter:** Ilham Lii Asidaq
*   **Isi Slide:**
    *   **Predikat 1: `loginUser[u]`**
        *   Mengecek otentikasi peran pengguna (`Admin`, `Mentor`, atau `Siswa`).
    *   **Predikat 2: `kumpulTugas[s, t, p]`**
        *   Mekanisme pengumpulan tugas `t` oleh siswa `s` melalui entitas `p`.
    *   **Predikat 3: `tambahMateri[mn, k, m]`**
        *   Mekanisme pengunggahan materi `m` ke kelas `k` oleh mentor `mn` yang memiliki wewenang.
*   **Catatan Pembicara (Speaker Notes):**
    > "Selain aturan statis (fact), kami memodelkan aksi dinamis menggunakan Predikat. Predikat ini menggambarkan skenario atau operasi yang terjadi di LMS, seperti proses login pengguna, proses siswa mengumpulkan tugas, hingga bagaimana guru menambahkan materi ajar ke dalam kelas bimbingannya."

### Slide 8: Hasil Verifikasi (Assertion)
*   **Presenter:** Ilham Lii Asidaq
*   **Isi Slide:**
    *   **Skenario Verifikasi:**
        *   `ValidasiPembimbingan`: Memastikan sistem tidak pernah menugaskan mentor di luar keahlian mapelnya.
        *   `ValidasiPengumpulan`: Memastikan tidak ada penyusupan pengumpulan tugas.
        *   `TidakAdaPengumpulanGanda`: Memastikan pembatasan satu pengumpulan per tugas berjalan sukses.
    *   **Hasil Eksekusi:**
        *   Seluruh Assertions menghasilkan status: **"No counterexample found"** (Lolos verifikasi pada scope 5).
        *   Model dinyatakan **Konsisten dan Valid** (Skenario `showLMSAktif` & `simulasiTambahMateri` berhasil menghasilkan grafik objek yang logis).
*   **Catatan Pembicara (Speaker Notes):**
    > "Untuk membuktikan bahwa sistem kami aman dari bug logika, kami membuat Assertions. Kami menjalankan pengecekan hingga kedalaman scope 5. Hasilnya, Alloy Analyzer tidak menemukan adanya Counterexample atau skenario kegagalan logika. Model kami juga terbukti konsisten melalui simulasi visual yang sukses digenerasi."

### Slide 9: Analisis Error
*   **Presenter:** Reyner Atira Prasetyo
*   **Isi Slide:**
    *   **Analisis Assertions:**
        *   Assert seperti `ValidasiPembimbingan` dan `ValidasiPengumpulan` langsung menguji logika yang sudah dideklarasikan di dalam `fact`.
        *   Hal ini secara teknis membuat assertion tersebut *trivially valid* (selalu benar karena sudah dipaksa oleh `fact`).
    *   **Desain yang Lebih Baik (Best Practice):**
        *   Assertion sebaiknya digunakan untuk menguji properti *implisit* (yang merupakan konsekuensi logis dari aturan sistem, bukan sekadar menulis ulang fakta).
    *   **Potensi "Empty State" (Vacuous Truth):**
        *   Batasan ketat (seperti siswa harus memiliki kelas dan kelas harus memiliki siswa) berpotensi membatasi Alloy untuk menghasilkan skenario jika salah satu signature kosong.
*   **Catatan Pembicara (Speaker Notes):**
    > "Pada bagian analisis, kami melakukan evaluasi kritis terhadap cara kami memodelkan sistem di Alloy. Kami menyadari bahwa assertions yang kami buat—seperti memeriksa validasi pengumpulan—menjadi selalu benar (trivially valid) karena kita sudah menuliskannya secara eksplisit di dalam blok 'fact'. Untuk pengembangan ke depan, assertion sebaiknya menguji dampak tidak langsung atau implisit dari interaksi sistem, bukan sekadar menulis ulang fakta."

### Slide 10: Kesimpulan
*   **Presenter:** Reyner Atira Prasetyo
*   **Isi Slide:**
    *   **Kesimpulan Proyek:**
        1. Pemodelan formal Gabara LMS berhasil menjamin integritas aturan bisnis sekolah secara matematis.
        2. Struktur relasi dan batasan logika (`fact`) sukses mencegah terjadinya duplikasi data dan anomali akses.
        3. Hasil pengujian Alloy Analyzer membuktikan model ini stabil, konsisten, dan bebas dari konflik aturan.
    *   **Saran Pengembangan:** Menambahkan pemodelan untuk status nilai (grading) dan tenggat waktu tugas (deadline).
*   **Catatan Pembicara (Speaker Notes):**
    > "Sebagai kesimpulan, pemodelan formal ini membuktikan bahwa aturan bisnis Gabara LMS telah dirancang dengan solid. Logika dasar sistem terbukti aman dari inkonsistensi. Ke depannya, model ini dapat diperluas untuk mencakup sistem penilaian dan manajemen tenggat waktu pengumpulan tugas. Terima kasih atas perhatiannya, kami buka sesi tanya jawab."
