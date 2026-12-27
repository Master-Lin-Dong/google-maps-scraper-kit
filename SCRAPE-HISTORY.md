# Mosque Scrape History

A log of all mosque scraping runs performed with the Google Maps Scraper Kit.

## Alexandria, Egypt

**Date:** 2026-12-21

### Arabic Run
- **Keyword:** مسجد
- **Language:** ar | **Country:** eg
- **Grid:** 5x5 (25 tiles)
- **Options:** --no-email --no-socials --full
- **Fields:** title, address, latitude, longitude, place_id, timezone, descriptions
- **Results:** 967 unique mosques
- **Output:** `alex-mosques-ar.csv`

### English Run
- **Keyword:** mosque
- **Language:** en | **Country:** eg
- **Grid:** 5x5 (25 tiles)
- **Options:** --no-email --no-socials --full
- **Fields:** title, address, latitude, longitude, place_id, timezone, descriptions
- **Results:** 458 unique mosques
- **Output:** `alex-mosques-en.csv`

### Notes
- Arabic run yields more results because "مسجد" matches more listings in Egypt than "mosque".
- Join both files on `place_id` to populate both Arabic and English columns in the database.
- An earlier test run (`alex-mosques.csv`, 856 rows, fields: title, latitude, longitude, address) was superseded by the full runs above.

---

## Giza, Egypt

**Date:** 2026-12-27

### Arabic Run
- **Keyword:** مسجد
- **Language:** ar | **Country:** eg
- **Grid:** 5x5 (25 tiles)
- **Options:** --no-email --no-socials --full
- **Fields:** title, address, latitude, longitude, place_id, timezone, descriptions
- **Results:** _(in progress)_
- **Output:** `giza-mosques-ar.csv`

### English Run
- **Keyword:** mosque
- **Language:** en | **Country:** eg
- **Grid:** 5x5 (25 tiles)
- **Options:** --no-email --no-socials --full
- **Fields:** title, address, latitude, longitude, place_id, timezone, descriptions
- **Results:** _(pending — starts after Arabic run)_
- **Output:** `giza-mosques-en.csv`

---

## Database Field Mapping

| DB Column | Scraper Source |
|---|---|
| NameAr | `title` (Arabic run) |
| NameEn | `title` (English run) |
| AddressAr | `address` (Arabic run) |
| AddressEn | `address` (English run) |
| Location | `latitude` + `longitude` |
| TimeZoneId | `timezone` |
| SourceRef | `place_id` |
| DescriptionAr | `descriptions` (Arabic run) |
| DescriptionEn | `descriptions` (English run) |

**Join key:** `place_id` (unique Google Maps identifier, shared across language runs).

**Fields not available from Google Maps:** IqamaOffset (Fajr/Dhuhr/Asr/Maghrib/Isha), DistrictId, IsManaged, FollowerCount, and all audit columns.
