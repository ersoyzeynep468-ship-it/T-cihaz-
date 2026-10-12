# T-cihaz-
# DIY Smart Tracking Device (Akıllı Takip Cihazı) 🔋🛰️

Bu proje; düşük güç tüketimi, taşınabilirlik ve maliyet optimizasyonu odaklı, uçtan uca geliştirilmiş donanımsal bir lokasyon izleme/takip cihazı (Airtag alternatifi) prototipidir. Proje kapsamında hem donanım entegrasyonu (devre/batarya süreçleri) hem de mikrodenetleyici seviyesinde firmware (gömülü yazılım) geliştirme süreçleri uygulanmıştır .

## ⚙️ Teknik Özellikler & Donanım Mimarisi

- **Mikrodenetleyici:** ESP32-C3 Super Mini (Kompakt yapısı ve dahili BLE/Wi-Fi desteği nedeniyle tercih edilmiştir).
- **Güç Yönetimi:** Taşınabilirliği sağlamak amacıyla özel batarya entegrasyonu ve düşük güç tüketimi (Low Power/Deep Sleep) optimizasyonları.
- **Haberleşme:** BLE (Bluetooth Low Energy) protokolü kullanılarak akıllı telefonlar ve çevre cihazlar tarafından dinamik olarak algılanabilme yeteneği.
- **Donanım İşçiliği:** Devre tasarımı, bileşenlerin lehimlenmesi ve fiziksel prototip montaj süreçleri uçtan uca manuel olarak  gerçekleştirilmiştir.

## 🛠️ Kullanılan Teknolojiler

- **Gömülü Yazılım (Firmware):** C / C++ (Arduino IDE)
- **Donanım Bileşenleri:** ESP32-C3 Super Mini, Lityum/Polimer Batarya, Güç Devreleri
- **Prototipleme:** Lehimleme, Devre Entegrasyonu, Akıllı Telefon BLE Eşleşme Testleri

## 🧠 Bu Projede Ne Öğrendim? (Mühendislik Kazanımları)

Bu çalışma, sadece yazılımsal değil, donanımsal süreçleri de yönetme becerimi geliştiren kritik bir prototip oldu:
1. Mikrodenetleyicilerin pin şemalarını (pinout) okumayı ve register seviyesinde enerji yönetimini tecrübe ettim.
2. Fiziksel olarak devre elemanlarını bir araya getirme, güvenli lehimleme ve batarya akım/voltaj dengesi kurma kaslarımı geliştirdim.
3. BLE yayın (advertising) protokollerini inceleyerek gömülü sistemlerin mobil cihazlarla nasıl haberleştiğini pratik ettim.

