# Database ERD – GeoNames

## Deskripsi Singkat
Dokumen ini menjelaskan Entity Relationship Diagram (ERD) dari database GeoNames, sebuah database geografis global yang mencakup data negara, wilayah administratif, kode pos, zona waktu, dan nama alternatif.

---

## Diagram ERD (PlantUML)

```plantuml
@startuml GeoNames_ERD

skinparam linetype ortho
skinparam entity {
  BackgroundColor #F0F8FF
  BorderColor #4A90D9
  FontColor #333333
}
skinparam note {
  BackgroundColor #FFFACD
}

entity "geoname" as GEO {
  * geonameid : int <<PK>>
  --
  name : varchar(200)
  asciiname : varchar(200)
  alternatenames : varchar(4000)
  latitude : decimal(10,7)
  longitude : decimal(10,7)
  fclass : char(1)
  fcode : varchar(10)
  country : varchar(2) <<FK>>
  cc2 : varchar(200)
  admin1 : varchar(20)
  admin2 : varchar(80)
  admin3 : varchar(20)
  admin4 : varchar(20)
  population : int
  elevation : int
  gtopo30 : int
  timezone : varchar(40) <<FK>>
  moddate : date
}

entity "countryinfo" as COUNTRY {
  * iso_alpha2 : char(2) <<PK>>
  --
  iso_alpha3 : char(3)
  iso_numeric : int
  fips_code : varchar(3)
  name : varchar(200)
  capital : varchar(200)
  areainsqkm : double
  population : int
  continent : char(2) <<FK>>
  tld : char(3)
  currency : char(3)
  currencyName : char(20)
  Phone : char(10)
  postalCodeFormat : varchar(100)
  postalCodeRegex : varchar(255)
  geonameId : int <<FK>>
  languages : varchar(200)
  neighbours : char(100)
  equivalentFipsCode : char(10)
}

entity "admin1CodesAscii" as ADMIN1 {
  * code : char(15) <<PK>>
  --
  name : text
  nameAscii : text
  geonameid : int <<FK>>
}

entity "admin2Codes" as ADMIN2 {
  * code : char(15) <<PK>>
  --
  name : text
  nameAscii : text
  geonameid : int <<FK>>
}

entity "alternatename" as ALTNAME {
  * alternatenameId : int <<PK>>
  --
  geonameid : int <<FK>>
  isoLanguage : varchar(7)
  alternateName : varchar(200)
  isPreferredName : tinyint(1)
  isShortName : tinyint(1)
  isColloquial : tinyint(1)
  isHistoric : tinyint(1)
}

entity "continentCodes" as CONTINENT {
  * code : char(2) <<PK>>
  --
  name : varchar(20)
  geonameid : int <<FK>>
}

entity "featureCodes" as FEATURE {
  * code : char(7) <<PK>>
  --
  name : varchar(200)
  description : text
}

entity "hierarchy" as HIER {
  parentId : int <<FK>>
  childId : int <<FK>>
  type : varchar(50)
}

entity "iso_languagecodes" as LANG {
  * iso_639_3 : char(4) <<PK>>
  --
  iso_639_2 : varchar(50)
  iso_639_1 : varchar(50)
  language_name : varchar(200)
}

entity "timeZones" as TZ {
  * timeZoneId : varchar(200) <<PK>>
  --
  country : char(2) <<FK>>
  GMT_offset : decimal(3,1)
  DST_offset : decimal(3,1)
  raw_offset : decimal(3,1)
}

entity "postalCodes" as POSTAL {
  country : char(2) <<FK>>
  postal_code : varchar(20)
  name : varchar(180)
  admin1_name : varchar(100)
  admin1_code : varchar(20)
  admin2_name : varchar(100)
  admin2_code : varchar(20)
  admin3_name : varchar(100)
  admin3_code : varchar(20)
  latitude : decimal(10,7)
  longitude : decimal(10,7)
  accuracy : tinyint(2)
}

' Relationships
GEO }o--|| COUNTRY       : "country → iso_alpha2"
GEO }o--|| TZ            : "timezone → timeZoneId"
GEO ||--o{ ALTNAME       : "geonameid"
GEO ||--o{ HIER          : "geonameid (parent/child)"
COUNTRY ||--o{ POSTAL    : "iso_alpha2 → country"
COUNTRY }o--|| CONTINENT : "continent → code"
COUNTRY ||--|| GEO       : "geonameId"
TZ }o--|| COUNTRY        : "country → iso_alpha2"
ADMIN1 }o--|| GEO        : "geonameid"
ADMIN2 }o--|| GEO        : "geonameid"
CONTINENT }o--|| GEO     : "geonameid"
GEO }o--|| FEATURE       : "fcode → code"

@enduml
```

---

## Deskripsi Tabel

| Tabel | Deskripsi |
|---|---|
| `geoname` | Tabel utama berisi data seluruh entitas geografis (kota, gunung, danau, dll.) |
| `countryinfo` | Informasi lengkap per negara termasuk mata uang, bahasa, dan luas wilayah |
| `admin1CodesAscii` | Kode dan nama wilayah administratif tingkat 1 (provinsi/negara bagian) |
| `admin2Codes` | Kode dan nama wilayah administratif tingkat 2 (kabupaten/kota) |
| `alternatename` | Nama alternatif untuk setiap entitas geografis dalam berbagai bahasa |
| `continentCodes` | Daftar kode dan nama benua |
| `featureCodes` | Klasifikasi tipe fitur geografis (kota, sungai, gunung, dll.) |
| `hierarchy` | Relasi hierarki parent-child antar entitas geografis |
| `iso_languagecodes` | Kode bahasa ISO 639-1/2/3 beserta nama bahasa |
| `timeZones` | Data zona waktu per negara beserta offset GMT/DST |
| `postalCodes` | Data kode pos per negara beserta koordinat geografis |

---

## Catatan Relasi Kunci

- **`geoname`** adalah tabel sentral yang dihubungkan ke hampir semua tabel lainnya via `geonameid`.
- **`countryinfo.continent`** mereferensikan `continentCodes.code`.
- **`timeZones.country`** dan **`postalCodes.country`** keduanya mereferensikan `countryinfo.iso_alpha2`.
- **`hierarchy`** memungkinkan struktur pohon (tree) pada entitas geografis tanpa batas kedalaman.