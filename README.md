# Remzi Dipsizgöl Art — web sitesi

Canlı adres: **https://remzidipsizgol.art**
(remzidipsizgolart.com ve remzidipsizgolart.xyz bu adrese yönlenir.)

Bu depo sitenin **tek ana kopyasıdır**. Sitede yapılan her değişiklik buraya kaydedilir ve birkaç dakika içinde remzidipsizgol.art'ta görünür.

## Güncelleme nasıl yapılır?

Claude'a sohbette ne değişeceğini yazmanız yeterli (ör. "kuaför fiyatı 8.000 olsun", "galeriye şu fotoğrafları ekle"). Claude değişikliği bu depoya kaydeder; site kendiliğinden güncellenir. Kod bilgisi gerekmez.

## Dosyalar

| Ne | Nerede |
|---|---|
| Sitenin tamamı (sayfalar, metinler, fiyatlar) | `index.html` |
| Albüm ve fotoğraf seçim sayfası | `secim.html` |
| Plato ve galeri fotoğrafları | `g/` (küçük kopyalar `…t.jpg`) |
| Banner ve kapak fotoğrafları | `foto/` |
| Video klipler | `video/` |
| Logolar | `logo-koyu.png`, `logo-beyaz.png` |
| Google Takvim kodu | Google hesabında, Apps Script › "Remzi Randevu" projesi |
| Alan adı | `CNAME` (silmeyin) |

`index.html` içinde sık değişen bilgiler şu satırlarda toplu durur:

- `const CFG` — WhatsApp numarası, telefon, Instagram, takvim bağlantısı
- `const PACKS` — Standart Dış Çekim paketi
- `const ADDONS` — ekstralar ve fiyatları (kuaför, video klip, aile albümü, kanvas, platolar)
- `const PLATOS` — plato adları, açıklamaları, fotoğraf listeleri
- `const KLIPLER` — Video Klipler sayfasındaki videolar
- `const DH` — Paketlerimiz › Hizmetler paneli
- `const GALR` — Galeri filtreleri

## Bağlı hesaplar

| Hizmet | Hesap |
|---|---|
| Barındırma (GitHub Pages) | GitHub: arifozturkphotography-eng |
| Alan adları | isimtescil.net (Arif Öztürk üyeliği) |
| Randevu → Google Takvim, tablo, e-posta | Google: remzidipsizgol@gmail.com (Apps Script projesi "Remzi Randevu") |

Randevu akışı: çift formu doldurur → "WhatsApp ile gönder" → kayıt Google Takvim'e ve "Remzi Dipsizgöl Art Randevular" tablosuna düşer, e-posta bildirimi gider → WhatsApp hazır mesajla açılır.

## Dikkat

- Google hesabının şifresinin değişmesi siteyi etkilemez. Apps Script projesi silinirse ya da Google hesabındaki "Remzi Randevu" erişimi kaldırılırsa takvim kaydı durur.
- Alan adları **25.12.2027**'de yenilenmelidir (isimtescil).
