Panduan **Minggu 3 (10 jam)** menutup **Modul 1 (Fondasi C++ Modern)** dengan lima konsep arsitektural yang akan Anda temui setiap hari di Unreal Engine 5: **OOP & Polymorphism**, pemisahan **`.h` / `.cpp**`, **Forward Declaration**, **Templates**, dan **Lambda Expressions**. Di akhir minggu ini, Anda menyelesaikan proyek penutup Modul 1 berupa *Modular CLI Data Inventory Parser* yang siap menjadi jembatan menuju UE5 di Minggu 4.

Simpan seluruh latihan minggu ini di dalam folder `01-cpp-fundamentals/week03/`.

---

## Hari 1 (Senin — 1,5 Jam): OOP Dasar (`class`, Encapsulation, & Initializer List)

### Materi Inti (30 Menit)

* **`struct` vs `class` di C++:** Secara teknis bedanya hanya hak akses bawaan (`struct` default `public`, `class` default `private`). Konvensi UE5 sangat konsisten: gunakan `struct` untuk paket data murni (seperti `FPartItem`), dan gunakan `class` untuk objek yang memiliki perilaku dan kontrol status internal.
* **Member Initializer List:** Selalu inisialisasi variabel anggota sebelum blok `{ }` constructor dimulai agar objek langsung dibangun sekali (bukan dibangun kosong lalu ditimpa):
```cpp
class CPartItem {
public:
    CPartItem(std::string id, std::string name, float weight)
        : Id(std::move(id)), Name(std::move(name)), WeightKg(weight) {}

    float GetWeight() const { return WeightKg; }

private:
    std::string Id;
    std::string Name;
    float WeightKg;
};

```


* **`const` Correctness pada Method:** Tambahkan `const` di akhir deklarasi fungsi baca seperti `GetWeight() const`. Tanpa tanda ini, fungsi tidak bisa dipanggil dari objek yang diterima sebagai `const CPartItem&`.
* **Composition over Inheritance:** Menyusun objek besar dari kumpulan komponen kecil di dalam `private` (pola dasar `AActor` + `UActorComponent` di UE5).

### Soal Latihan Praktik (60 Menit)

1. **Latihan 1A — Enkapsulasi & Validasi Status:**
Buat `day1_oop.cpp` berisi kelas `CPartItem` dengan field `Id`, `Name`, `Category`, dan `WeightKg` di bagian `private`:
* Tulis *constructor* memakai *member initializer list*.
* Sediakan *getter* bertanda `const` untuk semua field dan *setter* `bool SetWeight(float newWeight)` yang menolak angka kurang dari atau sama dengan nol.
* Buat fungsi bebas `void PrintPartSummary(const CPartItem& part)`. Coba hapus sementara kata kunci `const` pada `GetName()` untuk melihat pesan error compiler, lalu kembalikan lagi.


2. **Latihan 1B — Komposisi `CAssembly`:**
* Buat kelas `CAssembly` yang membungkus `std::vector<std::shared_ptr<CPartItem>> Parts;` secara `private`.
* Tambahkan method `AddPart(...)`, `GetPartCount() const`, `GetTotalWeight() const`, dan *destructor* `~CAssembly()` yang mencetak pesan ke terminal saat objek `CAssembly` dihancurkan di akhir `main()`.



---

## Hari 2 (Selasa — 1,5 Jam): Inheritance, Polymorphism, & Abstract Interface

### Materi Inti (30 Menit)

* **Polymorphism (`virtual` & `override`):** Memungkinkan satu pointer kelas induk memanggil implementasi berbeda sesuai tipe anak yang sebenarnya saat *runtime*. Selalu tulis kata kunci `override` di kelas anak agar compiler langsung memberi tahu jika ada salah ketik nama fungsi atau tipe parameter.
* **Virtual Destructor (Wajib):** Setiap kelas induk yang memiliki fungsi `virtual` wajib mendeklarasikan `virtual ~NamaBaseClass() = default;`. Jika lupa, menghapus objek turunan lewat pointer induk hanya menjalankan destructor induk dan memicu *memory leak*.
* **Abstract Class / Interface (`= 0`):** Kelas yang hanya berisi *pure virtual function* tanpa isi. Pola ini setara langsung dengan `UInterface` (seperti `IInspectableInterface` di Project #24).

### Soal Latihan Praktik (60 Menit)

1. **Latihan 2A — Polimorfisme `IOutputFormatter`:**
Buat `day2_polymorphism.cpp`:
* Definisikan interface abstrak `IOutputFormatter` dengan `virtual ~IOutputFormatter() = default;` dan `virtual std::string Format(const CPartItem& item) const = 0;`.
* Buat dua kelas turunan: `CPlainTextFormatter` (mengembalikan string baris rapi seperti `[ENG-01] Cylinder Block — 42.5 kg`) dan `CJsonFormatter` (mengembalikan string JSON `{"id":"ENG-01","name":"Cylinder Block","weight":42.5}`).
* Simpan kedua formatter dalam `std::vector<std::unique_ptr<IOutputFormatter>>` dan jalankan dalam satu loop untuk mencetak `CPartItem` yang sama dengan dua format berbeda.


2. **Latihan 2B — Simulasi `IInspectable` (Miniatur Project #24):**
* Buat interface `IInspectable` dengan dua pure virtual function: `OnHover() const` dan `OnSelect() const`.
* Turunkan ke dua kelas berbeda: `CMeshPart` (mencetak pesan sorot material) dan `CSensorNode` (mencetak pesan pembacaan nilai suhu).
* Tulis fungsi `void HandleUserClick(const IInspectable* target)` yang mengecek `nullptr` lalu memanggil `target->OnSelect()`.



---

## Hari 3 (Rabu — 1,5 Jam): Pemisahan `.h` / `.cpp`, `#pragma once`, & Forward Declaration

### Materi Inti (30 Menit)

* **Aturan Emas Pemisahan File:**
* **Header (`.h`):** Hanya berisi deklarasi kelas, *struct*, dan tanda tangan fungsi. Selalu mulai dengan `#pragma once`. **Jangan pernah** menulis `using namespace std;` di file `.h` karena akan mencemari semua file lain yang meng-include header tersebut.
* **Source (`.cpp`):** Berisi `#include "NamaKelas.h"` di baris pertama, lalu implementasi lengkap semua fungsi menggunakan `NamaKelas::NamaFungsi(...)`.


* **Forward Declaration (`class CPartItem;`):** Memberi tahu compiler bahwa nama tipe tersebut ada tanpa perlu membaca seluruh isi file `.h`-nya.
* **Cukup Forward Declaration di `.h` jika:** Anda hanya memakai tipe tersebut sebagai pointer (`CPartItem*`), referensi (`const CPartItem&`), `std::shared_ptr<CPartItem>`, atau tipe parameter/return fungsi.
* **Wajib `#include` di `.h` jika:** Anda mewarisi kelas tersebut (`class B : public A`), menyimpannya langsung *by value* sebagai member (`CPartItem LocalPart;`), atau di dalam `.cpp` saat memanggil method milik kelas tersebut.


* **Mengapa Krusial untuk UE5:** Meminimalkan `#include` di dalam `.h` mencegah *recompilation cascade* (mengubah satu header tidak memaksa UE5 mengompilasi ulang ratusan file lain) dan memecahkan *circular dependency*.
* **Kompilasi Multi-File di Terminal:**
```bash
# GCC / Clang (Linux atau WSL)
g++ -std=c++20 -Wall -Wextra -g -fsanitize=address main.cpp PartItem.cpp Assembly.cpp -o day3_app

# MSVC (Windows)
cl /std:c++20 /W4 /EHsc main.cpp PartItem.cpp Assembly.cpp /Fe:day3_app.exe

```



### Soal Latihan Praktik (60 Menit)

1. **Latihan 3A — Memecah Kelas ke 5 File Modular:**
Buat subfolder `week03/day3_modular/` dan pisahkan kode Hari 1 menjadi `PartItem.h`, `PartItem.cpp`, `Assembly.h`, `Assembly.cpp`, dan `main.cpp`.
* Pastikan di `Assembly.h` **tidak ada** `#include "PartItem.h"` — gunakan `class CPartItem;` (*forward declaration*).
* Letakkan `#include "PartItem.h"` hanya di dalam `Assembly.cpp` dan `main.cpp`.
* Compile seluruh file `.cpp` bersama-sama hingga bersih tanpa warning.


2. **Latihan 3B — Memecahkan Circular Dependency:**
Buat dua kelas di subfolder `week03/day3_circular/`:
* `Controller.h` / `Controller.cpp` (`CController` menyimpan `CHUD* HudPtr = nullptr;`).
* `HUD.h` / `HUD.cpp` (`CHUD` menyimpan `CController* OwnerController = nullptr;`).
* Uji terlebih dahulu dengan saling `#include` di kedua file `.h` untuk mengamati pesan error compiler, lalu perbaiki menggunakan *forward declaration* di kedua header dan pindahkan `#include` ke file `.cpp`.



---

## Hari 4 (Kamis — 1,5 Jam): Dasar Templates & Lambda Expressions

### Materi Inti (30 Menit)

* **Templates (`template <typename T>`):** Memungkinkan satu fungsi atau kelas bekerja untuk berbagai tipe data tanpa duplikasi kode. Semua fungsi inti UE5 seperti `TArray<T>`, `Cast<T>()`, dan `CreateDefaultSubobject<T>()` dibangun menggunakan template.
* *Aturan penting:* Implementasi fungsi template harus ditulis langsung di file **`.h`**, bukan dipisah ke `.cpp`, karena compiler perlu melihat tubuh kodenya saat menghasilkan versi spesifik tipe `T`.


* **Lambda Expressions:** Fungsi anonim yang ditulis langsung di tempat pemanggilan dengan sintaks `[capture](parameter) { isi }`.
* `[]` : tidak menangkap variabel luar.
* `[minWeight]` : menangkap salinan nilai variabel `minWeight` (**paling aman** untuk callback asinkron seperti HTTP request di Project #23 atau *timer* UE5).
* `[&]` : menangkap variabel luar lewat referensi (berbahaya jika lambda dijalankan setelah fungsi pembuatnya selesai karena memicu *dangling reference*).



### Soal Latihan Praktik (60 Menit)

1. **Latihan 4A — Header Utilitas Template (`QueryUtils.h`):**
Buat `day4_templates_lambda.cpp` dan `QueryUtils.h`. Di dalam `QueryUtils.h`, tulis dua fungsi template:
* `template <typename T> T ClampValue(T value, T minVal, T maxVal)` — uji dengan tipe `int` dan `float` (konsep yang sama dengan `FMath::Clamp` di UE5).
* `template <typename T, typename Predicate> std::vector<T> FilterItems(const std::vector<T>& items, Predicate pred)` — mengembalikan vector baru berisi elemen yang membuat `pred(item)` bernilai `true`.


2. **Latihan 4B — Sorting & Filtering Dinamis dengan Lambda:**
* Buat `std::vector<std::shared_ptr<CPartItem>>` berisi 5 komponen.
* Urutkan dari berat terberat ke teringan menggunakan `std::sort` (`<algorithm>`) dan lambda tanpa capture.
* Minta input `float minWeight` dari pengguna, lalu panggil `FilterItems` menggunakan lambda yang men-*capture* `[minWeight]` untuk menyaring komponen yang beratnya lebih dari atau sama dengan `minWeight`.



---

## Hari 5 (Jumat — 30 Menit Opsional): Review & Pengecekan Mandiri

Uji pemahaman Anda sebelum memulai deliverable akhir Modul 1 tanpa membuka catatan:

* Mengapa menghapus objek turunan lewat pointer kelas induk yang tidak punya `virtual ~Base()` menyebabkan *memory leak*?
* Kapan Anda **diperbolehkan** memakai *forward declaration* di `.h`, dan kapan Anda **wajib** memakai `#include`?
* Mengapa tubuh fungsi *template* tidak bisa diletakkan di file `.cpp` terpisah seperti fungsi biasa?
* Mengapa men-*capture* variabel lokal dengan `[&]` pada sebuah callback *timer* atau *HTTP request* asinkron sangat berisiko menyebabkan *crash*?

---

## Hari 6–7 (Sabtu & Minggu — 2 × 2 Jam): Deliverable Final Modul 1

### Spesifikasi: Modular CLI Data Inventory Parser

Lakukan *refactor* penuh pada `inventory_smart.cpp` dari Minggu 2 menjadi proyek multi-file bergaya arsitektur UE5 di folder `01-cpp-fundamentals/week03/inventory_modular/`.

#### 1. Struktur File Target

```text
01-cpp-fundamentals/week03/inventory_modular/
├── parts.csv
├── PartItem.h / PartItem.cpp          # Enum EPartCategory + kelas CPartItem terenkapsulasi
├── IOutputFormatter.h                 # Pure abstract interface (hanya header)
├── Formatters.h / Formatters.cpp      # CPlainTextFormatter & CJsonFormatter
├── QueryUtils.h                       # Fungsi template FilterItems<T, Predicate>
├── InventoryManager.h / .cpp          # Load CSV, storage shared_ptr, lookup weak_ptr, sort & delete
└── main.cpp                           # Loop menu interaktif & ganti formatter saat runtime

```

#### 2. Alokasi Pengerjaan Akhir Pekan

* **Sabtu (2 Jam) — Arsitektur Multi-File & Formatter Interface:**
* Pindahkan `CPartItem` dan fungsi konversi `EPartCategory` ke `PartItem.h/.cpp`.
* Buat `IOutputFormatter.h` dan implementasikan `CPlainTextFormatter` serta `CJsonFormatter` di `Formatters.h/.cpp`.
* Bangun `CInventoryManager` di `InventoryManager.h/.cpp` yang mengelola:
* `LoadFromCsv(const std::string& filePath)`
* `FindById(const std::string& id) const` (mengembalikan `std::weak_ptr<CPartItem>`)
* `SelectActive(const std::string& id)` dan `GetActiveSelection() const`
* `RemoveById(const std::string& id)`
* `GetAllParts() const`


* Terapkan *forward declaration* di `InventoryManager.h` dan `Formatters.h` untuk `class CPartItem;`.


* **Minggu (2 Jam) — Integrasi Template/Lambda, Menu Lengkap, & Penutupan Modul 1:**
* Hubungkan `QueryUtils.h` dan lambda ke `main.cpp` untuk menyediakan menu interaktif lengkap:
1. **Tampilkan Semua Komponen** (menggunakan formatter aktif saat ini).
2. **Ganti Format Tampilan** (beralih mulus antara *Plain Text* dan *JSON* lewat `std::unique_ptr<IOutputFormatter>`).
3. **Urutkan berdasarkan Berat (Terberat → Teringan)** menggunakan `std::sort` + lambda.
4. **Filter Berat Minimum** menggunakan template `FilterItems` + lambda `[minWeight]`.
5. **Cari / Pilih / Inspeksi / Hapus Komponen berdasarkan ID** (mempertahankan keamanan `weak_ptr` dari Minggu 2).
6. **Keluar**.


* Compile seluruh `.cpp` menggunakan `-std=c++20 -Wall -Wextra -g -fsanitize=address` (atau buat satu skrip `build.sh` / `build.bat` kecil di dalam folder agar mudah dijalankan ulang).
* Uji skenario lengkap (ganti format ke JSON → urutkan → filter → pilih objek → hapus objek → inspeksi aktif) dan pastikan hasilnya **0 warning** dan **0 memory leak**.



#### 3. Kriteria Selesai & Commit Penutup Modul 1

* Seluruh header memiliki `#pragma once`, bebas dari `using namespace std;`, dan memanfaatkan *forward declaration* dengan tepat.
* Perbarui `README.md` di root repositori: centang seluruh item Minggu 3, ubah status **Modul 1** menjadi **✅ Selesai**, ubah *badge* progres menjadi `3/16 Weeks`, dan isi *devlog* Week 03.
* Dorong ke GitHub:
```bash
git add 01-cpp-fundamentals/week03/ README.md
git commit -m "feat(week03): complete Module 1 with modular OOP CLI inventory parser"

```



---

## Visualisasi Interaktif: Dampak Forward Declaration pada Arsitektur `.h` / `.cpp`

Gunakan diagram dependensi interaktif di bawah ini untuk membandingkan efek **Include Berantai (`#include` di Header)** melawan **Forward Declaration** ketika Anda mengedit satu baris kode di `PartItem.h`. Pola inilah yang membuat kompilasi C++ di proyek Unreal Engine 5 tetap cepat.

---

> **Jembatan ke Minggu 4 (UE5):** Seluruh file yang Anda pecah minggu ini memiliki pasangan persis di Unreal Engine 5—`IOutputFormatter.h` setara dengan `IInspectableInterface.h`, `InventoryManager.h/.cpp` setara dengan `AAssemblyManager.h/.cpp`, dan *forward declaration* adalah kebiasaan wajib yang dipakai di hampir setiap header UE5 agar *Unreal Header Tool* dan compiler tetap ringan.
