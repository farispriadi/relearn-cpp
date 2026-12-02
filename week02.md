Panduan **Minggu 2 (10 jam)** ini membahas inti terdalam C++ yang menjadi fondasi langsung di Unreal Engine 5: manajemen memori **Stack vs Heap**, penggunaan **Pointer & Reference**, pencegahan *crash*, serta **Smart Pointers**. Seluruh objek utama di UE5 (`UObject` dan `AActor`) hidup di memori Heap dan diakses melalui pointer—menguasai minggu ini akan memangkas drastis waktu debugging Anda saat masuk ke Unreal nanti.

Simpan seluruh latihan minggu ini di dalam folder `01-cpp-fundamentals/week02/`.

---

## Hari 1 (Senin — 1,5 Jam): Memori Stack vs Heap (`new` & `delete`)

### Materi Inti (30 Menit)

* **Stack (Otomatis & Cepat):** Variabel lokal biasa disimpan di Stack. Alokasinya sangat cepat dan memorinya langsung dibebaskan saat keluar dari blok `{ }`. Di UE5, tipe data ringan seperti `FVector`, `FRotator`, dan `FPartItem` biasanya dibuat di Stack.
* **Heap (Dinamis & Fleksibel):** Memori berkapasitas besar yang dialokasikan saat program berjalan menggunakan `new`. Objek di Heap **tetap hidup** meski fungsi pembuatnya sudah selesai, sampai dibebaskan secara manual dengan `delete`. Di UE5, seluruh `AActor` dan `UObject` selalu hidup di Heap.
* **Memory Leak:** Terjadi ketika memori di Heap dialokasikan dengan `new`, tetapi alamatnya hilang atau lupa dihapus dengan `delete` sehingga RAM terus terpakai hingga program ditutup.
* **Detektor Leak Otomatis (AddressSanitizer):** Saat belajar di Linux/WSL (GCC atau Clang), biasakan menyalakan flag `-fsanitize=address -g` agar sistem langsung melaporkan baris kode penyebab *memory leak* atau akses memori ilegal:
```bash
# GCC / Clang (Linux atau WSL) — otomatis mendeteksi leak & crash
g++ -std=c++20 -Wall -Wextra -g -fsanitize=address day1_memory.cpp -o day1_app

```


*(Di Windows MSVC, jalankan program dalam mode Debug dengan `#include <crtdbg.h>` dan `_CrtDumpMemoryLeaks()` sebelum `return 0;`.)*

### Soal Latihan Praktik (60 Menit)

1. **Latihan 1A — Inspeksi Alamat Stack vs Heap:**
Buat `day1_memory.cpp` yang menggunakan ulang `struct FPartItem` dari Minggu 1. Di dalam `main()`:
* Buat satu objek `FPartItem stackPart;` di Stack dan satu objek `FPartItem* heapPart = new FPartItem();` di Heap.
* Cetak alamat memori keduanya (`&stackPart` dan `heapPart`) serta ukuran byte-nya dengan `sizeof(FPartItem)` dan `sizeof(heapPart)`. Amati perbedaan rentang alamat memori keduanya.
* Bebaskan memori Heap dengan `delete heapPart;` lalu langsung set `heapPart = nullptr;`.


2. **Latihan 1B — Simulasi & Perbaikan Memory Leak:**
* Buat fungsi `void SimulasiLeak()` yang memanggil `FPartItem* temp = new FPartItem();` lalu selesai tanpa memanggil `delete`.
* Panggil fungsi tersebut di `main()`, compile menggunakan `-fsanitize=address -g`, lalu jalankan. Baca laporan *LeakSanitizer* yang muncul di terminal (perhatikan jumlah byte bocor dan nomor barisnya).
* Perbaiki fungsi tersebut agar membebaskan memori dengan benar, lalu jalankan ulang hingga laporan sanitasi benar-benar bersih.



---

## Hari 2 (Selasa — 1,5 Jam): Pass by Value, Reference (`&`), & Pointer (`*`)

### Materi Inti (30 Menit)

* **Pass by Value (`FPartItem item`):** Membuat salinan penuh dari data. Aman tetapi lambat dan boros memori untuk `struct` besar atau `std::vector`.
* **Pass by Reference (`FPartItem& item` / `const FPartItem& item`):** Membuat alias langsung ke variabel asli tanpa menyalin data. Referensi **tidak boleh kosong (`null`)** dan tidak bisa dipindah menunjuk ke objek lain setelah dibuat. Pola `const T&` adalah standar baku di UE5 untuk parameter baca-saja.
* **Pass by Pointer (`FPartItem* item`):** Menyimpan alamat memori suatu objek. Pointer **boleh bernilai `nullptr**` (cocok untuk objek opsional) dan dapat diarahkan ulang ke objek lain. Mengakses field objek melalui pointer menggunakan operator panah (`item->Name`).
* **Aturan Memilih Parameter:**
1. Hanya membaca data wajib → `const T&`
2. Mengubah data wajib → `T&`
3. Data bersifat opsional / bisa tidak ada → `T*` (atau `const T*`)



### Soal Latihan Praktik (60 Menit)

1. **Latihan 2A — Eksperimen 3 Mode Parameter:**
Buat `day2_params.cpp` dan tulis tiga fungsi untuk mengubah `WeightKg` milik `FPartItem`:
* `void UbahBeratByValue(FPartItem item, float beratBaru)`
* `void UbahBeratByRef(FPartItem& item, float beratBaru)`
* `void UbahBeratByPtr(FPartItem* item, float beratBaru)` (wajib diawali `if (item == nullptr) return;`).
* Panggil ketiganya secara berurutan dari `main()` pada variabel `FPartItem piston`, lalu cetak nilai `piston.WeightKg` setelah tiap pemanggilan untuk memverifikasi perilaku masing-masing.


2. **Latihan 2B — Fungsi Pencarian Nullable:**
* Tulis fungsi `const FPartItem* CariPartById(const std::vector<FPartItem>& daftar, const std::string& targetId)` yang mengembalikan alamat elemen (`&item`) jika ketemu, atau `nullptr` jika tidak ada.
* Uji dengan satu ID yang ada dan satu ID yang tidak ada di `main()`. Pastikan kode melakukan `if (hasil != nullptr)` sebelum mencetak `hasil->Name`.



---

## Hari 3 (Rabu — 1,5 Jam): Mencegah Crash (`nullptr`, Dangling Pointer, & `const`)

### Materi Inti (30 Menit)

* **Null Pointer Dereference:** Memanggil `ptr->Name` saat `ptr == nullptr` langsung memicu *Segmentation Fault / Access Violation*—penyebab *crash* nomor satu saat menulis kode C++ di UE5.
* **Dangling Pointer (Pointer Menggantung):** Pointer yang masih menyimpan alamat memori yang sudah tidak valid. Tiga penyebab tersering:
1. Memori Heap sudah di-`delete`, tetapi pointer tidak di-reset ke `nullptr`.
2. Fungsi mengembalikan alamat dari variabel lokal Stack (variabel tersebut langsung hancur begitu fungsi selesai).
3. Menyimpan pointer ke elemen di dalam `std::vector`, lalu melakukan `push_back()` hingga vector melakukan *reallocation* ke lokasi RAM baru (jebakan yang sama persis berlaku untuk `TArray` di UE5).


* **Membaca `const` pada Pointer (Baca dari Kanan ke Kiri):**
* `const FPartItem* ptr` → *pointer to const FPartItem* (nilai objek tidak boleh diubah lewat `ptr`, tetapi `ptr` boleh dipindah menunjuk ke objek lain).
* `FPartItem* const ptr` → *const pointer to FPartItem* (`ptr` terkunci ke satu alamat, tetapi isi objek boleh diubah).



### Soal Latihan Praktik (60 Menit)

1. **Latihan 3A — Membuktikan Bahaya Reallocation `std::vector`:**
Buat `day3_dangling.cpp`:
* Buat `std::vector<FPartItem> parts;` dan masukkan 2 item awal (tanpa `.reserve()`).
* Simpan alamat elemen pertama: `FPartItem* ptrAwal = &parts[0];` lalu cetak alamat `ptrAwal`.
* Tambahkan 50 item baru dengan loop `push_back()`.
* Cetak ulang alamat `ptrAwal` dibandingkan dengan `&parts[0]`. Amati bahwa keduanya kini berbeda—artinya `ptrAwal` telah menjadi *dangling pointer*.


2. **Latihan 3B — Safe Delete Helper (`Reference to Pointer`):**
* Tulis fungsi `void HapusAman(FPartItem*& ptr)` yang memanggil `delete ptr; ptr = nullptr;`.
* Jelaskan lewat komentar di kode mengapa parameternya harus `FPartItem*&` (referensi ke pointer), bukan `FPartItem*`.
* Uji pemanggilan `HapusAman(partHeap)` dua kali berturut-turut di `main()` dengan `-fsanitize=address` untuk membuktikan bahwa memanggil `delete` pada `nullptr` tidak menyebabkan *double-free crash*.



---

## Hari 4 (Kamis — 1,5 Jam): Smart Pointers (`unique_ptr`, `shared_ptr`, `weak_ptr`)

### Materi Inti (30 Menit)

Di C++ modern, pemanggilan `new` dan `delete` manual hampir selalu digantikan oleh **Smart Pointers** dari `<memory>` yang menerapkan prinsip **RAII** (*Resource Acquisition Is Initialization*): memori otomatis dibebaskan begitu objek pemiliknya hancur.

| Smart Pointer C++ | Padanan Konsep di UE5 | Aturan Kepemilikan |
| --- | --- | --- |
| `std::unique_ptr<T>` | `TUniquePtr<T>` | **Kepemilikan tunggal.** Tidak bisa di-copy, hanya bisa dipindahkan dengan `std::move()`. Pilihan *default* paling ringan. |
| `std::shared_ptr<T>` | `TSharedPtr<T>` | **Kepemilikan bersama.** Memakai *reference counter*; memori baru dihapus ketika pemilik terakhir hancur. |
| `std::weak_ptr<T>` | `TWeakPtr<T>` / `TWeakObjectPtr<T>` | **Pengamat non-pemilik.** Mengamati `shared_ptr` tanpa menahan memorinya tetap hidup. Wajib dipanggil `.lock()` sebelum dipakai. |

* **Wajib Gunakan Factory Function:** Selalu buat smart pointer memakai `std::make_unique<T>(...)` dan `std::make_shared<T>(...)` daripada `new`.

### Soal Latihan Praktik (60 Menit)

1. **Latihan 4A — Kepemilikan Tunggal dengan `std::unique_ptr`:**
Buat `day4_smartptr.cpp`:
* Buat `std::vector<std::unique_ptr<FPartItem>> gudang;`.
* Tambahkan 3 komponen memakai `std::make_unique<FPartItem>(...)`.
* Buat fungsi `void PindahkanKomponen(std::unique_ptr<FPartItem> item)` dan pindahkan salah satu elemen dengan `std::move(gudang[0])`.
* Cek apakah `gudang[0] == nullptr` setelah pemindahan.


2. **Latihan 4B — Simulasi Seleksi UI Aman (`shared_ptr` + `weak_ptr`):**
* Buat `auto piston = std::make_shared<FPartItem>(...);` sebagai objek 3D di dunia.
* Buat `std::weak_ptr<FPartItem> uiSelection = piston;` (mensimulasikan panel UI di Project #24 yang sedang menyorot sebuah objek).
* Cetak `piston.use_count()` (nilainya harus tetap `1`, bukan `2`).
* Akses data dengan aman melalui `if (auto locked = uiSelection.lock()) { ... }`.
* Panggil `piston.reset();` (simulasi objek dihapus dari scene), lalu cek ulang dengan `uiSelection.lock()` untuk memastikan UI mendeteksi objek sudah hilang tanpa *crash*.



---

## Hari 5 (Jumat — 30 Menit Opsional): Review & Pengecekan Mandiri

Pastikan Anda mampu menjelaskan empat poin ini dengan kata-kata sendiri sebelum memulai refactoring akhir pekan:

* Kapan Anda memilih `const FPartItem&` dibanding `const FPartItem*` sebagai parameter fungsi?
* Mengapa menyimpan *raw pointer* ke sebuah elemen di dalam `std::vector` sangat berisiko jika vector tersebut masih bisa bertambah ukurannya?
* Mengapa `std::unique_ptr` tidak mengizinkan operasi *copy* (`auto b = a;`), dan bagaimana cara memindahkan kepemilikannya?
* Mengapa kita tidak boleh langsung mengakses `weak_ptr->Name` tanpa memanggil `.lock()` terlebih dahulu?

---

## Hari 6–7 (Sabtu & Minggu — 2 × 2 Jam): Deliverable Mini-Project Minggu 2

### Spesifikasi: Refactor CLI Inventory Reader ke Smart Pointers + Active Selection

Salin `inventory_reader.cpp` dan `parts.csv` dari `week01/` ke `week02/inventory_smart.cpp`, lalu lakukan *refactor* arsitektur memorinya. Pola *owner* (`shared_ptr`) vs *observer* (`weak_ptr`) di sini mensimulasikan secara langsung bagaimana **Project #24 (3D Explorer)** mengelola daftar komponen dan objek yang sedang dipilih di UI.

#### 1. Alokasi Pengerjaan Akhir Pekan

* **Sabtu (2 Jam) — Refactor Ownership & Zero-Copy Passing:**
* Ubah wadah penyimpanan utama dari `std::vector<FPartItem>` menjadi `std::vector<std::shared_ptr<FPartItem>> inventory;` (pemilik tunggal data).
* Ubah indeks pencarian cepat dari indeks integer menjadi `std::unordered_map<std::string, std::weak_ptr<FPartItem>> idLookup;` (pengamat non-pemilik).
* Pastikan seluruh fungsi cetak dan filter menerima referensi konstan (`const FPartItem&` atau `const std::vector<std::shared_ptr<FPartItem>>&`) agar tidak ada satu pun salinan `struct` yang tidak perlu.
* Tulis fungsi `std::weak_ptr<FPartItem> FindPartById(...)` yang melakukan lookup aman via `.find()`.


* **Minggu (2 Jam) — Fitur Active Selection, Penghapusan Aman, & Audit Memori:**
* Tambahkan variabel `std::weak_ptr<FPartItem> activeSelection;` di dalam `main()` untuk mencatat komponen yang sedang dipilih pengguna.
* Kembangkan menu CLI dengan menambahkan 3 opsi baru:
1. **Pilih Komponen Aktif (Select by ID):** Simpan hasil pencarian ke `activeSelection`.
2. **Inspeksi Komponen Aktif (Inspect Active):** Panggil `activeSelection.lock()`. Jika valid, tampilkan detail lengkap dan `use_count()`. Jika tidak valid atau sudah terhapus, tampilkan pesan `"Tidak ada komponen aktif (atau objek telah dihapus dari memori)"`.
3. **Hapus Komponen (Delete by ID):** Hapus elemen dari `inventory` menggunakan `std::erase_if` (C++20) dan hapus kuncinya dari `idLookup`.


* **Skenario Uji Wajib:** Pilih `ENG-02` → Cek *Inspect Active* (harus tampil) → Hapus `ENG-02` → Cek *Inspect Active* lagi (harus mendeteksi `expired` dengan mulus tanpa *crash*).
* Compile dan jalankan seluruh skenario uji dengan flag `-fsanitize=address -g` hingga hasil akhir menunjukkan **0 memory leak** dan **0 invalid access**.



#### 2. Kriteria Selesai & Commit Minggu 2

* Tidak ada satu pun pemanggilan `new` atau `delete` mentah di seluruh `inventory_smart.cpp`.
* Ter-compile bersih dengan `-std=c++20 -Wall -Wextra -g -fsanitize=address` tanpa peringatan maupun laporan kebocoran memori.
* Dorong hasil pekerjaan ke GitHub dan perbarui checklist Minggu 2 di `README.md`:
```bash
git add 01-cpp-fundamentals/week02/ README.md
git commit -m "feat(week02): refactor CLI inventory reader with smart pointers and weak_ptr selection"

```



---

## Visualisasi Interaktif: Siklus Memori Stack vs Heap & Smart Pointers

Gunakan diagram interaktif di bawah ini untuk menelusuri langkah demi langkah perbedaan alamat Stack vs Heap, penyebab *dangling pointer* pada pointer manual, serta cara `shared_ptr` dan `weak_ptr` mencegah *crash* dan *memory leak*.

---

> **Inti untuk UE5:** Pola `shared_ptr` (pemilik) + `weak_ptr` (pengamat UI) yang Anda bangun pada akhir pekan ini identik secara konseptual dengan cara `UWorld` memiliki `AActor` sementara *HUD Widget* menyimpan `TWeakObjectPtr<AInspectablePartActor>` agar UI tidak pernah *crash* saat objek 3D dihancurkan.
