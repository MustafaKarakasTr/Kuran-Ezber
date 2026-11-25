# Kur'an Ezber & Kelime Takip Motoru

Kelime kelime sesli takip, Diyanet İşleri Başkanlığı meali, ayet ve aralık tekrar döngüsü ile **Sure Modu** ve **Sayfa Sayfa Okuma (1–604 Mushaf)** özelliklerini tek dosyada sunan web uygulaması.

## Özellikler

- **İlk Açılışta Fatiha Suresi**: Uygulama açıldığında doğrudan `1. Fatiha Suresi` ile başlar.
- **Alfabetik Fihrist & Akıllı Sure Arama**: Türkçe karakter ve şapkalı harf duyarsız anlık arama (`Yasin`, `Mulk`, `Inşirah`, `Amme`, `Tebareke` vb.), **Mushaf (1–114) / Alfabetik (A–Z)** sıralama ve tek tıkla **A–Z Harf Fihristi**.
- **Sure / Sayfa Bitince Kontrolü**: Okuma tamamlandığında **Dur** veya **Yeniden Başla** (Sayfa modunda ek olarak **Sonraki Sayfa**) seçenekleri.
- **Sayfa Sayfa Okuma Modu (1–604)**: 30 cüz ve 604 sayfa Mushaf düzeninde sayfa sayfa okuma, satır içi sure başlıkları ve kelime takibi.
- **Osmanlı Usulü Ezber Modu**:
  - **N'li Paket / Son N Sayfa Okuma (2'li, 3'lü, 4'lü, 5'li, 7'li, 10'lu, Özel)**: Örneğin 4'lü gidenler için bugünkü **Ham** sayfayı önceki 3 **Has** sayfayla (`Son 4 Sayfa` ileri akış veya cüz sonuna doğru `Osmanlı Ters Sıra`) tek akışta birleştirerek okuma/dinleme.
  - **Klasik 20 Tur × 30 Cüz Sistemi**: Cüz sonundan başa doğru (20. sayfadan 1. sayfaya) klasik Osmanlı hafızlık takibi, Has sayfa sınırı ve 30 cüz ders tamamlama çizelgesi.
  - **Ham / Has Odak Aşaması**: Tek tıkla önce sadece **Ham sayfayı** tekrarlayarak ezberleme, ardından **Ham + Has sayfaları** birleştirerek dinleme.
- **Gerçek Zamanlı Kelime Takibi & Zincirleme Ezber**: 12 farklı hafız seçeneği, hassas kelime segment senkronizasyonu, A–B ayet döngüsü, tekrar arası içten okuma molası ve zincirleme ayet birleştirme.

## Çalıştırma

Herhangi bir derleme adımı gerekmez; `index.html` dosyasını doğrudan tarayıcıda açabilir veya yerel bir statik sunucu (`python3 -m http.server`) üzerinden çalıştırabilirsiniz.
