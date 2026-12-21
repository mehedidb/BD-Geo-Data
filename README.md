# Bangladesh Geo Data (Division to Village)

Automated Bangladesh administrative geography dataset (Division → District → Upazila/Thana → Union/Paurashava/City → Mouza → Village) with field-verified **ward numbers**, **mouza mappings**, and **GPS coordinates**.

> Last synced: **21 Dec 2026, 17:42 (Asia/Dhaka)** · Branch: `main`

## Coverage Summary

| Metric | Count | Notes |
| --- | ---: | --- |
| Divisions | 8 | Top-level administrative divisions |
| Districts | 65 | One JSON file per district under `districts/` |
| Upazilas / Thanas | 562 | Linked by `divisionCode` & `districtCode` |
| Unions / Paurashavas / Wards | 4,977 | Includes `type` & ward list |
| Mouzas | 63,584 | BBS mouza hierarchy |
| Villages | 105,524 | 0 custom-added |
| Ward Coverage | 14.3% | 15,103 villages with ward |
| GPS Pin Coverage | 0% | 3 villages with `latitude` / `longitude` |

## Repository Structure

```text
├── README.md                  # Auto-generated documentation & coverage table
├── manifest.json              # Machine-readable metadata, coverage & SHA-256 checksums
├── divisions.json             # 8 divisions
├── districts.json             # 64 districts
├── upazilas.json              # All upazilas / thanas
├── community-types.json       # Village community-type lookup
├── districts/
│   ├── 01.json                # Per-district nested tree (upazilas → unions → mouzas → villages)
│   └── ... (65 files)
├── api/                       # Sorted flat static REST API endpoints (ready for dropdowns & filtering)
│   ├── index.json
│   ├── divisions.json
│   ├── districts.json
│   ├── upazilas.json
│   ├── unions.json
│   ├── mouzas/{districtCode}.json
│   └── villages/{districtCode}.json
└── exports/
    └── villages-flat.csv      # UTF-8 CSV for Excel, MySQL, PostgreSQL & Python
```

## Quick Usage

### Direct URLs (Raw GitHub & jsDelivr CDN)

- **Raw Base URL:** `https://raw.githubusercontent.com/mehedidb/BD-Geo-Data/main/`
- **jsDelivr CDN Base URL:** `https://cdn.jsdelivr.net/gh/mehedidb/BD-Geo-Data@main/`
- **Manifest:** `https://raw.githubusercontent.com/mehedidb/BD-Geo-Data/main/manifest.json`
- **Flat API Index:** `https://cdn.jsdelivr.net/gh/mehedidb/BD-Geo-Data@main/api/index.json`
- **Flat Villages (per district, e.g. Dhaka `26`):** `https://cdn.jsdelivr.net/gh/mehedidb/BD-Geo-Data@main/api/villages/26.json`
- **Flat CSV:** `https://raw.githubusercontent.com/mehedidb/BD-Geo-Data/main/exports/villages-flat.csv`

### Static REST API (Sorted Flat Arrays)

```ts
const API = 'https://cdn.jsdelivr.net/gh/mehedidb/BD-Geo-Data@main/api';

// 1. Cascading dropdowns (sorted by geoCode / code)
const divisions = await fetch(`${API}/divisions.json`).then((r) => r.json());
const districts = await fetch(`${API}/districts.json`).then((r) => r.json());
const upazilas = await fetch(`${API}/upazilas.json`).then((r) => r.json());
const unions = await fetch(`${API}/unions.json`).then((r) => r.json());

// 2. Load flat, sorted villages for a specific district (e.g. Dhaka = "26")
const dhakaVillages = await fetch(`${API}/villages/26.json`).then((r) => r.json());
const gpsReady = dhakaVillages.filter((v) => v.latitude !== null && v.ward);
```

### Nested District Tree (JavaScript / TypeScript)

```ts
const BASE_URL = 'https://cdn.jsdelivr.net/gh/mehedidb/BD-Geo-Data@main/';

const dhaka = await fetch(`${BASE_URL}districts/26.json`).then((r) => r.json());
for (const upazila of dhaka.upazilas) {
  for (const union of upazila.unions) {
    for (const mouza of union.mouzas) {
      for (const village of mouza.villages) {
        // village.nameBn, village.ward, village.latitude, village.longitude
      }
    }
  }
}
```

### Python

```python
import requests

url = "https://raw.githubusercontent.com/mehedidb/BD-Geo-Data/main/api/villages/26.json"
data = requests.get(url, timeout=30).json()
print("Loaded records:", len(data))
```

### curl

```bash
curl -s "https://raw.githubusercontent.com/mehedidb/BD-Geo-Data/main/api/index.json" | head -n 40
```

## Village JSON Schema

```json
{
  "code": "080",
  "bbsNewCode": "080",
  "geoCode": "40010825346080",
  "nameBn": "হাড়িখালী",
  "nameEn": "Harikhali",
  "ward": "১নং ওয়ার্ড",
  "latitude": 22.123456,
  "longitude": 89.654321,
  "communityType": "muslim",
  "isCustomAdded": false
}
```

## Branch Promotion Workflow

This repository receives automated commits on branch `main`. If you maintain a separate `production` branch, review the diff on GitHub and merge `main` → `production` via Pull Request after verification.

## District Index (65)

| Code | District | Upazilas | Mouzas | Villages | Ward % | GPS % | File |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| 26 | ঢাকা (Dhaka) | 1 | 2 | 2 | 100% | 50% | `districts/_template.json` |
| 01 | বাগেরহাট (Bagerhat) | 9 | 786 | 1,134 | 8% | 0% | `districts/01.json` |
| 03 | বান্দরবান (Bandarban) | 7 | 122 | 2,193 | 8% | 0% | `districts/03.json` |
| 04 | বরগুনা (Barguna) | 6 | 303 | 647 | 7.7% | 0% | `districts/04.json` |
| 06 | বরিশাল (Barishal) | 10 | 1190 | 1,504 | 21.6% | 0% | `districts/06.json` |
| 09 | ভোলা (Bhola) | 7 | 448 | 546 | 16.5% | 0% | `districts/09.json` |
| 10 | বগুড়া (Bogura) | 12 | 1915 | 3,180 | 15.2% | 0% | `districts/10.json` |
| 12 | ব্রাহ্মণবাড়িয়া (Brahmanbaria) | 9 | 1014 | 1,446 | 11.3% | 0% | `districts/12.json` |
| 13 | চাঁদপুর (Chandpur) | 8 | 1134 | 1,550 | 20.7% | 0% | `districts/13.json` |
| 15 | চট্টগ্রাম (Chattogram) | 25 | 1169 | 1,885 | 30.3% | 0% | `districts/15.json` |
| 18 | চুয়াডাঙ্গা (Chuadanga) | 4 | 415 | 754 | 21.8% | 0% | `districts/18.json` |
| 19 | কুমিল্লা (Cumilla) | 17 | 2784 | 3,863 | 7.9% | 0% | `districts/19.json` |
| 22 | কক্সবাজার (Cox's Bazar) | 8 | 238 | 1,429 | 13.4% | 0% | `districts/22.json` |
| 26 | ঢাকা (Dhaka) | 54 | 1248 | 3,543 | 52% | 0% | `districts/26.json` |
| 27 | দিনাজপুর (Dinajpur) | 13 | 2141 | 2,527 | 15.6% | 0% | `districts/27.json` |
| 29 | ফরিদপুর (Faridpur) | 9 | 1106 | 2,065 | 7.1% | 0% | `districts/29.json` |
| 30 | ফেনী (Feni) | 6 | 601 | 677 | 14.9% | 0% | `districts/30.json` |
| 32 | গাইবান্ধা (Gaibandha) | 7 | 1175 | 1,392 | 10.3% | 0% | `districts/32.json` |
| 33 | গাজীপুর (Gazipur) | 7 | 840 | 1,436 | 34.3% | 0% | `districts/33.json` |
| 35 | গোপালগঞ্জ (Gopalganj) | 5 | 673 | 997 | 10.4% | 0% | `districts/35.json` |
| 36 | হবিগঞ্জ (Habiganj) | 8 | 1382 | 2,366 | 8.7% | 0% | `districts/36.json` |
| 38 | জয়পুরহাট (Joypurhat) | 5 | 755 | 1,055 | 17.8% | 0% | `districts/38.json` |
| 39 | জামালপুর (Jamalpur) | 7 | 900 | 1,724 | 14.1% | 0% | `districts/39.json` |
| 41 | যশোর (Jashore) | 8 | 1399 | 1,883 | 22.4% | 0% | `districts/41.json` |
| 42 | ঝালকাঠি (Jhalokati) | 4 | 438 | 525 | 13.1% | 0% | `districts/42.json` |
| 44 | ঝিনাইদহ (Jhenaidah) | 6 | 989 | 1,504 | 19.1% | 0% | `districts/44.json` |
| 46 | খাগড়াছড়ি (Khagrachhari) | 9 | 153 | 2,032 | 9.4% | 0% | `districts/46.json` |
| 47 | খুলনা (Khulna) | 14 | 820 | 1,357 | 15.5% | 0% | `districts/47.json` |
| 48 | কিশোরগঞ্জ (Kishoreganj) | 13 | 1021 | 1,900 | 12.7% | 0% | `districts/48.json` |
| 49 | কুড়িগ্রাম (Kurigram) | 9 | 656 | 2,769 | 10.1% | 0% | `districts/49.json` |
| 50 | কুষ্টিয়া (Kushtia) | 6 | 824 | 1,152 | 14.1% | 0% | `districts/50.json` |
| 51 | লক্ষ্মীপুর (Lakshmipur) | 5 | 553 | 619 | 16.5% | 0% | `districts/51.json` |
| 52 | লালমনিরহাট (Lalmonirhat) | 5 | 403 | 593 | 16.5% | 0% | `districts/52.json` |
| 54 | মাদারীপুর (Madaripur) | 4 | 586 | 1,242 | 11.6% | 0% | `districts/54.json` |
| 55 | মাগুরা (Magura) | 4 | 548 | 779 | 8% | 0% | `districts/55.json` |
| 56 | মানিকগঞ্জ (Manikganj) | 7 | 1361 | 1,769 | 3.6% | 0% | `districts/56.json` |
| 57 | মেহেরপুর (Meherpur) | 3 | 220 | 378 | 27% | 0% | `districts/57.json` |
| 58 | মৌলভীবাজার (Moulvibazar) | 7 | 1043 | 2,225 | 8.2% | 0% | `districts/58.json` |
| 59 | মুন্সীগঞ্জ (Munshiganj) | 6 | 685 | 1,015 | 7.6% | 0% | `districts/59.json` |
| 61 | ময়মনসিংহ (Mymensingh) | 13 | 2338 | 2,995 | 9.8% | 0% | `districts/61.json` |
| 64 | নওগাঁ (Naogaon) | 11 | 2592 | 2,890 | 3.7% | 0.1% | `districts/64.json` |
| 65 | নড়াইল (Narail) | 3 | 472 | 712 | 9.6% | 0% | `districts/65.json` |
| 67 | নারায়ণগঞ্জ (Narayanganj) | 5 | 816 | 1,530 | 25.5% | 0% | `districts/67.json` |
| 68 | নরসিংদী (Narsingdi) | 6 | 670 | 1,197 | 15% | 0% | `districts/68.json` |
| 69 | নাটোর (Natore) | 7 | 1347 | 1,532 | 11.7% | 0% | `districts/69.json` |
| 70 | চাঁপাইনবাবগঞ্জ (Chapainawabganj) | 5 | 852 | 1,491 | 17.5% | 0% | `districts/70.json` |
| 72 | নেত্রকোণা (Netrokona) | 10 | 1672 | 2,443 | 7.1% | 0% | `districts/72.json` |
| 73 | নীলফামারী (Nilphamari) | 6 | 442 | 539 | 25.6% | 0% | `districts/73.json` |
| 75 | নোয়াখালী (Noakhali) | 9 | 1061 | 1,165 | 13.1% | 0% | `districts/75.json` |
| 76 | পাবনা (Pabna) | 9 | 1444 | 1,833 | 14.8% | 0% | `districts/76.json` |
| 77 | পঞ্চগড় (Panchagarh) | 5 | 452 | 1,335 | 4.5% | 0% | `districts/77.json` |
| 78 | পটুয়াখালী (Patuakhali) | 8 | 625 | 1,010 | 9.2% | 0% | `districts/78.json` |
| 79 | পিরোজপুর (Pirojpur) | 7 | 450 | 733 | 12.1% | 0% | `districts/79.json` |
| 81 | রাজশাহী (Rajshahi) | 13 | 1876 | 2,269 | 25.3% | 0% | `districts/81.json` |
| 82 | রাজবাড়ী (Rajbari) | 5 | 886 | 1,068 | 9.1% | 0% | `districts/82.json` |
| 84 | রাঙ্গামাটি (Rangamati) | 10 | 183 | 2,225 | 6.8% | 0% | `districts/84.json` |
| 85 | রংপুর (Rangpur) | 8 | 1301 | 1,896 | 31.3% | 0% | `districts/85.json` |
| 86 | শরীয়তপুর (Shariatpur) | 6 | 686 | 1,438 | 9.9% | 0% | `districts/86.json` |
| 87 | সাতক্ষীরা (Satkhira) | 7 | 971 | 1,620 | 8.3% | 0% | `districts/87.json` |
| 88 | সিরাজগঞ্জ (Sirajganj) | 9 | 1540 | 2,388 | 8.5% | 0% | `districts/88.json` |
| 89 | শেরপুর (Sherpur) | 5 | 500 | 958 | 12.2% | 0% | `districts/89.json` |
| 90 | সুনামগঞ্জ (Sunamganj) | 11 | 1729 | 3,051 | 4.2% | 0% | `districts/90.json` |
| 91 | সিলেট (Sylhet) | 13 | 1819 | 3,841 | 12.2% | 0% | `districts/91.json` |
| 93 | টাঙ্গাইল (Tangail) | 12 | 2117 | 2,948 | 14.5% | 0% | `districts/93.json` |
| 94 | ঠাকুরগাঁও (Thakurgaon) | 5 | 703 | 760 | 15.5% | 0% | `districts/94.json` |
