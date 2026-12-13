# 🩺 PulmoSim TR — Akciğer Sesleri Oskültasyon Simülatörü (`v1.1`)

[![Versiyon](https://img.shields.io/badge/Versiyon-1.0-10b981?style=for-the-badge)](https://github.com)
[![Lisans](https://img.shields.io/badge/Eğitim_Lisansı-Açık_Kaynak-38bdf8?style=for-the-badge)](https://github.com)
[![Teknoloji](https://img.shields.io/badge/Motor-Web_Audio_API_Sentez-f59e0b?style=for-the-badge)](https://github.com)
[![Terminoloji](https://img.shields.io/badge/Standart-ATS_%2F_ERS_Semiyoloji-6366f1?style=for-the-badge)](https://github.com)

**Hazırlayan ve Geliştiren:** Aytekin Topçu  
**Versiyon:** 1.1

---

## 📋 Proje Hakkında

**PulmoSim TR**, tıp fakültesi öğrencileri (Dönem 3–6), intörn hekimler, asistan doktorlar ve sağlık bilimleri öğrencileri için özel olarak geliştirilmiş **interaktif bir akciğer oskültasyonu eğitim ve klinik vaka sınavı platformudur**.

Klasik ses kaydı oynatıcılarından farklı olarak **PulmoSim TR**, hiçbir harici `.mp3` veya `.wav` ses dosyasına ihtiyaç duymaz. Tarayıcı tabanlı **Web Audio API** akustik sentez motoru kullanarak 18 farklı normal, patolojik ve nadir akciğer sesini **gerçek zamanlı olarak** üretir; kullanıcının seçtiği **solunum hızına (12–26/dk)** ve **stetoskop kazancına** göre ses dalgalarını dinamik biçimde yeniden hesaplar.

---

## ✨ Temel Özellikler

### 1. 🔊 Gerçek Zamanlı Web Audio API Akustik Sentez Motoru
* **Sıfır Harici Ses Dosyası:** Pembe/beyaz gürültü üreteçleri, `BiquadFilter` (lowpass/bandpass rezonatörler), LFO (düşük frekanslı osilatörler) ve solunum fazı zarfları kullanılarak her ses fiziksel akustik prensiplerine uygun şekilde sentezlenir.
* **Dinamik Solunum Hızı Ayarı (12–26 / dk):** Bradipne, normal solunum ve takipne senaryolarında sesin inspiryum/ekspiryum sürelerini anında değiştirerek dinleme imkanı sunar.
* **Gecikmesiz Anında Durdurma:** Zamanlanmış tüm ses düğümleri anlık takip edilir; **Durdur** butonuna basıldığı milisaniyede ses kesilir.

### 2. 🫁 İnteraktif Anatomik Göğüs Haritası (Anterior & Posterior)
* **Ön (Anterior) ve Arka (Posterior) Görünüm Geçişi:** Suprasternal çentik, manubrium sterni, interkostal aralıklar, interkapuler hat ve bazal odakları içeren interaktif SVG göğüs haritası.
* **Akıllı Odak Rehberi:** Seçilen akciğer sesinin en iyi duyulduğu tipik anatomik odaklar yeşil renkle vurgulanır; kullanıcı farklı odaklara tıklayarak oskültasyon bölgelerini karşılaştırabilir.

### 3. 📈 Canlı Medikal Fonopnömogram (Osiloskop)
* Mikro-ızgaralı medikal monitör ekranında ses dalgasının anlık genliği ve frekans karakteri gerçek zamanlı çizilir.
* Solunum döngüsü fazları (**İnspiryum (I)**, **Ekspiryum (E)**, **Öksürük Manevrası**, **Sistolik Mediastinal Faz** vb.) canlı renk geçişleriyle takip edilir.

### 4. 📚 Kapsamlı Klinik Semiyoloji Kartları
Her bir akciğer sesi için tıp müfredatına uygun yapılandırılmış klinik bilgi kartı bulunur:
* **Akustik Karakter & Frekans Aralığı**
* **İnspiryum : Ekspiryum (I:E) Oranı ve Zamanlama**
* **Fizyopatoloji ve Oluşum Mekanizması**
* **İlişkili Klinik Durumlar & Ayırıcı Tanı**
* **Yatak Başı Klinik Muayene İpuçları (Clinical Pearls)**

### 5. 📝 105 Vakalık Klinik Vaka Sınavı (OSCE Simülasyonu)
* **Esnek Sınav Uzunluğu:** Kullanıcı kendi çalışma süresine göre **5 Soru (Hızlı Pratik)**, **10 Soru (Standart Sınav)**, **15 Soru (Kapsamlı Sınav)** veya **20 Soru (Uzmanlık Maratonu)** seçeneklerinden birini başlatabilir.
* **105 Özgün Klinik Senaryo:** Pediatrik acillerden geriatrik kardiyopulmoner hastalıklara, mesleki akciğer hastalıklarından postoperatif komplikasyonlara kadar 18 sesin tamamını kapsayan gerçekçi vaka kurguları ve vital bulgular (`TA`, `Nabız`, `SpO₂`, `SS`).
* **Akademik Puanlama & Harf Notu Sistemi:** 100 üzerinden puanlama, başarı yüzdesi, en uzun doğru seri istatistiği ve **AA / BA / BB / CB / FF** değerlendirme karnesi.
* **Tek Tıkla Laboratuvar Tekrarı:** Sınav sonunda hatalı yapılan veya pekiştirilmek istenen vakaların sesleri doğrudan **Oskültasyon Laboratuvarı**nda açılarak incelenebilir.

### 6. 🎨 Kullanıcı Dostu Arayüz & Tema Desteği
* **Tekli Akordeon Menü:** 5 ana kategori altında düzenli gruplandırılmış 18 akciğer sesi ve anlık arama filtresi.
* **Koyu (Dark) & Aydınlık (Light) Mod:** Gece nöbetlerinde göz yormayan koyu tema ile aydınlık sınıf/amfi ortamları için yüksek kontrastlı açık tema arasında tek tıkla geçiş.

---

## 🩺 Desteklenen 18 Akciğer Sesi ve Klinik Kapsamı

Uygulama, **ATS (American Thoracic Society)** ve **ERS (European Respiratory Society)** uluslararası akciğer sesleri terminolojisine tam uyumludur:

| Kategori | Akciğer Sesi / Semiyoloji Bulgusu | Zamanlama / Faz | Öne Çıkan Klinik Durumlar |
| :--- | :--- | :--- | :--- |
| **Normal Solunum Sesleri** | **Veziküler Solunum Sesi** | İnspiryum > Ekspiryum (`3:1`) | Sağlıklı periferik akciğer parankimi |
| **Normal Solunum Sesleri** | **Bronkoveziküler Solunum Sesi** | İnspiryum = Ekspiryum (`1:1`) | Santral hava yolları (1.-2. İKA, interkapuler) |
| **Normal Solunum Sesleri** | **Bronşiyal (Tubuler) Ses** | Ekspiryum > İnspiryum (`1:2`) | Manubrium (normal) / Lober pnömoni konsolidasyonu |
| **Normal Solunum Sesleri** | **Trakeal Solunum Sesi** | İnspiryum = Ekspiryum (Sert) | Suprasternal çentik üst hava yolu referansı |
| **Sürekli Ek Sesler** | **Wheezing (Sibilan Ronküs)** | Ağırlıklı Ekspiratuvar | Bronşiyal astım, KOAH alevlenme, akut bronşiolit |
| **Sürekli Ek Sesler** | **Ronküs (Sonor Ronküs)** | İnspiryum / Ekspiryum | Kronik bronşit, sekresyon birikimi, bronşiektazi |
| **Sürekli Ek Sesler** | **Stridor** | Ağırlıklı İnspiratuvar | Krup, epiglottit, yabancı cisim aspirasyonu (Acil) |
| **Sürekli Ek Sesler** | **Squawk** | Geç İnspiryum (`<200 ms`) | Hipersensitivite pnömonisi, interstisyel akciğer hast. |
| **Kesintili Ek Sesler** | **İnce Raller (Velcro Raller)** | Geç İnspiryum | İdiyopatik pulmoner fibrozis (İPF), kalp yetmezliği |
| **Kesintili Ek Sesler** | **Kaba Raller** | Erken İnspiryum & Ekspiryum | Şiddetli bronşiektazi, aspirasyon, ileri akciğer ödemi |
| **Nadir & Özel Bulgular** | **Amforik Solunum Sesi** | İnspiryum & Ekspiryum | Büyük tüberküloz kaverni, bronkoplevral fistül |
| **Nadir & Özel Bulgular** | **Whooping (Boğmaca Sesi)** | Öksürük Sonrası İnspiryum | *Bordetella pertussis* (Boğmaca) |
| **Nadir & Özel Bulgular** | **Post-Tussif Raller** | Öksürük Sonrası İlk İnspiryum | Erken apikal tüberküloz, erken sol kalp yetmezliği |
| **Nadir & Özel Bulgular** | **Egofoni (`"E" → "A"`)** | Vokal Fonasyon Muayenesi | Lober pnömoni, plevral efüzyon üst sınırı |
| **Nadir & Özel Bulgular** | **Bronkofoni & Fısıltı Pektorilokisi** | Vokal / Fısıltı Muayenesi | Parankim konsolidasyonu (`"99"` / `"1-2-3"` net iletimi) |
| **Diğer Patolojik Bulgular** | **Plevral Frotman** | İnspiryum & Ekspiryum (Bifazik) | Kuru plörezi, pulmoner emboli, üremik plörit |
| **Diğer Patolojik Bulgular** | **Hamman Bulgusu** | Sistol Senkronlu | Spontan pnömomediastinum, Boerhaave sendromu |
| **Diğer Patolojik Bulgular** | **Sessiz Akciğer (Silent Chest)** | Hava Akımı Yok / Minimal | Status astmatikus, tansiyon pnömotoraks, masif efüzyon |

---

## 🛠️ Teknik Mimari

* **Tek Dosya (Zero-Build) Mimarisi:** Tüm HTML5, CSS3 ve JavaScript kodları harici sunucu veya paketleyici (`npm`, `webpack` vb.) gerektirmeden doğrudan tarayıcıda çalışacak şekilde tasarlanmıştır.
* **Ses Sentezi:** Native `AudioContext`, `AudioBufferSourceNode`, `OscillatorNode`, `BiquadFilterNode`, `GainNode` ve `AnalyserNode`.
* **Arayüz & Görselleştirme:** Tailwind CSS (CDN), HTML5 `<canvas>` (yüksek DPI destekli osiloskop) ve ölçeklenebilir vektörel anatomi haritası (`SVG`).

---

## 🚀 Kurulum ve GitHub Pages ile Yayınlama

Projeyi yerel bilgisayarınızda çalıştırmak veya internet üzerinden herkesle paylaşmak oldukça basittir:

### Yerel Kullanım
1. `lung_sounds_simulator.html` (veya `index.html`) dosyasını indirin.
2. Google Chrome, Microsoft Edge, Firefox veya Safari tarayıcınızda çift tıklayarak açın.
3. En iyi akustik deneyim için **kulaklık** kullanmanız önerilir.

### GitHub Pages Üzerinden Canlı Yayınlama
1. GitHub'da yeni bir **Public** depo (repository) oluşturun.
2. Uygulama dosyasının adını **`index.html`** olarak güncelleyip `README.md` ile birlikte deponuza yükleyin.
3. Deponuzda **Settings → Pages** sekmesine gidin.
4. **Source** altından `Deploy from a branch` ve dal olarak **`main`** seçip **Save** butonuna tıklayın.
5. Birkaç dakika içinde uygulamanız `https://<kullanici-adiniz>.github.io/<depo-adi>/` adresinde yayına girecektir.

---

## ⚠️ Tıbbi Eğitim Uyarısı

Bu uygulama yalnızca **tıp eğitimi ve fizik muayene semiyolojisi pratiği** amacıyla geliştirilmiştir. Gerçek hastalarda klinik tanı, ayırıcı tanı ve tedavi kararlarının yerini alamaz.

---

## 👨‍💻 Geliştirici Bilgisi

* **Hazırlayan ve Geliştiren:** Aytekin Topçu
* **Sürüm:** `v1.1`
