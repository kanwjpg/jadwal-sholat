# Waktu Sholat

Prayer times for 34 cities in Indonesia, **calculated in the browser** with astronomical formulas. No ads, no account, no server, and it keeps working offline once the page has loaded.

**Live demo:** https://kanwjpg.github.io/jadwal-sholat/

## Features

- Countdown to the next prayer, with a progress bar
- Imsak, Subuh, Terbit, Dzuhur, Ashar, Maghrib, Isya
- 34 cities across WIB, WITA and WIT, or your own location through the "Lokasiku" button
- Gregorian and Hijri dates
- Share link: `?kota=Bogor` opens straight to that city
- Follows light or dark mode from your device

## Calculation method

| Parameter | Value |
| --- | --- |
| Subuh | sun 20° below the horizon |
| Isya | sun 18° below the horizon |
| Ashar | shadow length 1× (Syafi'i) |
| Sunrise / Maghrib | 0.833° (refraction + solar radius) |
| Ihtiyath | +2 minutes (−2 for sunrise) |
| Imsak | Subuh − 10 minutes |

Solar position uses the standard low-precision algorithm (solar declination + equation of time). Results may differ by 1–2 minutes from your area's official schedule. For worship, always check against your local mosque.

## Stack

Vanilla HTML, CSS and JavaScript, about 250 lines with no libraries.

---
Made by [@kanwjpg](https://github.com/kanwjpg) · [kanawa.id](https://kanawa.id)
