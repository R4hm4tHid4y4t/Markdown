# SDLC – GeoNames Database System

## Deskripsi Singkat
Dokumen ini menggambarkan Software Development Life Cycle (SDLC) untuk sistem database GeoNames, mulai dari perencanaan hingga pemeliharaan. Model yang digunakan adalah **Agile Iteratif** mengingat sifat data geografis yang terus berkembang.

---

## Diagram SDLC (PlantUML – Activity Diagram)

```plantuml
@startuml GeoNames_SDLC

skinparam backgroundColor #FAFAFA
skinparam activity {
  BackgroundColor #D6EAF8
  BorderColor #2E86C1
  FontColor #1B2631
  ArrowColor #2E86C1
}
skinparam swimlane {
  BorderColor #2E86C1
  TitleFontColor #1B2631
}

|#E8F8F5|Analisis & Perencanaan|
start
:Identifikasi kebutuhan data geografis;
:Studi kelayakan (sumber data GeoNames.org);
:Penetapan ruang lingkup\n(negara, wilayah, kode pos, zona waktu);
:Dokumentasi kebutuhan fungsional & non-fungsional;

|#FEF9E7|Desain Sistem|
:Perancangan ERD & skema database;
:Desain tabel: geoname, countryinfo,\nadmin1/2, alternatename, postalCodes, dst;
:Penentuan indeks & kunci relasi;
:Desain arsitektur query & API layer;

|#FDEDEC|Implementasi / Development|
:Pembuatan script DDL (CREATE TABLE);
:Import data dari dump GeoNames.org\n(allCountries.txt, alternateNames.txt, dst);
:Pembuatan stored procedure & view;
:Pengembangan API / layanan pencarian geografis;

|#F5EEF8|Pengujian (Testing)|
:Unit testing per tabel & relasi;
:Integration testing: join multi-tabel;
:Performance testing: query dengan 10M+ baris;
:Validasi data: koordinat, kode ISO, zona waktu;
:User Acceptance Testing (UAT);

|#E8F8F5|Deployment|
:Migrasi ke server produksi;
:Konfigurasi replikasi & backup otomatis;
:Setup monitoring query performance;
:Go-live & sosialisasi ke pengguna;

|#FEF9E7|Pemeliharaan & Pembaruan|
:Pembaruan berkala data dari GeoNames.org;
:Monitoring performa & optimasi indeks;
:Penanganan bug & permintaan fitur baru;
:Review dan iterasi ke siklus berikutnya;
stop

@enduml
```

---

## Fase SDLC Detail

### 1. 📋 Analisis & Perencanaan
| Item | Detail |
|---|---|
| **Tujuan** | Membangun sistem database geografis berbasis GeoNames yang dapat diandalkan |
| **Sumber Data** | [GeoNames.org](https://www.geonames.org/) – data dump gratis (CC BY 4.0) |
| **Pemangku Kepentingan** | Developer, GIS Analyst, Product Manager, DBA |
| **Durasi Estimasi** | 1–2 Sprint (2–4 minggu) |

**Kebutuhan Fungsional:**
- Pencarian nama tempat berdasarkan keyword (tabel `geoname`, `alternatename`)
- Lookup kode pos per negara (tabel `postalCodes`)
- Resolusi zona waktu berdasarkan koordinat (tabel `timeZones`)
- Hierarki wilayah administratif (tabel `admin1CodesAscii`, `admin2Codes`, `hierarchy`)

**Kebutuhan Non-Fungsional:**
- Query response < 200ms untuk pencarian nama kota
- Mendukung > 10 juta baris pada tabel `geoname`
- Ketersediaan sistem 99.9% (high availability)

---

### 2. 🎨 Desain Sistem
- ERD dirancang dengan 11 tabel saling berelasi
- Indeks ditetapkan pada kolom pencarian utama (`name`, `country`, `postal_code`, `latitude/longitude`)
- Desain mempertimbangkan full-text search untuk tabel `alternatename`
- Partisi tabel `geoname` dipertimbangkan untuk performa pada data besar

---

### 3. 💻 Implementasi
```
Urutan import data yang disarankan:
1. continentCodes
2. iso_languagecodes
3. countryinfo
4. timeZones
5. featureCodes
6. admin1CodesAscii
7. admin2Codes
8. geoname          ← tabel terbesar (~11 juta baris)
9. alternatename    ← tabel terbesar kedua (~20 juta baris)
10. hierarchy
11. postalCodes
```

---

### 4. 🧪 Pengujian

| Jenis Uji | Skenario | Status |
|---|---|---|
| Unit Test | INSERT/SELECT per tabel | ✅ |
| Integration Test | JOIN geoname ↔ countryinfo ↔ timeZones | ✅ |
| Performance Test | Full-text search 10M baris < 200ms | ⚠️ Perlu optimasi |
| Data Validation | Koordinat dalam range valid (-90/90, -180/180) | ✅ |
| UAT | Pencarian kota dan kode pos oleh end-user | ✅ |

---

### 5. 🚀 Deployment
- Database engine: **MySQL 8.x / MariaDB 10.6+**
- Charset: `utf8mb4` dengan collation `utf8mb4_unicode_ci`
- Rekomendasi server: 16 GB RAM, SSD NVMe, MySQL `innodb_buffer_pool_size` = 8 GB
- Backup: mysqldump harian + binlog untuk point-in-time recovery

---

### 6. 🔧 Pemeliharaan
- **Update data**: GeoNames merilis pembaruan harian di situs resminya
- **Monitoring**: Gunakan `EXPLAIN` dan `slow_query_log` untuk deteksi query lambat
- **Re-indexing**: Jadwalkan `ANALYZE TABLE` mingguan pada tabel besar
- **Versioning**: Gunakan skema migrasi (Flyway/Liquibase) untuk perubahan struktur