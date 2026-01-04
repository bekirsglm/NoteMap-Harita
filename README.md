# 🗺️ Note Map

Note Map, interaktif bir harita üzerinde kişisel notlarınızı ekleyip yönetmenizi sağlayan modern bir web uygulamasıdır. Kullanıcılar notları farklı kategorilerle işaretleyebilir ve konumlarını harita üzerinde görselleştirebilir.

# 📌 Özellikler

Kullanıcının mevcut konumunu algılama ve haritayı o konuma odaklama

Not ekleme, düzenleme ve silme

Notlara özel kategori ikonları: Ziyaret, Ev, İş, Park, Varsayılan

Notların tarih ve durum bilgisini gösterme

Notlara tıklayınca haritada konumuna hızlı geçiş (flyTo)

Responsive ve modern tasarım

Animasyonlu aside panel (aç/kapa efektleri)

LocalStorage desteği ile tarayıcıda verilerin saklanması

# 🎨 Teknolojiler ve Kütüphaneler

HTML5, CSS3, JavaScript (ES6 Modules)

Leaflet.js
 → Harita ve marker yönetimi

Bootstrap Icons
 → Arayüz ikonları

Google Fonts: Poppins, Fira Sans, Montserrat, Big Shoulders

# 🗂️ Dosya Yapısı
project-root/
│
├─ index.html              # Ana sayfa
├─ style.css               # Tüm stil dosyası
├─ images/
│   ├─ briefcase.png       # İş ikon
│   ├─ building.png        # Ek ikon (opsiyonel)
│   ├─ default.png         # Varsayılan ikon
│   ├─ home.png            # Ev ikon
│   ├─ park.png            # Park ikon
│   ├─ person.png          # Kullanıcı konumu ikon
│   └─ plane.png           # Ziyaret ikon
├─ js/
│   ├─ main.js             # Ana script, harita ve not yönetimi
│   ├─ helpers.js          # Tarih, status ve ikon helper fonksiyonları
│   └─ ui.js               # DOM elemanları ve ikon tanımları
└─ README.md               # Proje açıklaması

## 📝 Kullanım Notları

Kategoriler ve ikonlar:

Ziyaret → ✈️ plane.png

Ev → 🏠 home.png

İş → 💼 briefcase.png

Park → 🅿️ park.png

Varsayılan → ⚪ default.png

Not listesinde uçak simgesine tıklarsanız harita notun konumuna odaklanır.

Çöp kutusu simgesi ile notlar silinebilir (onay kutusu vardır).

Veriler localStorage üzerinde saklanır, tarayıcıyı kapatsanız bile kalır.

## 📱 Responsive Tasarım

Mobil ve tablet uyumlu, aside panel küçük ekranlarda otomatik küçülür.

Animasyonlu aç/kapa efekti ile kullanıcı deneyimi geliştirilmiştir.



# EKRAN GÖRÜNTÜSÜ

![EkranKayd2025-09-19175921-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/e5e0a6b6-581d-47cf-b111-165147abded5)

