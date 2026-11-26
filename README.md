# Proyeksi Inflow, TMA & Energi PLTA Poso

Halaman web (GitHub Pages) untuk proyeksi inflow Danau Poso, TMA, dan profil ECE bulanan.

- **Model:** GR4J harian (kalibrasi 2020–2023, validasi 2024–Okt 2026) + neraca air danau (kurva tampungan gabungan danau + dam) + aturan ECE adaptif (kurva pandu ke MWL 510,1 m).
- **Data live:** Apps Script web app yang membaca Google Sheet "00. Input Data Hidrologi". Bila API tidak terjangkau, halaman memakai snapshot data s.d. 25 Nov 2026.
- **Skenario:** 9 tahun hujan historis (2016–2024) + analog El Niño 2023/24; outflow = rencana RAE atau aturan adaptif.
- Semua perhitungan berjalan di browser (`index.html`, satu file).
