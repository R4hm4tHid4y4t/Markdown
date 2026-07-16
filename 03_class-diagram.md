# Class Diagram – GeoNames ORM Model

## Deskripsi Singkat
Dokumen ini menggambarkan Class Diagram berbasis ORM (Object-Relational Mapping) dari struktur database GeoNames. Setiap tabel direpresentasikan sebagai class dengan atribut dan relasi antar objek.

---

## Diagram Class (PlantUML)

```plantuml
@startuml GeoNames_ClassDiagram

skinparam class {
  BackgroundColor #EAF4FB
  BorderColor #2980B9
  FontColor #1B2631
  ArrowColor #1A5276
  HeaderBackgroundColor #2980B9
  HeaderFontColor #FFFFFF
}
skinparam stereotypeCBackgroundColor #AED6F1
skinparam linetype ortho

class Geoname {
  +geonameid: int
  +name: String
  +asciiname: String
  +alternatenames: String
  +latitude: Decimal
  +longitude: Decimal
  +fclass: char
  +fcode: String
  +country: String
  +cc2: String
  +admin1: String
  +admin2: String
  +admin3: String
  +admin4: String
  +population: int
  +elevation: int
  +gtopo30: int
  +timezone: String
  +moddate: Date
  --
  +getAlternateNames(): List<AlternateName>
  +getCountryInfo(): CountryInfo
  +getTimezone(): TimeZone
  +getFeatureCode(): FeatureCode
  +getChildren(): List<Geoname>
  +getParent(): Geoname
}

class CountryInfo {
  +iso_alpha2: String
  +iso_alpha3: String
  +iso_numeric: int
  +fips_code: String
  +name: String
  +capital: String
  +areainsqkm: Double
  +population: int
  +continent: String
  +tld: String
  +currency: String
  +currencyName: String
  +phone: String
  +postalCodeFormat: String
  +postalCodeRegex: String
  +geonameId: int
  +languages: String
  +neighbours: String
  +equivalentFipsCode: String
  --
  +getContinent(): ContinentCode
  +getGeoname(): Geoname
  +getPostalCodes(): List<PostalCode>
  +getTimeZones(): List<TimeZone>
}

class Admin1Code {
  +code: String
  +name: String
  +nameAscii: String
  +geonameid: int
  --
  +getGeoname(): Geoname
  +getAdmin2Codes(): List<Admin2Code>
}

class Admin2Code {
  +code: String
  +name: String
  +nameAscii: String
  +geonameid: int
  --
  +getGeoname(): Geoname
  +getAdmin1Code(): Admin1Code
}

class AlternateName {
  +alternatenameId: int
  +geonameid: int
  +isoLanguage: String
  +alternateName: String
  +isPreferredName: Boolean
  +isShortName: Boolean
  +isColloquial: Boolean
  +isHistoric: Boolean
  --
  +getGeoname(): Geoname
  +getLanguage(): IsoLanguageCode
}

class ContinentCode {
  +code: String
  +name: String
  +geonameid: int
  --
  +getGeoname(): Geoname
  +getCountries(): List<CountryInfo>
}

class FeatureCode {
  +code: String
  +name: String
  +description: String
  --
  +getGeonames(): List<Geoname>
}

class Hierarchy {
  +parentId: int
  +childId: int
  +type: String
  --
  +getParent(): Geoname
  +getChild(): Geoname
}

class IsoLanguageCode {
  +iso_639_3: String
  +iso_639_2: String
  +iso_639_1: String
  +language_name: String
  --
  +getAlternateNames(): List<AlternateName>
}

class TimeZone {
  +timeZoneId: String
  +country: String
  +GMT_offset: Decimal
  +DST_offset: Decimal
  +raw_offset: Decimal
  --
  +getCountry(): CountryInfo
  +getGeonames(): List<Geoname>
}

class PostalCode {
  +country: String
  +postal_code: String
  +name: String
  +admin1_name: String
  +admin1_code: String
  +admin2_name: String
  +admin2_code: String
  +admin3_name: String
  +admin3_code: String
  +latitude: Decimal
  +longitude: Decimal
  +accuracy: int
  --
  +getCountry(): CountryInfo
  +getAdmin1(): Admin1Code
  +getAdmin2(): Admin2Code
}

' Relationships
Geoname "1" *-- "0..*" AlternateName       : has >
Geoname "1" -- "0..*" Hierarchy            : parent/child
Geoname "0..*" --> "1" CountryInfo         : belongs to >
Geoname "0..*" --> "1" TimeZone            : uses >
Geoname "0..*" --> "1" FeatureCode         : classified by >
CountryInfo "1" --> "1" ContinentCode      : located in >
CountryInfo "1" *-- "0..*" PostalCode      : has >
CountryInfo "1" *-- "0..*" TimeZone        : has >
Admin1Code "1" *-- "0..*" Admin2Code       : contains >
Admin1Code "1" --> "1" Geoname            : references >
Admin2Code "1" --> "1" Geoname            : references >
AlternateName "0..*" --> "1" IsoLanguageCode : in language >
ContinentCode "1" --> "1" Geoname          : references >

@enduml
```

---

## Deskripsi Class

### `Geoname` *(Class Utama)*
Merepresentasikan entitas geografis apa pun — kota, desa, gunung, sungai, dan lainnya. Menjadi pusat relasi di seluruh sistem.

### `CountryInfo`
Menyimpan metadata lengkap sebuah negara. Terhubung ke `Geoname` melalui `geonameId` dan ke `ContinentCode` melalui kode benua.

### `Admin1Code` & `Admin2Code`
Merepresentasikan hirarki wilayah administratif. `Admin1Code` untuk provinsi/negara bagian, `Admin2Code` untuk kabupaten/kota.

### `AlternateName`
Menyimpan semua nama alternatif, transliterasi, dan terjemahan sebuah tempat dalam berbagai bahasa.

### `TimeZone`
Menyimpan informasi zona waktu termasuk offset GMT, DST, dan raw. Diasosiasikan dengan negara dan entitas geografis.

### `PostalCode`
Data kode pos lengkap dengan koordinat dan referensi wilayah administratif hingga level 3.

### `Hierarchy`
Merepresentasikan relasi parent-child antar entitas `Geoname`, memungkinkan navigasi pohon geografis.

### `FeatureCode`
Klasifikasi tipe fitur geografis (misal: `PPL` = populated place, `MT` = mountain, `STM` = stream).

### `IsoLanguageCode`
Referensi standar kode bahasa ISO 639 yang digunakan oleh tabel `AlternateName`.

---

## Mapping ORM (Contoh Anotasi JPA/Hibernate)

```java
@Entity
@Table(name = "geoname")
public class Geoname {

    @Id
    @Column(name = "geonameid")
    private Integer geonameid;

    @Column(name = "name", length = 200)
    private String name;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "country", referencedColumnName = "iso_alpha2")
    private CountryInfo countryInfo;

    @OneToMany(mappedBy = "geonameid", fetch = FetchType.LAZY)
    private List<AlternateName> alternateNames;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "timezone", referencedColumnName = "timeZoneId")
    private TimeZone timeZone;
    
    // ... getters & setters
}
```