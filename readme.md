# 🩺 PulmoSim TR — Akciğer Sesleri Oskültasyon Simülatörü

**PulmoSim TR**, tıp fakültesi öğrencileri, intörn hekimler ve sağlık profesyonelleri için tasarlanmış, harici ses dosyasına ihtiyaç duymadan **Web Audio API** ile gerçek zamanlı akciğer sesleri sentezleyen interaktif oskültasyon eğitim ve klinik vaka sınavı platformudur.

---

## ✨ Öne Çıkan Özellikler

* **🔊 Gerçek Zamanlı Akustik Sentez Motoru:** Pembe/beyaz gürültü üreteçleri, biquad bandpass/lowpass filtreler ve LFO modülasyonu ile **18 farklı akciğer sesini** canlı olarak üretir.
* **🫁 ATS / ERS Standartlarında 18 Akciğer Sesi:**
  * **Normal Solunum Sesleri:** Veziküler, Bronkoveziküler, Bronşiyal (Tubuler), Trakeal.
  * **Sürekli Ek Sesler (Müzikal):** Wheezing (Sibilan Ronküs), Ronküs (Sonor Ronküs), Stridor, Squawk.
  * **Kesintili Ek Sesler (Raller):** İnce Raller (Velcro Raller), Kaba Raller.
  * **Nadir & Özel Oskültasyon Bulguları:** Amforik Solunum Sesi, Whooping (Boğmaca İç Çekmesi), Post-Tussif Raller, Egofoni ("E" → "A"), Bronkofoni & Fısıltı Pektorilokisi.
  * **Diğer Patolojik Bulgular:** Plevral Frotman, Hamman Bulgusu (Mediastinal Çıtırtı), Sessiz Akciğer (*Silent Chest*).
* **🧍 İnteraktif Anatomik Göğüs Haritası:** Ön (Anterior) ve Arka (Posterior) göğüs duvarı üzerinde 16 farklı oskültasyon odağına tıklayarak dinleme ve seçili sesin tipik odaklarını görüntüleme.
* **📈 Canlı Fonopnömogram (Osiloskop):** İnspiryum (`I`) ve Ekspiryum (`E`) fazlarıyla senkronize çalışan gerçek zamanlı ses dalgası monitörü, solunum hızı (`12–26 / dk`) ve stetoskop kazancı kontrolleri.
* **📋 105 Özgün Klinik Vaka Sınavı (OSCE Modülü):**
  * 5, 10, 15 veya 20 soruluk özelleştirilebilir sınav uzunluğu.
  * Anamnez, vital bulgular ve gizli stetoskop kaydı eşliğinde kör tanı pratiği.
  * 100 puan üzerinden akademik harf notu (`AA` – `FF`), en uzun doğru seri istatistiği ve yanlış yapılan sesleri tek tıkla laboratuvarda tekrar dinleme imkanı.
* **🌓 Koyu & Aydınlık Tema Desteği:** Klinik ve gece çalışmasına uygun tek tıkla tema geçişi.

---

## 🚀 Kurulum ve Kullanım

Uygulama tek bir HTML dosyasından oluşur; herhangi bir sunucu veya bağımlılık kurulumu gerektirmez:

1. Repodaki `index.html` dosyasını bilgisayarınıza indirin.
2. Dosyayı modern bir web tarayıcısında (Chrome, Edge, Safari, Firefox) çift tıklayarak açın.
3. **GitHub Pages** üzerinden canlı yayınlamak için depo ayarlarından `Settings > Pages > Branch: main` adımlarını izleyebilirsiniz.

---

## ⚠️ Tıbbi Eğitim Uyarısı

Bu simülatör yalnızca **tıp eğitimi ve fizik muayene semiyolojisi pratiği** amacıyla geliştirilmiştir. Gerçek hastalarda klinik tanı ve tedavi kararlarının yerini alamaz.