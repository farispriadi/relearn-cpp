Panduan **Minggu 4 (10 jam)** memulai **Modul 2: Fondasi Arsitektur C++ di Unreal Engine 5**. Fokus minggu ini adalah menjembatani C++ modern dari Modul 1 ke "dialek" C++ Unreal: cara kerja *build system* (UHT/UBT), sistem refleksi, tipe data 3D, *Garbage Collection*, serta visualisasi debugging langsung di viewport.

Simpan proyek latihan Modul 2 di dalam folder `02-ue5-foundations/`.

---

## Hari 1 (Senin — 1,5 Jam): Setup UE5, Anatomi Proyek, & Build System (UHT/UBT)

### Materi Inti (30 Menit)

* **Setup Environment:**
* **Windows:** Instal Unreal Engine 5 via Epic Games Launcher. Pasang Visual Studio 2022 (*workload* **Game development with C++** + komponen *Windows SDK* & *.NET Desktop Build Tools*) atau JetBrains Rider (sangat direkomendasikan karena lebih cepat untuk proyek UE5).
* **Linux:** Gunakan rilis *precompiled binary* UE5 untuk Linux (berbasis compiler **Clang**), lalu pasangkan dengan JetBrains Rider atau VS Code (ekstensi `clangd`).


* **Anatomi Proyek UE5 C++:**
* `NamaProyek.uproject`: File JSON kecil yang mendaftarkan versi engine, modul C++, dan plugin aktif.
* `Source/`: Seluruh file `.h`, `.cpp`, `*.Target.cs` (target Editor/Game), dan `*.Build.cs` (daftar dependensi modul seperti `"Core"`, `"Engine"`, dan nanti `"HTTP"`/`"Json"`).
* `Content/`: Aset biner (`.uasset`, `.umap`) — dikelola oleh Git LFS.
* `Config/`: File konfigurasi `.ini` proyek.


* **Alur Kompilasi UE5:**
1. **Unreal Header Tool (UHT):** Memindai makro (`UCLASS`, `UPROPERTY`, dll.) di file `.h` dan otomatis menghasilkan file `.generated.h`.
2. **Unreal Build Tool (UBT):** Mengatur daftar file dan dependensi dari `*.Build.cs`, lalu memanggil compiler C++ (MSVC/Clang).


* **Live Coding (`Ctrl + Alt + F11`) vs Full Rebuild:**
* Gunakan **Live Coding** hanya ketika mengubah isi logika di file `.cpp`.
* **Wajib tutup UE5 Editor dan lakukan Build ulang dari IDE** setiap kali Anda mengubah file `.h`, menambah/menghapus `UPROPERTY`/`UFUNCTION`, mengubah konstruktor, atau membuat kelas C++ baru. Mengabaikan aturan ini sering menyebabkan *crash* atau properti hilang di Editor.



### Soal Latihan Praktik (60 Menit)

1. **Latihan 1A — Inisialisasi Proyek C++ Pertama:**
* Buat proyek UE5 baru bertipe **Games → Blank**, pilih **C++** (bukan Blueprint), tanpa *Starter Content*, dengan nama `UE5Foundations` di dalam folder `02-ue5-foundations/`.
* Buka `UE5Foundations.uproject` dan `Source/UE5Foundations/UE5Foundations.Build.cs` di teks editor/IDE. Catat modul apa saja yang otomatis terdaftar di `PublicDependencyModuleNames`.


2. **Latihan 1B — Kelas Actor Pertama & Uji Live Coding:**
* Dari UE5 Editor, pilih **Tools → New C++ Class → Actor**, beri nama `HelloUnrealActor`.
* Tutup Editor, buka solusi proyek di IDE, lakukan *Build* penuh hingga berhasil tanpa error, lalu buka ulang Editor dari IDE.
* Tarik `HelloUnrealActor` ke dalam level, tekan **Play (PIE)**, lalu uji ubah pesan log di `BeginPlay()` menggunakan *Live Coding* (`Ctrl + Alt + F11`).



---

## Hari 2 (Selasa — 1,5 Jam): Unreal Reflection System & Makro

### Materi Inti (30 Menit)

C++ standar tidak menyimpan informasi nama variabel dan fungsi saat program berjalan (*runtime*). UE5 menambahkan **Reflection System** melalui makro agar Editor (panel *Details*), *Garbage Collector*, *Serialization*, dan *Blueprint* dapat mengenali kelas C++ Anda.

* **Aturan Wajib Header UE5:**
1. `#include "NamaKelas.generated.h"` **harus selalu berada di baris `#include` paling bawah** pada file `.h`.
2. Setiap `UCLASS()` dan `USTRUCT()` wajib memiliki makro `GENERATED_BODY()` di baris pertama tubuh kelas/struct.


* **Specifier Paling Sering Dipakai:**

| Specifier | Kegunaan di UE5 Editor & Blueprint |
| --- | --- |
| `EditAnywhere` | Nilai variabel dapat diubah di *Blueprint Defaults* maupun *Instance* di level |
| `EditDefaultsOnly` | Hanya dapat diubah di *Blueprint Asset*, terkunci di level |
| `VisibleAnywhere` | Tampil di panel *Details* (wajib untuk pointer komponen seperti Mesh), tidak bisa diganti referensinya |
| `BlueprintReadOnly` / `BlueprintReadWrite` | Mengizinkan Blueprint membaca atau mengubah nilai variabel |
| `BlueprintCallable` | Mengizinkan fungsi C++ (`UFUNCTION`) dipanggil sebagai node di Blueprint |
| `Category="Part|Config"` | Mengelompokkan properti secara rapi di panel *Details* (tanda `|` membuat sub-kategori) |

### Soal Latihan Praktik (60 Menit)

1. **Latihan 2A — Migrasi `FPartItem` ke Dialek UE5:**
Buat header `PartTypes.h` di `Source/UE5Foundations/` berisi:
* `UENUM(BlueprintType)` bernama `EPartCategory` (`uint8`) dengan nilai `Structural`, `Mechanical`, `Electrical`, dan `Unknown` (gunakan `UMETA(DisplayName = "...")`).
* `USTRUCT(BlueprintType)` bernama `FPartSpec` berisi `PartId` (`FName`), `DisplayName` (`FString`), `Category` (`EPartCategory`), dan `WeightKg` (`float`).


2. **Latihan 2B — Ekspos Properti & Fungsi ke Editor:**
* Sertakan `PartTypes.h` di `HelloUnrealActor.h`, tambahkan variabel `UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="Part|Data") FPartSpec PartInfo;` dan `float ExplodeDistance = 150.0f;`.
* Tambahkan fungsi `UFUNCTION(BlueprintCallable, Category="Part|Actions") void PrintPartSummary() const;`.
* Build dari IDE, buka Editor, klik actor di level, ubah isi `PartInfo` langsung melalui panel **Details**, lalu tekan Play untuk melihat perubahan nilainya.



---

## Hari 3 (Rabu — 1,5 Jam): Tipe Data Unreal, Kontainer, & Matematika 3D

### Materi Inti (30 Menit)

UE5 tidak menggunakan STL (`std::string`, `std::vector`) di lapisan *gameplay* demi konsistensi performa lintas platform dan kompatibilitas refleksi.

* **Pemetaan Tipe Data C++ STL → UE5:**

| C++ Standar | Padanan UE5 | Catatan Penting |
| --- | --- | --- |
| `int` | `int32` | Menjamin ukuran tepat 32-bit di semua OS |
| `std::string` | `FString` | Dapat dimodifikasi/digabung; paling berat di antara tipe teks |
| *(ID / Key)* | `FName` | *Case-insensitive*, disimpan sebagai *hash* — sangat cepat untuk ID komponen & kunci `TMap` |
| *(UI Label)* | `FText` | Mendukung lokalisasi multi-bahasa — wajib untuk teks pada HUD/UMG |
| `std::vector<T>` | `TArray<T>` | Mendukung `.Reserve()`, `.Add()`, `.Emplace()`, `.Num()`, dan *range-based for* |
| `std::unordered_map` | `TMap<K, V>` | Gunakan `.Find(Key)` yang mengembalikan pointer `V*` (cek `nullptr` sebelum dipakai) |

* **Matematika & Sistem Koordinat 3D UE5:**
* UE5 menggunakan sistem koordinat **Left-Handed, Z-Up**: **+X** adalah depan (*Forward*), **+Y** adalah kanan (*Right*), dan **+Z** adalah atas (*Up*).
* Satuan standar adalah **sentimeter** (`100.0f` = 1 meter).
* Tiga tipe utama: `FVector` (posisi atau vektor arah X, Y, Z), `FRotator` (rotasi derajat: Pitch, Yaw, Roll), dan `FTransform` (gabungan Location, Rotation, dan Scale).



### Soal Latihan Praktik (60 Menit)

1. **Latihan 3A — Konversi Teks & Kontainer Unreal:**
Di dalam `BeginPlay()` milik actor latihan:
* Praktikkan konversi antara `FName`, `FString`, dan `FText` (`PartId.ToString()`, `FName(*Str)`, `FText::FromString(Str)`).
* Isi sebuah `TArray<FPartSpec>` (panggil `.Reserve(4)`) dan sebuah `TMap<FName, float>` (memetakan `PartId` ke `WeightKg`).
* Lakukan pencarian aman di `TMap` dengan `if (const float* FoundWeight = WeightMap.Find(FName("ENG-02")))`.


2. **Latihan 3B — Kalkulasi Vektor Explode (Fondasi Project #24):**
* Tambahkan `UPROPERTY(EditAnywhere, Category="Part|Explode") FVector ExplodeDirection = FVector(0.0f, 0.0f, 1.0f);`.
* Di `BeginPlay()`, ambil posisi awal via `const FVector StartLocation = GetActorLocation();`.
* Hitung posisi tujuan: `const FVector TargetLocation = StartLocation + ExplodeDirection.GetSafeNormal() * ExplodeDistance;`.
* Uji pemindahan actor menggunakan `SetActorLocation(TargetLocation)` dan cetak perbandingan posisi awal vs posisi akhir.



---

## Hari 4 (Kamis — 1,5 Jam): Garbage Collection, `TObjectPtr`, & Visual Debugging

### Materi Inti (30 Menit)

* **Unreal Garbage Collection (GC):** Seluruh kelas turunan `UObject` (termasuk `AActor` dan komponennya) hidup di Heap dan dibersihkan otomatis oleh GC secara berkala.
* **Aturan Kritis:** Setiap variabel anggota berupa pointer `UObject` **wajib** diberi makro `UPROPERTY()`. Jika tidak diberi `UPROPERTY()`, GC tidak mengetahui bahwa pointer itu masih dipakai dan dapat menghapus objeknya mendadak saat aplikasi berjalan.


* **`TObjectPtr<T>` vs `TWeakObjectPtr<T>`:**
* Gunakan `TObjectPtr<UStaticMeshComponent>` (standar UE5) untuk properti pointer di dalam file `.h`.
* Gunakan `TWeakObjectPtr<AActor>` untuk pengamat non-pemilik (identik dengan `std::weak_ptr` dari Minggu 2). Selalu periksa dengan `if (WeakActor.IsValid())` sebelum mengaksesnya.


* **3 Alat Debugging Harian di UE5:**
1. **Output Log (`UE_LOG`):** Gunakan `TEXT("...")` dan awali variabel `FString` dengan operator `*` untuk mengubahnya menjadi `const TCHAR*`:
```cpp
UE_LOG(LogTemp, Warning, TEXT("Part [%s] Lokasi: %s"), *PartInfo.DisplayName, *GetActorLocation().ToString());

```


2. **Pesan Layar (`GEngine->AddOnScreenDebugMessage`):** Menampilkan teks warna-warni langsung di sudut kiri atas viewport (wajib cek `if (GEngine)` terlebih dahulu).
3. **Bentuk Debug 3D (`#include "DrawDebugHelpers.h"`):** Menggambar garis, panah arah (`DrawDebugDirectionalArrow`), dan bola (`DrawDebugSphere`) di ruang 3D — sangat berguna untuk mengecek arah vektor *explode* dan *raycast*.



### Soal Latihan Praktik (60 Menit)

1. **Latihan 4A — Memasang `UStaticMeshComponent` dari C++:**
* Tambahkan `UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category="Part|Components") TObjectPtr<UStaticMeshComponent> MeshComp;` di header actor.
* Di constructor actor, buat komponennya dengan `MeshComp = CreateDefaultSubobject<UStaticMeshComponent>(TEXT("MeshComp"));` lalu tetapkan sebagai root: `RootComponent = MeshComp;`.
* Build dari IDE, lalu pasang *Static Mesh* kubus/silinder bawaan UE5 ke komponen tersebut melalui panel **Details** di Editor.


2. **Latihan 4B — Custom Log Category & Debug Helpers 3D:**
* Buat kategori log sendiri bernama `LogExplorer` (menggunakan `DECLARE_LOG_CATEGORY_EXTERN` di `.h` dan `DEFINE_LOG_CATEGORY` di `.cpp`) agar pesan Anda mudah disaring di jendela **Output Log**.
* Di `BeginPlay()`, gambar panah merah dari posisi awal menuju `TargetLocation` menggunakan `DrawDebugDirectionalArrow`, dan gambar bola hijau di titik `TargetLocation` menggunakan `DrawDebugSphere` (set parameter `bPersistentLines = true` agar tetap terlihat selama simulasi).



---

## Hari 5 (Jumat — 30 Menit Opsional): Review & Pengecekan Mandiri

Pastikan Anda mampu menjawab empat pertanyaan ini tanpa melihat catatan sebelum masuk ke deliverable akhir pekan:

* Kapan Anda aman memakai *Live Coding* (`Ctrl + Alt + F11`), dan kapan Anda wajib menutup Editor lalu *Build* ulang dari IDE?
* Mengapa `#include "NamaKelas.generated.h"` selalu harus ditempatkan pada baris `#include` terakhir di file `.h`?
* Mengapa `UE_LOG` mengharuskan penulisan `*MyFString` dengan tanda bintang di depannya?
* Apa yang bisa terjadi jika Anda menyimpan `TObjectPtr<UStaticMeshComponent>` di kelas `AActor` **tanpa** menambahkan makro `UPROPERTY()` di atasnya?

---

## Hari 6–7 (Sabtu & Minggu — 2 × 2 Jam): Deliverable Mini-Project Minggu 4

### Spesifikasi: `ADebugPartActor` — Prototipe Transformasi & Visualisasi Vektor

Bangun kelas `ADebugPartActor` yang bersih dan dapat dikonfigurasi penuh dari Editor. Proyek ini memenuhi target Minggu 4 sekaligus menjadi purwarupa langsung struktur properti komponen untuk **Project #24 (3D Explorer)**.

#### 1. Alokasi Pengerjaan Akhir Pekan

* **Sabtu (2 Jam) — Implementasi Kelas `ADebugPartActor`:**
* Buat kelas `ADebugPartActor` (`DebugPartActor.h` & `DebugPartActor.cpp`) yang memuat:
* `TObjectPtr<UStaticMeshComponent> PartMesh` sebagai `RootComponent`.
* `FPartSpec PartInfo` (`EditAnywhere`, `Category="Part|Metadata"`).
* `FVector ExplodeDirection` (`EditAnywhere`, `Category="Part|Explode"`).
* `float ExplodeDistance` (`EditAnywhere`, `meta=(ClampMin="0.0", ClampMax="1000.0")`).
* `bool bShowDebugVisuals` (`EditAnywhere`, `Category="Part|Debug"`).


* Tulis fungsi `LogTransformReport() const` yang mencetak `PartId`, `DisplayName`, `Category`, `Location`, `Rotation`, dan `TargetExplodeLocation` ke kategori `LogExplorer`.
* Tulis fungsi `DrawExplodePreview() const` menggunakan `DrawDebugDirectionalArrow` dan `DrawDebugSphere` yang dipanggil di `BeginPlay()` jika `bShowDebugVisuals` bernilai `true`.


* **Minggu (2 Jam) — Perakitan Level Uji, Verifikasi Output, & Git Commit:**
* Buat level baru bernama `L_Week04_TransformLab` di dalam `Content/Maps/`.
* Letakkan 4 instance `ADebugPartActor` di level dengan bentuk mesh berbeda (misal: Cube, Cylinder, Sphere, Cone), lalu atur `PartId`, `DisplayName`, `ExplodeDirection` (misal ke atas, ke kiri, ke kanan, ke depan), dan `ExplodeDistance` berbeda untuk masing-masing melalui panel **Details**.
* Jalankan **Play (PIE)**, verifikasi bahwa:
* Seluruh 4 objek mencetak laporan transformasi lengkap ke jendela **Output Log** (saring dengan filter `LogExplorer`).
* Panah arah dan titik tujuan *explode* masing-masing objek tergambar akurat di ruang 3D tanpa saling bertabrakan.
* Tidak ada pesan *Warning* atau *Error* merah di Output Log maupun saat Build dari IDE.


* Verifikasi status Git (`git status` dan `git lfs ls-files`) untuk memastikan folder `Binaries/`, `Intermediate/`, dan `Saved/` terabaikan oleh `.gitignore`, sementara `L_Week04_TransformLab.umap` masuk ke Git LFS.



#### 2. Kriteria Selesai & Commit Minggu 4

* Proyek `UE5Foundations` ter-compile bersih dari IDE tanpa error atau warning pada kode yang Anda tulis.
* Perbarui `README.md` di root repositori: centang item Minggu 4, ubah status **Modul 2** menjadi **🟨 Sedang Berjalan**, perbarui badge progres ke `4/16 Weeks`, dan catat *devlog* Week 04.
* Dorong perubahan ke GitHub:
```bash
git add 02-ue5-foundations/ README.md
git commit -m "feat(week04): initialize UE5 C++ project with reflection types, UPROPERTY, and transform debug logging"

```
