# Lexora

Kafe ve restoranlar için otonom işletme zekâsı sunan Lexora'nın tek sayfalık tanıtım sitesi.

## Kurulum

Derleme adımı ve sunucu gerektirmez. Dosyayı doğrudan tarayıcıda açmak yeterlidir:

```bash
open index.html
```

## Dosya yapısı

```
index.html                     Tüm site: HTML, CSS ve JavaScript tek dosyada
assets/
  lexora-original.png          Kaynak logo
  lexora-lockup-dark.png       L + LEXORA, dikey kilit
  lexora-lockup-white.png
  lexora-wordmark-dark.png     Sadece LEXORA
  lexora-wordmark-white.png
  lexora-mark-dark.png         Sadece L
  lexora-mark-white.png
  lexora-mark-blue.png
  favicon-32.png
  favicon-64.png
  favicon-180.png
```

## Bölümler

- Karşılama ekranı ve işletme paneli görseli
- Çözümler: ölü saat yönetimi, israf ve fire takibi, sıfır sürtünme
- Nasıl çalışır: dört adımlı kurulum akışı
- Risk yok modeli: sabit ücret ve kurulum bedeli olmadan, performansa dayalı çalışma
- Lexora Jesti: ücretsiz dinamik canlı QR menü altyapısı
- Görüşme talep formu

## Kullanılan kaynaklar

Tümü CDN üzerinden yüklenir, yerel bağımlılık yoktur.

- Tailwind CSS
- Phosphor Icons
- AOS (kaydırma animasyonları)
- Inter (Google Fonts)

## Logo varyantları

Kaynak logo beyaz olduğu için açık temada görünmüyordu. `assets/lexora-original.png`
üzerindeki L markası ve LEXORA yazısı ayrıştırılıp koyu, mavi ve beyaz varyantları
üretildi. Site içindeki kullanım:

| Konum | Varyant |
| --- | --- |
| Üst menü | L + LEXORA, yatay |
| Alt bilgi | Dikey kilit |
| Favicon | Mavi zemin üzerinde beyaz L |
| Panel ve QR menü görselleri | Küçük mavi L |
| Mavi çağrı şeridi | Beyaz L, filigran |

## Yayına almadan önce

- Form şu anda demo modunda çalışıyor. `index.html` içindeki `// Demo gönderim`
  satırının bulunduğu yere gerçek endpoint `fetch()` ile bağlanmalı.
- Alt bilgideki e-posta, telefon ve sosyal medya bağlantıları yer tutucudur.
