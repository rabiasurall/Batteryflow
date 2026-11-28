# BatteryFlow — FPGA Tabanlı Endüstriyel Filo Şarj Optimizasyonu ve İSG Koruma Sistemi

**BatteryFlow**, lojistik depoları ve üretim tesislerindeki elektrikli forklift, transpalet ve AGV filolarının şarj süreçlerini mevcut şarj istasyonlarına veya araç BMS yazılımlarına müdahale etmeden (**non-intrusive / retrofit**) izleyen, puant saat yük dengelemesi yapan ve FPGA tabanlı donanımsal koruma sağlayan uç birim (edge) mimarisidir.

## Sistem Mimarisi
1. **Algılama Katmanı (Non-Intrusive):** Mevcut şarj kabloları üzerine kelepçelenen akım trafoları (CT) ve şarj istasyonu bölge sıcaklık sensörleri.
2. **Uç İşlem Katmanı (FPGA RTL):** Çok kanallı ADC verilerinin paralel okunması, gürültü filtreleme, RMS güç analizi ve aşırı akım/sıcaklık durumunda mikrosaniyeler içinde kontaktör/röle kesme mantığı (`safety_cutoff.vhd`).
3. **Optimizasyon ve Arayüz Katmanı:** Üç zamanlı sanayi elektrik tarifelerine (Gündüz / Puant / Gece) göre şarj zamanlaması ve canlı filo takip arayüzü.

## Klasör Yapısı
* `/fpga-rtl`: Donanımsal koruma ve sensör arayüzü için sentezlenebilir VHDL modülleri.
* `/simulation`: 50 forkliftlik depo senaryosu için üç zamanlı tarife maliyet optimizasyon betikleri.
* `index.html`: GitHub Pages üzerinde çalışan etkileşimli filo kontrol paneli (Dashboard) arayüzü.
