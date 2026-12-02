Panduan **Minggu 1 (10 jam)** ini memfokuskan latihan pada perilaku khas C++ yang menjadi fondasi langsung di Unreal Engine 5: alur kompilasi, keamanan tipe data, struktur memori `struct`, serta pemetaan kontainer STL ke kontainer Unreal.

Simpan seluruh latihan minggu ini di dalam folder `01-cpp-fundamentals/week01/`.

---

## Hari 1 (Senin — 1,5 Jam): Compiler & Siklus Build

### Materi Inti (30 Menit)

* **Alur 3 Tahap Build:**
1. **Preprocessing:** Menyalin isi `#include` dan mengganti `#define` menjadi satu file teks besar.
2. **Compiling:** Menerjemahkan tiap file `.cpp` secara terpisah menjadi kode mesin biner (*object file* `.o` atau `.obj`).
3. **Linking:** Menggabungkan seluruh *object file* dan library menjadi satu executable akhir.


* **Compiler Error vs Linker Error:** *Compiler error* terjadi saat sintaks atau tipe data salah dalam satu file. *Linker error* (`undefined reference` di GCC/Clang atau `LNK2019` di MSVC) terjadi saat sebuah fungsi sudah dideklarasikan, tetapi implementasinya tidak ditemukan saat penggabungan file.
* **Flag Kompilasi Wajib:** Selalu aktifkan peringatan ketat agar kebiasaan buruk langsung terdeteksi.
```bash
# GCC / Clang (Linux atau WSL)
g++ -std=c++20 -Wall -Wextra main.cpp -o app

# MSVC (x64 Native Tools Command Prompt di Windows)
cl /std:c++20 /W4 /EHsc main.cpp

```



### Soal Latihan Praktik (60 Menit)

1. **Latihan 1A — Membedah 3 Tahap Build:**
Buat `day1_hello.cpp` sederhana yang mencetak teks dengan `std::cout`. Jalankan kompilasi tahap demi tahap di terminal:
* Hasilkan output *preprocessor* (`g++ -E day1_hello.cpp -o day1_hello.i`) lalu buka file `.i` untuk melihat ribuan baris hasil ekspansi `#include <iostream>`.
* Hasilkan *object file* (`g++ -std=c++20 -c day1_hello.cpp -o day1_hello.o`).
* Lakukan *linking* (`g++ day1_hello.o -o day1_app`) dan jalankan hasilnya.


2. **Latihan 1B — Simulasi & Perbaikan Linker Error:**
* Buat `day1_main.cpp` yang mendeklarasikan `int HitungSkor(int a, int b);` di bagian atas dan memanggilnya di `main()`, **tanpa** menulis isi fungsinya. Compile dan catat pesan *linker error*-nya.
* Buat file kedua `day1_math.cpp` yang hanya berisi definisi `int HitungSkor(int a, int b) { return a + b; }`.
* Compile dan link kedua file bersamaan (`g++ -std=c++20 -Wall -Wextra day1_main.cpp day1_math.cpp -o day1_link`) hingga berhasil berjalan.



---

## Hari 2 (Selasa — 1,5 Jam): Tipe Data Ketat, `const`, `auto`, & `static_cast`

### Materi Inti (30 Menit)

* **Ukuran & Presisi Tipe Data:** Di C++ dan UE5, tipe numerik bersifat tetap. Gunakan akhiran `f` untuk literal `float` (`3.14f`) agar tidak dianggap `double`, dan gunakan `int32_t` dari `<cstdint>` jika membutuhkan ukuran 32-bit yang konsisten lintas sistem (setara `int32` di UE5).
* **Jebakan Integer Division:** Membagi dua `int` (`5 / 2`) menghasilkan `2`, bukan `2.5`.
* **`const` vs `constexpr`:** `const` menjamin nilai tidak berubah setelah diinisialisasi saat program berjalan; `constexpr` memaksa nilai dihitung saat *compile time* (nol beban *runtime*).
* **`auto` & `static_cast`:** `auto` menyimpulkan tipe data saat *compile time* (tetap bertipe ketat). Gunakan `static_cast<float>(nilai)` alih-alih `(float)nilai` karena lebih mudah dicari dan dicek keamanannya oleh compiler.

### Soal Latihan Praktik (60 Menit)

1. **Latihan 2A — Normalisasi Data Sensor:**
Buat program `day2_sensor.cpp` yang menerima input nilai mentah sensor (`int rawValue` antara 0 sampai 1023) dan mengonversinya menjadi persentase `0.0f` sampai `1.0f`:
* Definisikan `constexpr int MaxSensorRaw = 1023;`.
* Hitung normalisasi pertama tanpa casting (`rawValue / MaxSensorRaw`) lalu bandingkan dengan `static_cast<float>(rawValue) / MaxSensorRaw`.
* Cetak kedua hasil dengan presisi 4 angka di belakang koma (`std::fixed` dan `std::setprecision(4)` dari `<iomanip>`).


2. **Latihan 2B — Eksperimen `const` & Overflow:**
* Deklarasikan `const float Gravity = 9.81f;` lalu coba ubah nilainya di baris berikutnya untuk membaca pesan error compiler.
* Uji variabel `uint8_t level = 255;`, tambahkan `1`, lalu cetak hasilnya dengan `static_cast<int>(level)` untuk mengamati perilaku *integer wrap-around* (overflow).



---

## Hari 3 (Rabu — 1,5 Jam): Kontrol Alur, `enum class`, & `struct`

### Materi Inti (30 Menit)

* **`enum class` (Scoped Enum):** Lebih aman dibanding `enum` lama karena tidak membocorkan nama ke *global scope* dan tidak otomatis berubah menjadi `int`. Pola ini dipakai penuh oleh `UENUM()` di Unreal Engine.
* **`struct` dengan Default Initializer:** Di C++, variabel lokal atau anggota `struct` yang tidak diinisialisasi berisi *garbage value* (sisa data di memori). Selalu berikan nilai bawaan:
```cpp
enum class EPartCategory { Structural, Mechanical, Electrical, Unknown };

struct FPartItem {
    std::string Id = "";
    std::string Name = "Unnamed";
    EPartCategory Category = EPartCategory::Unknown;
    float WeightKg = 0.0f;
};

```


* **Range-Based For Loop:** Biasakan menulis `for (const auto& item : daftar)` untuk membaca isi koleksi tanpa menyalin seluruh memori `struct` pada setiap iterasi.

### Soal Latihan Praktik (60 Menit)

1. **Latihan 3A — Konversi `enum class`:**
Buat file `day3_struct.cpp` yang memuat `EPartCategory` di atas, lalu tulis dua fungsi:
* `std::string CategoryToString(EPartCategory cat)` menggunakan `switch`.
* `EPartCategory StringToCategory(const std::string& text)` yang mengembalikan `EPartCategory::Unknown` jika teks tidak cocok.


2. **Latihan 3B — Pemodelan Data Komponen:**
* Gunakan `struct FPartItem`, buat array tetap (`std::array<FPartItem, 3>`) berisi 3 komponen mesin (misal: Piston, Crankshaft, Alternator).
* Tulis fungsi `void PrintPart(const FPartItem& part)` dan cetak seluruh komponen menggunakan *range-based for loop*.
* Hitung dan cetak total berat keseluruhan komponen.



---

## Hari 4 (Kamis — 1,5 Jam): Kontainer STL Dasar

### Materi Inti (30 Menit)

* **Pemetaan Langsung STL → Unreal Engine 5:**
* `std::string` → `FString`
* `std::vector<T>` → `TArray<T>`
* `std::unordered_map<K, V>` → `TMap<K, V>`


* **Performa `std::vector`:** Gunakan `.reserve(N)` jika perkiraan jumlah elemen sudah diketahui agar memori tidak dialokasi ulang berkali-kali. Akses dengan `[i]` sangat cepat tetapi tidak mengecek batas indeks; `.at(i)` mengecek batas dan melempar pengecualian jika melampaui ukuran.
* **Lookup Aman di `std::unordered_map`:** Jangan mengecek keberadaan data menggunakan `map[key]` karena operator `[]` otomatis membuat entri kosong baru jika kunci tidak ada. Gunakan `.find(key)` atau `.contains(key)` (fitur C++20).

### Soal Latihan Praktik (60 Menit)

1. **Latihan 4A — Filter Dinamis dengan `std::vector`:**
Buat `day4_stl.cpp`. Masukkan minimal 5 `FPartItem` ke dalam `std::vector<FPartItem>` (panggil `.reserve(5)` di awal). Buat fungsi `FilterByMinWeight` yang mengembalikan `std::vector<FPartItem>` baru berisi item dengan berat di atas batas yang diminta pengguna.
2. **Latihan 4B — Indeks Pencarian Cepat dengan `std::unordered_map`:**
* Buat `std::unordered_map<std::string, FPartItem> partLookup;` dengan `Id` sebagai kunci.
* Minta pengguna memasukkan sebuah `Id` lewat `std::cin`.
* Cari menggunakan `auto it = partLookup.find(inputId);`. Jika `it != partLookup.end()`, tampilkan detail item lewat `it->second`; jika tidak ditemukan, tampilkan pesan error yang jelas.



---

## Hari 5 (Jumat — 30 Menit Opsional): Review & Pengecekan Mandiri

Pastikan Anda bisa menjawab empat pertanyaan ini tanpa melihat catatan sebelum masuk ke mini-project akhir pekan:

* Apa perbedaan pesan error ketika sebuah fungsi salah ketik argumen (*compiler*) vs lupa dikompilasi file definisinya (*linker*)?
* Mengapa `for (const auto& item : list)` jauh lebih efisien daripada `for (auto item : list)` untuk `std::vector<FPartItem>`?
* Apa yang terjadi pada `std::unordered_map` jika Anda mencari kunci yang tidak ada memakai `myMap["TIDAK_ADA"]`?
* Mengapa setiap field numerik di dalam `struct` C++ sebaiknya diberi nilai awal seperti `= 0.0f`?

---

## Hari 6–7 (Sabtu & Minggu — 2 × 2 Jam): Deliverable Mini-Project Minggu 1

### Spesifikasi: CLI Part Inventory Reader

Buat program `inventory_reader.cpp` yang membaca data komponen dari file teks eksternal, menyimpannya dalam `std::vector<FPartItem>`, dan menyediakan menu pencarian interaktif. Arsitektur ini menjadi miniatur alur kerja pembacaan `DataTable` CSV untuk Project #24.

#### 1. Siapkan File Input (`parts.csv`)

Simpan file berikut di folder yang sama dengan executable:

```csv
ID,Name,Category,WeightKg
ENG-01,Cylinder Block,Structural,42.5
ENG-02,Forged Piston,Mechanical,1.8
ENG-03,Crankshaft,Mechanical,18.4
ENG-04,Alternator,Electrical,6.2
ENG-05,Starter Motor,Electrical,4.1
ENG-06,Engine Mount,Structural,3.5

```

#### 2. Alokasi Pengerjaan Akhir Pekan

* **Sabtu (2 Jam) — File Parsing & Penyimpanan Data:**
* Baca `parts.csv` baris demi baris menggunakan `std::ifstream` (`<fstream>`) dan lewati baris header pertama.
* Pecah tiap baris berdasarkan tanda koma menggunakan `std::stringstream` (`<sstream>`) dan `std::getline(ss, token, ',')`.
* Konversi kolom berat dengan `std::stof()` (bungkus dengan `try/catch` agar baris rusak tidak membuat program *crash*).
* Masukkan objek ke `std::vector<FPartItem> inventory`, lalu simpan pemetaan `Id` ke **indeks vector** di `std::unordered_map<std::string, size_t> idToIndex` (menghindari duplikasi memori objek).


* **Minggu (2 Jam) — Menu Interaktif, Validasi, & Git Commit:**
* Buat loop menu CLI dengan 4 opsi:
1. **Tampilkan Semua Komponen** (beserta jumlah item dan total berat).
2. **Cari berdasarkan ID** (lookup $O(1)$ lewat `idToIndex`).
3. **Filter berdasarkan Kategori** (Structural / Mechanical / Electrical).
4. **Filter berdasarkan Berat Minimum** (tampilkan item dengan berat lebih dari atau sama dengan input).
5. **Keluar**.


* Uji kasus negatif: file `parts.csv` tidak ditemukan, input ID salah, atau input huruf saat menu meminta angka (bersihkan status error `std::cin.clear()` dan `std::cin.ignore(...)`).



#### 3. Kriteria Selesai & Commit Minggu 1

* Program ter-compile tanpa satu pun *warning* saat menggunakan `-Wall -Wextra` (atau `/W4` di MSVC).
* Seluruh 5 opsi menu berjalan stabil dan menangani input tidak valid.
* Dorong kode ke repositori GitHub dan centang Minggu 1 pada `README.md`:
```bash
git add 01-cpp-fundamentals/week01/ README.md
git commit -m "feat(week01): complete C++ fundamentals and CLI CSV inventory reader"

```
