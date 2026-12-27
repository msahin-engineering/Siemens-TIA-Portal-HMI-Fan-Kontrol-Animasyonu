
# Siemens TIA Portal ile HMI Fan Kontrol ve Grafik Animasyon Uygulaması

## 📌 Proje Hakkında

Bu proje, Siemens TIA Portal ortamında PLC programlama ve WinCC HMI görselleştirme uygulamalarını öğrenmek amacıyla geliştirilmiştir.

Uygulamada bir fanın ileri ve geri yönde çalıştırılması, durdurulması ve çalışma durumlarının HMI ekranında grafik animasyonlar ve metin bildirimleriyle gösterilmesi gerçekleştirilmiştir.

Proje, PLC kontrol mantığı ile operatör arayüzü arasındaki haberleşmenin ve dinamik görselleştirmenin anlaşılmasını amaçlamaktadır.

## 🛠️ Kullanılan Teknolojiler

- Siemens TIA Portal
- Siemens S7-1200 PLC (CPU 1214C DC/DC/DC)
- SIMATIC WinCC
- KTP700 Basic PN HMI
- Ladder Diagram (LAD)
- HMI Runtime Simulator
- PLC Tag ve HMI Tag yapıları
- Text List ve Graphic List
- Grafik animasyon ve simülasyon fonksiyonları

## ⚙️ Sistem Özellikleri

### 1. Fan İleri Yön Kontrolü
- HMI üzerindeki FAN İLERİ butonuyla ileri yönde çalışma komutu verilir.
- PLC programında mühürleme ve karşılıklı kilitleme mantığı kullanılır.
- Fanın ileri yönde çalışması HMI ekranında animasyonla gösterilir.

### 2. Fan Geri Yön Kontrolü
- HMI üzerindeki FAN GERİ butonuyla ters yönde çalışma komutu verilir.
- İleri ve geri çalışma komutlarının aynı anda aktif olması PLC mantığıyla engellenir.
- Fanın geri yönde çalışması ters yönlü grafik animasyonuyla gösterilir.

### 3. Fan Durdurma
- FAN STOP butonuyla çalışma komutu sonlandırılır.
- Fan animasyonu durma durumuna geçirilir.
- HMI ekranında FAN DURUYOR mesajı gösterilir.

### 4. Grafik Animasyon Sistemi
- Fanın farklı açılardaki görüntüleri Graphic List içerisine eklenmiştir.
- İleri ve geri dönüş için ayrı grafik listeleri hazırlanmıştır.
- SimulateTag fonksiyonları kullanılarak grafikler arasında geçiş sağlanmıştır.
- PLC çalışma durumlarına göre ilgili animasyonlar görüntülenmektedir.

### 5. Sistem Durum Bilgileri
- 0: FAN DURUYOR
- 1: FAN İLERİ YÖNDE DÖNÜYOR
- 2: FAN GERİ YÖNDE DÖNÜYOR

PLC programında oluşturulan durum bilgileri HMI Text List üzerinden operatöre aktarılmaktadır.

## 🖼️ Proje Görselleri

### 1. HMI Metin Listesi – Fan Durum Bilgileri
![HMI Metin Listesi](1%20-%20HMI%20Metin%20Listesi%20%E2%80%93%20Fan%20Durum%20Bilgileri.png)

### 2. HMI Grafik Listesi – Fan İleri Yön Animasyonu
![İleri Yön Grafik Listesi](2%20-%20HMI%20Grafik%20Listesi%20%E2%80%93%20Fan%20%C4%B0leri%20Y%C3%B6n%20Animasyonu.png)

### 3. HMI Grafik Listesi – Fan Geri Yön Animasyonu
![Geri Yön Grafik Listesi](3%20-%20HMI%20Grafik%20Listesi%20%E2%80%93%20Fan%20Geri%20Y%C3%B6n%20Animasyonu.png)

### 4. HMI Animasyon Etiketleri ve Simülasyon Ayarları
![Animasyon Ayarları](4%20-%20HMI%20Animasyon%20Etiketleri%20%E2%80%93%20Sim%C3%BClasyon%20Ayarlar%C4%B1.png)

### 5. Fan İleri Yönde Çalışma
![Fan İleri](5%20-%20HMI%20Fan%20Kontrol%C3%BC%20%E2%80%93%20%C4%B0leri%20Y%C3%B6nde%20%C3%87al%C4%B1%C5%9Fma.png)

### 6. Fan Durma Durumu
![Fan Duruyor](6%20-%20HMI%20Fan%20Kontrol%C3%BC%20%E2%80%93%20Durma%20Durumu.png)

### 7. Fan Geri Yönde Çalışma
![Fan Geri](7%20-%20HMI%20Fan%20Kontrol%C3%BC%20%E2%80%93%20Geri%20Y%C3%B6nde%20%C3%87al%C4%B1%C5%9Fma.png)

## 📂 Proje Dosyası

Depoda yer alan `GRAFİK ANİMASYONU (FAN KONTROL).zap18` dosyası, Siemens TIA Portal V18 proje arşividir.

Proje dosyası TIA Portal üzerinden arşivden geri yüklenerek incelenebilir.

## 🎯 Projenin Kazanımları

Bu çalışma kapsamında:

- PLC üzerinde ileri-geri yön kontrol mantığı
- Ladder Diagram ile mühürleme ve kilitleme devreleri
- PLC ve HMI arasında tag kullanımı
- WinCC Text List ve Graphic List yapılandırması
- Grafik animasyon oluşturma
- SimulateTag fonksiyonlarının kullanımı
- HMI Runtime ortamında sistem simülasyonu

konularında uygulamalı çalışma gerçekleştirilmiştir.

## 👨‍💻 Hazırlayan

**Mustafa Şahin**  
Elektrik-Elektronik Mühendisi

GitHub: https://github.com/msahin-engineering

---

*Bu proje, PLC programlama ve endüstriyel otomasyon alanında eğitim ve uygulama amacıyla hazırlanmıştır.*

