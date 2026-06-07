# 🏠 Güzel Emlak - Modern Emlak İlan Sitesi

Güzel Emlak, modern ve profesyonel bir emlak ilan sitesi projesidir. HTML, CSS ve JavaScript kullanılarak geliştirilmiş, göze hitap eden ve kullanıcı dostu bir arayüze sahiptir.

## ✨ Özellikler

### 🎨 Tasarım
- **Modern ve Profesyonel Görünüm**: Gradient renkler, glassmorphism efektleri ve yumuşak geçişler
- **Responsive Tasarım**: Mobil, tablet ve masaüstü cihazlarla tam uyumlu
- **Google Fonts**: Poppins fontu ile modern tipografi
- **Animasyonlar**: Kartlar için fade-in animasyonları ve hover efektleri
- **CSS Değişkenleri**: Kolay özelleştirilebilir renk paleti

### 🔍 İlan Özellikleri
- **Arama Fonksiyonu**: Şehir veya ilçe bazlı arama
- **Filtreleme**: Satılık/Kiralık ilanları filtreleme
- **Favorilere Ekle**: İlanları favorilere ekleme özelliği
- **İlan Detay Modalı**: Her ilan için detaylı bilgi modalı
- **İlan Kartları**: Modern kart tasarımı ile ilan listesi

### 🚀 İnteraktif Özellikler
- **Smooth Scroll**: Yumuşak kaydırma efekti
- **Scroll to Top**: Sayfa başına dönme butonu
- **Header Scroll Efekti**: Scroll sırasında header gölgesi değişimi
- **Form Validasyonu**: İletişim formu için doğrulama
- **Modal Animasyonları**: Açılış ve kapanış animasyonları

### 📱 Bölümler
- **Hero Section**: Etkileyici giriş bölümü ile arama ve filtreleme
- **İlanlar**: 6 farklı örnek ilan kartı
- **Hakkımızda**: Şirket bilgileri ve istatistikler
- **İletişim**: İletişim bilgileri ve form
- **Footer**: Hızlı linkler ve şirket bilgileri

## 🛠️ Teknolojiler

- **HTML5**: Semantik yapı
- **CSS3**: Modern CSS özellikleri (Grid, Flexbox, Animasyonlar, CSS Variables)
- **JavaScript (Vanilla)**: İnteraktif özellikler
- **Google Fonts**: Poppins fontu

## 📁 Dosya Yapısı

```
dg/
├── index.html      # Ana HTML dosyası
├── style.css       # Stil dosyası
├── script.js       # JavaScript dosyası
└── README.md       # Proje dokümantasyonu
```

## 🚀 Kurulum

1. Projeyi bilgisayarınıza indirin veya klonlayın
2. `index.html` dosyasını tarayıcınızda açın
3. Veya yerel bir sunucu kullanarak çalıştırın:

```bash
# Python ile
python -m http.server 8000

# Node.js ile (http-server kullanarak)
npx http-server
```

4. Tarayıcınızda `http://localhost:8000` adresine gidin

## 🎨 Özelleştirme

### Renkleri Değiştirme
`style.css` dosyasındaki `:root` bölümündeki CSS değişkenlerini düzenleyin:

```css
:root {
    --primary: #6366f1;      /* Ana renk */
    --secondary: #ec4899;    /* İkincil renk */
    --accent: #10b981;       /* Vurgu rengi */
    --dark: #1e293b;         /* Koyu renk */
    --light: #f8fafc;        /* Açık renk */
}
```

### İlan Ekleme
`index.html` dosyasındaki `.listing-grid` bölümüne yeni ilan kartları ekleyin:

```html
<div class="listing-card" data-type="satilik" data-location="şehir ilçe">
    <div class="listing-image">
        <span class="badge satilik">Satılık</span>
        <div class="image-placeholder">🏠</div>
    </div>
    <div class="listing-info">
        <div class="listing-header">
            <h3>İlan Başlığı</h3>
            <button class="btn-favorite" onclick="toggleFavorite(this)">♡</button>
        </div>
        <p class="location">📍 Konum</p>
        <div class="features">
            <span>🛏️ Oda Sayısı</span>
            <span>🚿 Banyo Sayısı</span>
            <span>📐 m²</span>
        </div>
        <p class="price">₺ Fiyat</p>
        <button class="btn-detail" onclick="openModal(...)">Detayları Gör</button>
    </div>
</div>
```

## 📱 Tarayıcı Desteği

- Chrome (son sürüm)
- Firefox (son sürüm)
- Safari (son sürüm)
- Edge (son sürüm)
- Mobil tarayıcılar

## 🎯 Kullanım

### İlan Arama
1. Hero bölümündeki arama kutusuna şehir veya ilçe adını yazın
2. "Ara" butonuna tıklayın veya Enter tuşuna basın
3. Sonuçlar otomatik olarak filtrelenir

### İlan Filtreleme
1. Hero bölümündeki filtre butonlarını kullanın
2. "Tümü", "Satılık" veya "Kiralık" seçeneklerinden birini tıklayın
3. İlanlar seçilen kategoriye göre filtrelenir

### İlan Detaylarını Görüntüleme
1. İlgilendiğiniz ilanın "Detayları Gör" butonuna tıklayın
2. Modal penceresi açılacak ve detaylı bilgileri gösterecek
3. Kapatmak için "×" butonuna tıklayın veya modal dışına tıklayın

### Favorilere Ekleme
1. İlan kartındaki kalp (♡) ikonuna tıklayın
2. İkon dolu kalp (♥) şekline dönüşecek
3. Tekrar tıkladığınızda favoriden kaldırılır

## 🔮 Gelecek Özellikler

- [ ] Gerçek resim yükleme desteği
- [ ] Admin paneli
- [ ] Veritabanı entegrasyonu
- [ ] Kullanıcı girişi ve kayıt
- [ ] İlan ekleme formu
- [ ] Harita entegrasyonu
- [ ] Karşılaştırma özelliği
- [ ] Bildirim sistemi

## 📝 Lisans

Bu proje eğitim amaçlıdır ve açık kaynak kodludur.

## 👨‍💻 Geliştirici

Güzel Emlak Projesi - 2024

---

**Not**: Bu proje basit bir emlak ilan sitesi örneğidir. Gerçek bir üretim ortamı için güvenlik, veritabanı ve backend entegrasyonu gereklidir.
