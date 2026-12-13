# 🩺 PulmoSim TR — Akciğer Sesleri Oskültasyon Simülatörü (`v2.0`)

**Hazırlayan ve Geliştiren:** Aytekin Topçu  
**Versiyon:** `2.0` *(Hibrit Sentez Laboratuvarı + ICBHI 2017 Gerçek Hasta Kayıtları)*  
**Canlı Demo:** [https://aytekint68-oss.github.io/pulmosim-tr/](https://aytekint68-oss.github.io/pulmosim-tr/)

---

## 📋 Proje Hakkında

**PulmoSim TR**, tıp fakültesi öğrencileri (Dönem 3–6), intörn hekimler, göğüs hastalıkları/iç hastalıkları asistanları ve sağlık bilimleri öğrencileri için geliştirilmiş **kapsamlı, ücretsiz ve tarayıcı tabanlı bir akciğer oskültasyonu eğitim platformudur**.

**Versiyon 2.0** ile birlikte platform iki temel oskültasyon yaklaşımını tek çatı altında birleştirir:
1. **Gerçek Zamanlı Akustik Sentez Laboratuvarı:** Web Audio API motoru ile **18 farklı normal, patolojik ve nadir akciğer sesini** canlı sentezler; solunum hızını (`12–26/dk`) ve göğüs duvarı parankim sönümlemesini interaktif olarak simüle eder.
2. **Gerçek Hasta Kayıtları Arşivi (ICBHI 2017):** Portekiz ve Yunanistan kliniklerinde elektronik stetoskoplarla (`WelchAllyn Meditron`, `3M Littmann 3200`) kaydedilmiş, akustik olarak güçlendirilmiş ve uzmanlarca solunum döngüleri etiketlenmiş **gerçek hasta seslerini** sunar.

---

## ✨ v2.0 Temel Özellikler

### 1. 🎛️ Sentez Oskültasyon Laboratuvarı (18 Akciğer Sesi)
* **Dinamik Solunum Hızı (`12–26 / dk`):** Bradipne, normal solunum ve takipne senaryolarında inspiryum ve ekspiryum fazlarını anlık olarak yeniden hesaplar.
* **Anatomik Parankim Sönümleme Simülasyonu:** İnteraktif ön (**Anterior**) ve arka (**Posterior**) göğüs haritasında seçili sesin **Tipik Odağına (yeşil nokta)** tıklandığında ses `%100` netlikte duyulurken; odak noktasından uzaklaşıldığında araya giren akciğer parankimi fiziğine uygun olarak ses şiddeti azalır ve tiz frekanslar alçak geçiren (`low-pass`) filtreyle doğal biçimde boğuklaşır.
* **Klinik Semiyoloji Kartları:** Her ses için akustik karakter, `I:E` oranı, fizyopatolojik mekanizma, ayırıcı tanı ve yatak başı muayene ipuçları.

### 2. 🩺 Gerçek Hasta Kayıtları Modülü (ICBHI 2017 Veri Seti)
* **Tanı ve Ek Ses Filtreleme:** *Sağlıklı Kontrol, KOAH, Pnömoni, Bronşiektazi, Bronşiolit, ÜSYE, ASYE, Astım* tanıları ile *Raller (Crackles), Wheezing, Ral + Wheezing* bulgularına göre anlık filtreleme.
* **Uzman Açıklamalı Solunum Döngüsü Zaman Çizelgesi:** Kayıt çalarken `0.0 – 8.5 sn` zaman çubuğu üzerinde hangi saniye aralığında normal solunum, ral veya wheezing duyulduğunu canlı imleç ve renk bloklarıyla gösterir.
* **Otomatik Anatomik Odak Eşleştirme:** Seçilen hastanın stetoskop yerleştirme bölgesini (`Tc`, `Al`, `Ar`, `Pl`, `Pr`, `Ll`, `Lr`) göğüs haritası üzerinde otomatik olarak işaretler.

### 3. 📈 Canlı Medikal Fonopnömogram (Osiloskop)
* Yüksek DPI destekli medikal monitör ızgarasında ses dalgasının anlık genliği ve frekans karakteri çizilir.
* İnspiryum, ekspiryum, öksürük manevrası, sistolik mediastinal faz ve aktif gerçek döngü fazları renk kodlarıyla takip edilir.

### 4. 📝 105 Vakalık Klinik Vaka Sınavı (OSCE Simülasyonu)
* **Esnek Sınav Seçenekleri:** **5 Soru** *(Hızlı Pratik)*, **10 Soru** *(Standart Sınav)*, **15 Soru** *(Kapsamlı Sınav)* ve **20 Soru** *(Uzmanlık Maratonu)*.
* **Gerçekçi Klinik Senaryolar:** Yaş, cinsiyet, anamnez, vital bulgular (`TA`, `Nabız`, `SpO₂`, `SS`) ve kör oskültasyon monitörü eşliğinde tanı koyma pratiği.
* **Akademik Değerlendirme Karnesi:** 100 üzerinden puanlama, `AA / BA / BB / CB / FF` harf notu ve hatalı yapılan vakaları tek tıkla laboratuvarda dinleme imkanı.

---

## 📖 Ayrıntılı Kullanım Kılavuzu

> **🎧 Önemli Tavsiye:** Akciğer seslerinin düşük frekanslı bileşenlerini (veziküler ses, ronküs, plevral frotman) ve ince rallerin tiz çıtırtılarını net ayırt edebilmek için uygulamayı **kulaklıkla** kullanmanız önerilir.

### Adım 1: Sentez Laboratuvarında Çalışma
1. Üst menüden **`Sentez Laboratuvarı`** sekmesine geçin.
2. Sol paneldeki **5 ana kategori** (*Normal Solunum Sesleri, Sürekli Ek Sesler, Kesintili Ek Sesler, Nadir & Özel Bulgular, Diğer Patolojik Bulgular*) altından dinlemek istediğiniz sesi seçin veya arama kutusuna hastalık/ses adı yazın.
3. **`Sesi Dinle`** butonuna basın. Orta ekrandaki **Fonopnömogram** üzerinden sesin inspiryum ve ekspiryum fazlarını izleyin.
4. **Solunum Hızı** sürgüsünü `12–26 / dk` arasında kaydırarak takipne veya bradipne durumunda sesin nasıl değiştiğini gözlemleyin.
5. Sağ paneldeki **Anatomik Göğüs Haritası** üzerinden **Ön (Anterior)** ve **Arka (Posterior)** görünümler arasında geçiş yapın:
   * **Yeşil noktalar**, seçili sesin klinik muayenede en iyi duyulduğu *Tipik Odakları* gösterir.
   * **Gri noktalara** tıklayarak sesin komşu veya uzak akciğer bölgelerine iletilirken parankim dokusu tarafından nasıl sönümlendiğini (`Parankim Ses İletimi %`) karşılaştırın.

### Adım 2: Gerçek Hasta Kayıtlarını İnceleme (ICBHI 2017)
1. Üst menüden **`Gerçek Hasta Kayıtları`** sekmesine tıklayın.
2. Sol üstteki açılır menülerden ilgilendiğiniz **Hasta Tanısını** (ör. *KOAH*, *Pnömoni*, *Bronşiektazi*) ve **Ek Ses Türünü** (ör. *Raller*, *Wheezing*) filtreleyin.
3. Listeden bir hasta seçin ve **`Kaydı Dinle`** butonuna basın.
4. Ses oynatılırken fonopnömogramın hemen altındaki **Uzman Açıklamalı Solunum Döngüleri** çubuğunu takip edin:
   * 🟩 **Yeşil bloklar:** Normal solunum döngüsü
   * 🟦 **Mavi bloklar:** Raller (*Crackles*) duyulan döngü
   * 🟨 **Sarı bloklar:** Wheezing duyulan döngü
   * 🟥 **Kırmızı bloklar:** Hem Ral hem Wheezing içeren döngü
5. Gerekirse **Kayıt Ses Kazancı** sürgüsünü `%150`'ye kadar artırarak ince detayları daha belirgin dinleyebilirsiniz.

### Adım 3: Klinik Vaka Sınavı (OSCE Pratiği)
1. Üst menüden **`Klinik Vaka Sınavı`** sekmesine geçin ve soru sayısını (`5`, `10`, `15` veya `20`) seçin.
2. Her soruda hastanın **klinik öyküsünü**, **vital bulgularını** ve **oskültasyon odağını** okuyun.
3. **`Hastayı Dinle`** butonuna basarak kör modda oskültasyon sesini dinleyin ve 4 seçenek arasından en uygun tanıyı işaretleyin.
4. Yanıtınız sonrasında ekranda beliren **fizyopatolojik açıklamayı / klinik ipucunu** inceleyip **`Sonraki Vaka`** ile ilerleyin.
5. Sınav sonunda açılan **Sonuç Karnesi**nde harf notunuzu görün ve hatalı yaptığınız soruların yanındaki **`Dinle`** butonuna tıklayarak ilgili sesi laboratuvarda tekrar inceleyin.

---

## 🩺 Desteklenen 18 Sentez Akciğer Sesi

| Kategori | Akciğer Sesi / Semiyoloji Bulgusu | Zamanlama / Faz | Öne Çıkan Klinik Durumlar |
| :--- | :--- | :--- | :--- |
| **Normal Solunum Sesleri** | **Veziküler Solunum Sesi** | İnspiryum > Ekspiryum (`3:1`) | Sağlıklı periferik akciğer parankimi |
| **Normal Solunum Sesleri** | **Bronkoveziküler Solunum Sesi** | İnspiryum = Ekspiryum (`1:1`) | Santral hava yolları (1.–2. İKA, interkapuler) |
| **Normal Solunum Sesleri** | **Bronşiyal (Tubuler) Ses** | Ekspiryum > İnspiryum (`1:2`) | Manubrium (normal) / Lober pnömoni konsolidasyonu |
| **Normal Solunum Sesleri** | **Trakeal Solunum Sesi** | İnspiryum = Ekspiryum (Sert) | Suprasternal çentik üst hava yolu referansı |
| **Sürekli Ek Sesler** | **Wheezing (Sibilan Ronküs)** | Ağırlıklı Ekspiratuvar | Bronşiyal astım, KOAH alevlenme, akut bronşiolit |
| **Sürekli Ek Sesler** | **Ronküs (Sonor Ronküs)** | İnspiryum / Ekspiryum | Kronik bronşit, sekresyon birikimi, bronşiektazi |
| **Sürekli Ek Sesler** | **Stridor** | Ağırlıklı İnspiratuvar | Krup, epiglottit, yabancı cisim aspirasyonu *(Acil)* |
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

## 📁 Depo Yapısı ve Yerel Çalıştırma

```text
pulmosim-tr/
├── index.html          # Ana uygulama arayüzü, sentez motoru ve OSCE sınav modülü
├── real_cases.json     # ICBHI 2017 gerçek hasta vakaları tanı ve döngü indeksi
├── real_audio/         # Akustik normalize edilmiş (MP3) gerçek stetoskop kayıtları
└── README.md           # Proje dokümantasyonu ve kullanım kılavuzu
```

### Yerel Bilgisayarda Çalıştırma
Tarayıcı güvenlik politikaları (`CORS`) gereği `real_cases.json` ve `real_audio/` dosyalarının okunabilmesi için uygulamanın küçük bir yerel HTTP sunucusu üzerinden açılması gerekir:
1. Proje klasöründe terminal açın ve `python -m http.server 8000` komutunu çalıştırın *(veya Windows'ta `start_local_server.bat` dosyasına çift tıklayın)*.
2. Tarayıcıda **`http://localhost:8000`** adresine gidin.

---

## ⚠️ Tıbbi Eğitim ve Veri Kaynağı Bildirimi

* Bu platform yalnızca **tıp eğitimi ve fizik muayene semiyolojisi pratiği** amacıyla geliştirilmiştir; gerçek hastalarda klinik tanı ve tedavi kararlarının yerini alamaz.
* Gerçek hasta ses kayıtları, akademik eğitim ve araştırma amaçlı **ICBHI 2017 Respiratory Sound Database** *(Rocha et al., 2018)* açık veri arşivinden derlenerek akustik normalizasyon (`70–2400 Hz` bant geçiş + `loudnorm`) uygulanmıştır.

---

## 👨‍💻 Geliştirici

* **Hazırlayan ve Geliştiren:** Aytekin Topçu  
* **Sürüm:** `v2.0`