# Kur'an Ezber & Kelime Takip Motoru

Kelime kelime sesli takip, Diyanet İşleri Başkanlığı meali, ayet ve aralık tekrar döngüsü ile **Sure Modu** ve **Sayfa Sayfa Okuma (1–604 Mushaf)** özelliklerini tek dosyada sunan web uygulaması.

## Özellikler

- **Son Açılan Yerde Kalma & URL Bağlantıları**: Kaldığınız mod (Sure / Sayfa / Osmanlı), sure/sayfa, ayet ve Osmanlı tur/cüz/aşama bilgisi otomatik olarak geri yüklenir (`#sure/2/255`, `#sayfa/42`, `#osmanli/4/1/ham-only`).
- **Tam Ayar Kalıcılığı**: Seçili hafız, okuma hızı, tekrar sayısı, tekrar arası mola, zincirleme ezber, besmele, oto-kaydır, okunuş/kelime meali, sure sıralaması ve bitiş tercihi (`Sure` ve `Sayfa/Osmanlı` ayrı ayrı) tarayıcıda saklanır.
- **Alfabetik Fihrist & Akıllı Sure Arama**: Türkçe karakter ve şapkalı harf duyarsız anlık arama (`Yasin`, `Mulk`, `Inşirah`, `Amme`, `Tebareke` vb.), **akıllı atlama** (`2:255`, `s:42`, `c:15`), klavye ok tuşlarıyla seçim ve **Mushaf (1–114) / Alfabetik (A–Z)** sıralama.
- **Sure / Sayfa Bitince Kontrolü**: Okuma tamamlandığında **Dur**, **Yeniden Başla** veya **Sonraki Sure / Sonraki Sayfa / Sonraki Ders** seçenekleri.
- **Sayfa Sayfa Okuma Modu (1–604)**: 30 cüz ve 604 sayfa Mushaf düzeninde sayfa sayfa okuma, satır içi sure başlıkları ve kelime takibi.
- **Osmanlı Usulü Ezber Modu (Klasik Cüz & Tur)**:
  - Cüz sonundan başa doğru ilerleyen **20 Tur × 30 Cüz** klasik Osmanlı hafızlık sistemi (`1. Tur` son sayfa, `4. Tur` son 4 sayfa vb.), isteğe bağlı okuma sınırı ve geri alınabilir (`Shift+Tıkla`) 30 cüz ders tamamlama çizelgesi.
  - Tek tıkla **Sadece Ham Sayfa** veya **Ham + Has Birlikte** okuma/dinleme.
- **Gerçek Zamanlı Kelime Takibi & Zincirleme Ezber**: 12 farklı hafız seçeneği, hassas kelime segment senkronizasyonu, A–B ayet döngüsü, tekrar arası içten okuma molası (duraklat/devamda kalan süre korunur), `R` ile ayeti baştan dinleme ve zincirleme ayet birleştirme.

## Çalıştırma

Herhangi bir derleme adımı gerekmez; `index.html` dosyasını doğrudan tarayıcıda açabilir veya yerel bir statik sunucu (`python3 -m http.server`) üzerinden çalıştırabilirsiniz.

## İletişim

Görüş, öneri ve hata bildirimleri için: **14karakas@gmail.com**

