# C++ & Unreal Engine 5 — 16-Week Non-Game Engineering Roadmap

![Language](https://img.shields.io/badge/Language-C%2B%2B20-00599C?style=flat-square&logo=cplusplus)
![Engine](https://img.shields.io/badge/Engine-Unreal%20Engine%205-0E1128?style=flat-square&logo=unrealengine)
![Progress](https://img.shields.io/badge/Progress-0%2F16%20Weeks-blue?style=flat-square)
![Status](https://img.shields.io/badge/Status-In%20Progress-yellow?style=flat-square)

Dokumentasi perjalanan belajar terstruktur selama **16 minggu (~160 jam)** dari fondasi C++ modern hingga membangun dua aplikasi portfolio *non-game* di Unreal Engine 5 (UE5) dengan standar *packaging* dan *deployment* industri.

## Target Portfolio Akhir
1. **Project #24 — Interactive 3D Anatomy / Mechanical Explorer:** Aplikasi eksplorasi model 3D *data-driven* dengan kamera orbit, *exploded view*, *X-Ray/Isolate mode*, dan *UI UMG C++ binding*.
2. **Project #23 — Real-Time 3D Data Analytics Dashboard:** Dashboard visualisasi data 3D *real-time* dari REST API/GeoJSON dengan optimasi rendering ribuan objek menggunakan `InstancedStaticMesh` dan *offline fallback*.

---

## Ringkasan Progres Modul

| Modul | Fokus Utama | Jadwal | Status | Deliverable Utama |
| :--- | :--- | :--- | :---: | :--- |
| **Modul 1** | Fondasi C++ Modern (Unreal-Oriented) | Minggu 1–3 | ⬜ Belum Mulai | CLI Data Inventory Parser (`.h`/`.cpp`) |
| **Modul 2** | Fondasi Arsitektur C++ di UE5 | Minggu 4–6 | ⬜ Belum Mulai | Prototipe Interaksi Raycast + UMG C++ |
| **Modul 3** | **Project #24:** Interactive 3D Explorer | Minggu 7–10 | ⬜ Belum Mulai | Aplikasi 3D Explorer (*Offline*) |
| **Modul 4** | **Project #23:** Real-Time 3D Data Dashboard | Minggu 11–14 | ⬜ Belum Mulai | Dashboard 3D *Live API* (60+ FPS) |
| **Modul 5** | Packaging, CI/CD & Enterprise Deployment | Minggu 15–16 | ⬜ Belum Mulai | Shipping Installer + Skrip `RunUAT` + Demo |

> **Legenda Status:** ⬜ Belum Mulai · 🟨 Sedang Berjalan · ✅ Selesai

---

## Struktur Repositori

```text
.
├── 01-cpp-fundamentals/         # Latihan & mini-project CLI C++ (Modul 1)
├── 02-ue5-foundations/          # Prototipe dasar UE5 C++ (Modul 2)
├── 03-project-24-3d-explorer/   # Source code & config Project #24 (Modul 3)
├── 04-project-23-3d-dashboard/  # Source code & config Project #23 (Modul 4)
├── 05-packaging-deployment/     # Skrip RunUAT, Inno Setup (.iss), & catatan Pixel Streaming
├── media/                       # Screenshot, GIF progres, & hasil profiling Unreal Insights
└── notes/                       # Catatan teknis, arsitektur kelas, & troubleshooting error
```

---

## Checklist Progres Mingguan (16 Minggu)

### Modul 1: Fondasi C++ Modern (Minggu 1–3)

#### Minggu 1 — Compiler, Sintaks Dasar & STL
- [ ] Setup compiler (MSVC / Clang / GCC) dan IDE (Rider / Visual Studio / VS Code)
- [ ] Memahami siklus *Preprocessing → Compiling → Linking* & perbedaan *Compiler vs Linker Error*
- [ ] Menguasai tipe primitif, `const`, `auto`, `static_cast`, `enum class`, dan `struct`
- [ ] Praktik kontainer STL dasar: `std::string`, `std::vector`, `std::unordered_map`
- [ ] **Deliverable:** Program CLI pembaca data teks yang menyimpan item ke `std::vector<ItemStruct>`

#### Minggu 2 — Memory Management, Pointer & Reference
- [ ] Memahami perbedaan memori **Stack vs Heap** (`new` / `delete`)
- [ ] Praktik *Pass by Value*, *Pass by Reference* (`const T&`), dan *Pass by Pointer* (`T*`)
- [ ] Menerapkan `nullptr` checking serta memahami *dangling pointer* & *memory leak*
- [ ] Menggunakan *Smart Pointers* (`std::unique_ptr`, `std::shared_ptr`)
- [ ] **Deliverable:** Refactor program Minggu 1 menggunakan *smart pointers* dan referensi tanpa *memory leak*

#### Minggu 3 — OOP, Modularisasi, Templates & Lambda
- [ ] Implementasi `class`, *initializer list*, *inheritance*, `virtual`/`override`, dan *abstract class*
- [ ] Pemisahan file header (`.h`) dan source (`.cpp`), `#pragma once`, serta **Forward Declaration**
- [ ] Dasar *Templates* (`template <typename T>`) dan *Lambda Expressions*
- [ ] **Deliverable:** *CLI Data Inventory Parser* modular lengkap dengan pencarian & *formatter interface*

---

### Modul 2: Fondasi Arsitektur C++ di UE5 (Minggu 4–6)

#### Minggu 4 — Setup UE5, Build System & Reflection
- [ ] Instalasi UE5 + integrasi IDE, memahami `.uproject`, `*.Build.cs`, UBT, UHT, dan *Live Coding*
- [ ] Praktik makro refleksi: `UCLASS()`, `USTRUCT()`, `UPROPERTY()`, `UFUNCTION()`
- [ ] Menggunakan tipe data Unreal (`FString`, `FName`, `TArray`, `TMap`, `FVector`, `TObjectPtr`)
- [ ] **Deliverable:** Proyek UE5 C++ pertama *compile* bersih dan mencetak log transformasi lewat `UE_LOG`

#### Minggu 5 — Gameplay Framework, Lifecycle & Enhanced Input
- [ ] Memahami hierarki `UObject` → `AActor` → `APawn` → `APlayerController` & `UGameInstanceSubsystem`
- [ ] Praktik *Actor Lifecycle* (`Constructor`, `BeginPlay`, `Tick`, `EndPlay`)
- [ ] Binding **Enhanced Input System** (`UInputAction`, `UInputMappingContext`) dari C++
- [ ] **Deliverable:** *Custom Pawn* & *PlayerController* yang merespons input mouse/keyboard penuh dari C++

#### Minggu 6 — Raycasting, Delegates, Dynamic Material & UMG C++
- [ ] Implementasi *Mouse Raycasting* (`GetHitResultUnderCursor`)
- [ ] Membuat komunikasi *decoupled* menggunakan `DECLARE_DYNAMIC_MULTICAST_DELEGATE`
- [ ] Manipulasi warna & *opacity* saat *runtime* via `UMaterialInstanceDynamic`
- [ ] Binding UI UMG dari C++ menggunakan `UUserWidget` dan `meta = (BindWidget)`
- [ ] **Deliverable:** Level mini 3 kubus; saat diklik warna berubah via C++ dan nama objek tampil di HUD

---

### Modul 3: Project #24 — Interactive 3D Explorer (Minggu 7–10)

#### Minggu 7 — Setup Repo, Aset 3D & Skema DataTable
- [ ] Setup Git + Git LFS dan `.gitignore` khusus UE5
- [ ] Mengunduh & mengimpor model 3D ber-part terpisah (`.fbx`/`.glb`) dengan *pivot* konsisten
- [ ] Membuat `FPartMetadataRow` (`FTableRowBase`) di C++ dan mengimpor `.csv` menjadi `UDataTable`
- [ ] **Deliverable:** Proyek #24 siap dengan seluruh *Static Mesh* & `UDataTable` metadata aktif

#### Minggu 8 — Sistem Kamera Orbit Profesional
- [ ] Membangun `AOrbitCameraPawn` dengan `USpringArmComponent` dan `UCameraComponent`
- [ ] Implementasi kontrol *Orbit*, *Pan*, dan *Zoom* dengan batas *clamp* min/max
- [ ] Menambahkan fungsi `FocusOnLocation()` menggunakan interpolasi halus (`FMath::VInterpTo`)
- [ ] **Deliverable:** Kamera 3D interaktif mulus dengan fitur fokus otomatis ke target

#### Minggu 9 — Interaksi, Exploded View & Visual States
- [ ] Membuat `IInspectableInterface` (`OnHoverStart`, `OnHoverEnd`, `OnSelected`, `SetVisualState`)
- [ ] Membangun `AInspectablePartActor` dengan dukungan *Highlight* & *X-Ray* via *Dynamic Material*
- [ ] Membangun `AAssemblyManager` untuk fitur `SetExplodeAlpha()`, `IsolatePart()`, dan `SetGlobalXRay()`
- [ ] **Deliverable:** Mekanisme *exploded view*, *X-Ray*, dan *Isolate* berjalan stabil dari C++

#### Minggu 10 — HUD UMG, Outline Shader & Finalisasi #24
- [ ] Membangun `UExplorerHUDWidget` (*Explode Slider*, *Search Box*, tombol *X-Ray/Isolate/Reset*, *Detail Panel*)
- [ ] Menghubungkan `AExplorerPlayerController` dengan UI via *Delegate*
- [ ] Memasang *Post-Process Volume* + *Custom Depth Stencil* untuk *outline* objek terpilih
- [ ] **Deliverable:** **Project #24 selesai** berjalan stabil di Editor tanpa *bug* kritikal

---

### Modul 4: Project #23 — Real-Time 3D Data Analytics Dashboard (Minggu 11–14)

#### Minggu 11 — Inisialisasi Proyek & Re-use Fondasi
- [ ] Inisialisasi proyek #23 dan memindahkan `AOrbitCameraPawn` serta pola kontroler dari #24
- [ ] Menambahkan modul `"HTTP"`, `"Json"`, dan `"JsonUtilities"` pada `Build.cs`
- [ ] Mendefinisikan `FDataPoint` (`USTRUCT`) sesuai skema API publik pilihan (USGS Earthquake / Open-Meteo)
- [ ] **Deliverable:** Kerangka proyek #23 ter-compile bersih dengan modul jaringan & kamera orbit aktif

#### Minggu 12 — Asynchronous HTTP/JSON Pipeline & Offline Fallback
- [ ] Membangun `UDataFetchSubsystem` (`UGameInstanceSubsystem`) menggunakan `FHttpModule` asinkron
- [ ] Implementasi *parsing* JSON dengan `FJsonSerializer::Deserialize` ke `TArray<FDataPoint>`
- [ ] Menambahkan *auto-refresh* berkala via `FTimerManager` dan menyiarkan data via *Multicast Delegate*
- [ ] Implementasi *Offline Fallback* membaca `Content/Data/MockData.json` via `FFileHelper`
- [ ] **Deliverable:** Pipeline data *live* API & mode *offline fallback* teruji berjalan stabil

#### Minggu 13 — High-Performance Rendering (ISM & Heatmap Shader)
- [ ] Menyiapkan peta 3D datar atau bola dunia (*3D Globe*) sebagai dasar visualisasi
- [ ] Membangun `ADataVisualizerActor` menggunakan `UInstancedStaticMeshComponent` (ISM)
- [ ] Menulis konversi koordinat `Latitude/Longitude` ke 3D (*Planar* / *Spherical-to-Cartesian*)
- [ ] Membuat Master Material membaca `PerInstanceCustomData` untuk gradasi warna *heatmap* di GPU
- [ ] **Deliverable:** Ratusan hingga ribuan batang data 3D ter-render dinamis dalam 1 *draw call*

#### Minggu 14 — Interaksi ISM, Filter UI & Profiling Performa
- [ ] Menangani klik pada ISM melalui `FHitResult::Item` untuk mengambil detail dari `CachedDataArray`
- [ ] Membangun `UDashboardHUDWidget` (*Tooltip*, *slider* filter nilai, status *Live/Offline*, *FPS Counter*)
- [ ] Melakukan *profiling* menggunakan `stat fps`, `stat unit`, `stat scenerendering`, dan **Unreal Insights**
- [ ] **Deliverable:** **Project #23 selesai** dengan performa stabil (target 60+ FPS)

---

### Modul 5: Packaging, CI/CD & Enterprise Deployment (Minggu 15–16)

#### Minggu 15 — Shipping Build, Asset Stripping & RunUAT CLI
- [ ] Mengonfigurasi `Shipping` build, *Use Pak File*, dan *Use Io Store* pada kedua proyek
- [ ] Melakukan *asset stripping* (menonaktifkan plugin tak terpakai & mendaftarkan `MockData.json`)
- [ ] Menulis skrip otomatis build via **Unreal Automation Tool (`RunUAT`)**
- [ ] **Deliverable:** Paket `Shipping` (`.exe`) kedua proyek berhasil di-build otomatis via CLI

#### Minggu 16 — Installer, Pixel Streaming Demo & Publikasi Portfolio
- [ ] Membuat installer Windows menggunakan **Inno Setup** (`.iss`) lengkap dengan prasyarat UE5
- [ ] Menguji coba lokal **Pixel Streaming** untuk menjalankan aplikasi UE5 di browser Chrome
- [ ] Merekam video demo *showcase* (60–90 detik) + mengambil screenshot *Unreal Insights*
- [ ] Melengkapi `README.md` masing-masing proyek (diagram arsitektur Mermaid) dan unggah build ke **GitHub Releases**
- [ ] **Deliverable:** **2 Portfolio Siap Publikasi** (repo bersih, *playable installer*, dan video demo)

---

## Devlog Mingguan

Catat progres, *bug* menarik, dan solusi setiap akhir pekan di bawah ini.

<details>
<summary><strong>Week 01 — Setup C++ & Dasar STL</strong> (Tanggal: YYYY-MM-DD)</summary>

- **Yang dipelajari:** ...
- **Tantangan & Solusi:** ...
- **Commit / PR:** `[link-commit]`

</details>

<details>
<summary><strong>Week 02 — Memory, Pointer & Smart Pointers</strong> (Tanggal: YYYY-MM-DD)</summary>

- **Yang dipelajari:** ...
- **Tantangan & Solusi:** ...
- **Commit / PR:** `[link-commit]`

</details>

<!-- Duplikasi blok <details> di atas untuk Minggu 03 sampai Minggu 16 -->

---

## Environment & Tools
- **OS:** Windows / Linux
- **Compiler:** MSVC / Clang
- **IDE:** Visual Studio / JetBrains Rider / VS Code
- **Engine:** Unreal Engine 5.x
- **Version Control:** Git + Git LFS
- **Packaging:** Unreal Automation Tool (`RunUAT`) + Inno Setup

---

## Portfolio Showcase (Akan Diisi di Minggu 16)

| Proyek | Demo Video | Playable Build | Arsitektur & Repo |
| :--- | :--- | :--- | :--- |
| **#24 Interactive 3D Explorer** | *(Coming Soon)* | *(GitHub Releases)* | `./03-project-24-3d-explorer` |
| **#23 Real-Time 3D Data Dashboard** | *(Coming Soon)* | *(GitHub Releases)* | `./04-project-23-3d-dashboard` |
