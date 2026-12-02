# Komposisi Dosen di Indonesia 2025: Dashboard Power BI

Dashboard Power BI (format proyek `.pbip`) tentang komposisi dosen di Indonesia tahun 2025: kecukupan dosen per program studi, sertifikasi dan karier, serta gender dan demografi.

## Isi
| Path | Keterangan |
|---|---|
| `Komposisi Dosen 2025.pbip` | Buka file ini di Power BI Desktop |
| `Komposisi Dosen 2025.Report/` | Laporan (format PBIR): 3 halaman, tema kustom |
| `Komposisi Dosen 2025.SemanticModel/` | Model data (tabel `Dosen` & `Prodi`, measure DAX) |
| `data/Dosen_clean.csv` | 312.024 baris data dosen yang sudah dibersihkan |
| `data/Prodi.csv` | 33.220 program studi beserta jumlah dosen tetap |

## Versi web (Vercel)
Folder `web/` berisi versi web dashboard yang sama: HTML statis, tanpa build, memakai data agregat `web/data.json` dan peta `web/geo.json`. `vercel.json` sudah mengarahkan Vercel ke folder ini. Cara deploy: import repo ini di [vercel.com/new](https://vercel.com/new), lalu klik **Deploy**.

Batas provinsi diambil dan disederhanakan dari [ans-4175/peta-indonesia-geojson](https://github.com/ans-4175/peta-indonesia-geojson).

## Halaman dashboard
1. **Kecukupan Dosen**: KPI, peta titik Indonesia (% prodi dengan < 5 dosen tetap per provinsi), bubble chart provinsi, serta % prodi kurang dosen per jenjang dan per bidang ilmu.
2. **Sertifikasi & Karier**: status pegawai × sertifikasi, heatmap usia × jabatan, AI Key Influencers, ribbon chart jabatan per kelompok PT.
3. **Gender & Demografi**: piramida usia, *leaky pipeline* gender per jabatan, gender per bidang ilmu, decomposition tree.

## Cara membuka
1. Clone repo ini.
2. Buka `Komposisi Dosen 2025.pbip` di Power BI Desktop.
3. Ubah parameter **FolderData** (Transform data → Manage parameters) ke path folder `data\` di komputer kamu, lalu klik **Refresh**.

## Catatan metodologi
- Hitungan dosen memakai `SUM(jumlah_dosen)` karena data sudah teragregasi. Totalnya 328.241 dosen.
- "Kecukupan" dihitung sebagai jumlah dosen tetap per prodi dibanding acuan minimal 5 dosen tetap. Data tidak memuat jumlah mahasiswa, jadi ini bukan rasio dosen:mahasiswa.
- Data berupa satu potret tahun 2025, bukan deret waktu.
