# Strategy – GeoNames Database System

## Deskripsi Singkat
Dokumen ini menggambarkan strategi teknis dan arsitektural dalam pengelolaan, pengembangan, dan optimasi sistem database GeoNames, mencakup strategi query, indeks, partisi, caching, dan pembaruan data.

---

## Diagram Strategi Arsitektur (PlantUML – Component Diagram)

```plantuml
@startuml GeoNames_Strategy

skinparam component {
  BackgroundColor #EBF5FB
  BorderColor #1A5276
  FontColor #1B2631
  ArrowColor #1F618D
}
skinparam database {
  BackgroundColor #FEF9E7
  BorderColor #B7950B
}
skinparam node {
  BackgroundColor #EAFAF1
  BorderColor #1E8449
}
skinparam cloud {
  BackgroundColor #FDEDEC
  BorderColor #CB4335
}

title Arsitektur Sistem GeoNames

cloud "Sumber Data" {
  [GeoNames.org Dump] as DUMP
  [GeoNames API] as EXTAPI
}

node "ETL Layer" {
  [Parser & Validator] as PARSER
  [Transformer] as TRANSFORM
  [Loader (LOAD DATA INFILE)] as LOADER
}

node "Database Layer" {
  database "MySQL Primary" {
    [geoname] as T1
    [countryinfo] as T2
    [alternatename] as T3
    [postalCodes] as T4
    [timeZones] as T5
    [admin1/2 Codes] as T6
  }
  database "MySQL Replica" as REPLICA
}

node "Application Layer" {
  [Search Service] as SEARCH
  [Geocoding Service] as GEO
  [Timezone Resolver] as TZ
  [Postal Lookup] as POSTAL
}

node "Cache Layer" {
  [Redis Cache] as REDIS
}

node "Client / Consumer" {
  [Web App] as WEB
  [Mobile App] as MOBILE
  [Third-party API] as THIRD
}

DUMP --> PARSER : raw .txt files
EXTAPI --> PARSER : HTTP pull
PARSER --> TRANSFORM : clean data
TRANSFORM --> LOADER : validated rows
LOADER --> T1
LOADER --> T2
LOADER --> T3
LOADER --> T4
LOADER --> T5
LOADER --> T6

T1 --> REPLICA : replication
T2 --> REPLICA : replication

REPLICA --> SEARCH : read queries
REPLICA --> GEO : read queries
REPLICA --> TZ : read queries
REPLICA --> POSTAL : read queries

SEARCH --> REDIS : cache results
GEO --> REDIS : cache coords
TZ --> REDIS : cache timezone

REDIS --> WEB
REDIS --> MOBILE
REDIS --> THIRD

@enduml
```

---

## Strategi 1: Indexing & Query Optimization

```plantuml
@startuml Strategy_Index

skinparam activity {
  BackgroundColor #D5F5E3
  BorderColor #1E8449
}

start
:Identifikasi query paling sering digunakan;
if (Query berdasarkan nama?) then (ya)
  :Gunakan INDEX pada kolom\ngeoname.name & geoname.asciiname;
  :Pertimbangkan FULLTEXT INDEX\nuntuk pencarian partial;
else (tidak)
  if (Query berdasarkan koordinat?) then (ya)
    :Gunakan SPATIAL INDEX\natau bounding-box filter;
    :Optimalkan dengan R-Tree index;
  else (tidak)
    if (Query berdasarkan kode pos?) then (ya)
      :INDEX pada postalCodes.postal_code\ndan postalCodes.country;
    else
      :INDEX pada country, admin1, fcode\nsesuai pola filter;
    endif
  endif
endif
:Monitor dengan EXPLAIN ANALYZE;
:Sesuaikan query plan jika perlu;
stop

@enduml
```

### Rekomendasi Indeks Tambahan

| Tabel | Kolom | Tipe Indeks | Alasan |
|---|---|---|---|
| `geoname` | `(country, fclass, fcode)` | Composite | Filter tipe fitur per negara |
| `geoname` | `name` | FULLTEXT | Pencarian nama partial |
| `alternatename` | `alternateName` | FULLTEXT | Pencarian multi-bahasa |
| `postalCodes` | `(country, postal_code)` | Composite | Lookup kode pos per negara |
| `geoname` | `(latitude, longitude)` | Composite | Filter bounding-box geografis |

---

## Strategi 2: Partisi Data

```plantuml
@startuml Strategy_Partition

skinparam rectangle {
  BackgroundColor #EBF5FB
  BorderColor #2980B9
}

rectangle "Tabel geoname (11M+ baris)" {
  rectangle "Partition: Africa\n(country IN AF countries)" as P1
  rectangle "Partition: Asia\n(country IN AS countries)" as P2
  rectangle "Partition: Europe\n(country IN EU countries)" as P3
  rectangle "Partition: Americas\n(country IN AM countries)" as P4
  rectangle "Partition: Oceania\n(country IN OC countries)" as P5
  rectangle "Partition: Others\n(remaining)" as P6
}

note bottom
  Strategi: LIST PARTITION berdasarkan kode negara
  Keuntungan: Query per region lebih cepat
  Pertimbangan: Perlu didefinisikan saat CREATE TABLE
end note

@enduml
```

**Contoh DDL Partisi:**
```sql
ALTER TABLE geoname
PARTITION BY LIST COLUMNS(country) (
    PARTITION p_asia   VALUES IN ('ID','IN','CN','JP','KR','TH','VN','PH','MY','SG'),
    PARTITION p_europe VALUES IN ('DE','FR','GB','IT','ES','NL','PL','RU','SE','CH'),
    PARTITION p_africa VALUES IN ('NG','EG','ZA','KE','ET','GH','TZ','UG','MZ','CM'),
    PARTITION p_amer   VALUES IN ('US','BR','MX','CA','AR','CO','CL','PE','VE','BO'),
    PARTITION p_others VALUES IN (DEFAULT)
);
```

---

## Strategi 3: Caching

| Level Cache | Teknologi | Data yang Di-cache | TTL |
|---|---|---|---|
| Application Cache | Redis | Hasil pencarian nama kota | 1 jam |
| Application Cache | Redis | Lookup kode pos | 24 jam |
| Application Cache | Redis | Data negara & benua | 7 hari |
| Query Cache | MySQL Query Cache | Query berulang (deprecated di MySQL 8) | — |
| CDN | Cloudflare | Response API statis | 1 hari |

---

## Strategi 4: Update & Sinkronisasi Data

```plantuml
@startuml Strategy_Sync

skinparam activity {
  BackgroundColor #FEF9E7
  BorderColor #D4AC0D
}

start
:Cron job harian (02:00 UTC);
:Unduh file dump terbaru dari GeoNames.org;
:Bandingkan checksum dengan versi sebelumnya;
if (Ada perubahan?) then (ya)
  :Parse dan validasi data baru;
  :INSERT/UPDATE ke tabel staging;
  :Verifikasi integritas data staging;
  if (Validasi lulus?) then (ya)
    :SWAP staging ke tabel produksi\n(RENAME TABLE / pt-online-schema-change);
    :Invalidasi cache Redis yang relevan;
    :Catat log pembaruan;
  else (tidak)
    :Kirim notifikasi error ke tim;
    :Rollback ke data sebelumnya;
  endif
else (tidak)
  :Skip, tidak ada pembaruan;
endif
:Selesai;
stop

@enduml
```

---

## Strategi 5: High Availability & Backup

| Strategi | Implementasi | Keterangan |
|---|---|---|
| **Read Replica** | MySQL Group Replication / ProxySQL | Distribusi beban query baca |
| **Backup Harian** | `mysqldump` + kompresi gzip | Disimpan di object storage (S3/GCS) |
| **Point-in-Time Recovery** | Binary Log (binlog) aktif | Pemulihan hingga ke menit tertentu |
| **Failover Otomatis** | Orchestrator / MHA | Promosi replica jika primary down |
| **Connection Pooling** | ProxySQL / PgBouncer | Manajemen koneksi efisien |

---

## Strategi 6: Keamanan Data

- **Prinsip Least Privilege**: Buat user terpisah untuk read-only (aplikasi) dan read-write (ETL)
- **Enkripsi at-rest**: Aktifkan InnoDB transparent data encryption (TDE)
- **Enkripsi in-transit**: Wajibkan SSL/TLS untuk semua koneksi database
- **Audit Log**: Aktifkan MySQL Audit Plugin untuk melacak akses data sensitif
- **Masking Data**: Tidak diperlukan (data GeoNames bersifat publik), namun tetap lindungi kredensial koneksi

---

## Ringkasan Prioritas Implementasi

```plantuml
@startuml Strategy_Priority

skinparam rectangle {
  BackgroundColor #FDEDEC
  BorderColor #CB4335
}

rectangle "Prioritas Tinggi 🔴" {
  [Composite Index pada geoname]
  [FULLTEXT Index pada alternatename]
  [Redis Cache untuk pencarian]
  [Read Replica untuk query baca]
}

rectangle "Prioritas Sedang 🟡" {
  [Partisi tabel geoname]
  [Sinkronisasi data harian otomatis]
  [Connection Pooling]
}

rectangle "Prioritas Rendah 🟢" {
  [Enkripsi at-rest]
  [Audit Log]
  [Spatial Index untuk koordinat]
}

@enduml
```