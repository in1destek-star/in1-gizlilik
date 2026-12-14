# In1 — Gizlilik Politikası ve Aydınlatma Metni

Bu klasör, **In1** Android uygulamasının (`com.cctogether.in1`) gizlilik
politikası ve KVKK aydınlatma metnidir. Play mağaza kaydının istediği
gizlilik politikası adresi buraya bakar.

**Adres: https://legal.in1app.net/** (14 Aralık 2026'dan beri; Ali Emre: "alan adı in1app.net'e dayansa"). Aynı depo
(`in1destek-star/in1-gizlilik`), GitHub Pages'te özel alan adıyla — depo kökündeki `CNAME` dosyası bunu söyler,
SİLİNMEZ. Eski adres `in1destek-star.github.io/in1-gizlilik/…` GitHub'ın kendi yönlendirmesiyle aynı yola gider
(yayındaki eski sürümler ve mağaza kayıtları kırılmaz). DNS: Cloudflare › in1app.net › `legal` CNAME →
`in1destek-star.github.io`, "DNS only". Alan adı GitHub hesabında doğrulanmış (Settings › Pages › Verified domains).

| Dil | Dosya | Yayındaki adres |
|---|---|---|
| Türkçe (asıl) | `index.html` | https://legal.in1app.net/ |
| İngilizce (çeviri) | `en/index.html` | https://legal.in1app.net/en/ |
| Kullanım Koşulları (asıl) | `kosullar.html` | https://legal.in1app.net/kosullar.html |
| Terms of Use (çeviri) | `en/terms.html` | https://legal.in1app.net/en/terms.html |
| Öbür 23 dil (çeviri) | `<dil>/index.html` · `<dil>/terms.html` | https://legal.in1app.net/<dil>/ |

`<dil>` uygulamanın yerel etiketi, küçük harf: de · fr · es · pt-pt · pt-br · it · ar · ru · uk · ro · pl · bg ·
cs · hr · sr · sr-latn · el · sq · hu · ja · ko · zh-tw · id (14 Aralık 2026'dan beri; uygulama `gizlilikAdresi`
ile her dilde kendi sayfasını açar). Hitap uygulamanın o dildeki hitabı (Ali Emre kararı, 14 Aralık 2026);
Türkçe sayfa "siz" der, uygulama içi metin "sen".

Uyuşmazlıkta **Türkçe metin geçerlidir**; öbür diller kolaylık için çeviridir
(antrenör sözleşmesindeki kalıbın aynısı).

Veri sorumlusu: **Ali Emre CİNEMRE** · in1destek@gmail.com

---

## Yayımlama (ilk kurulum)

1. GitHub'da **`in1-gizlilik`** adıyla **herkese açık (public)** bir depo aç.
   Ad değişirse yukarıdaki iki adres ve `AydinlatmaMetni.kt` birlikte değişir.
2. Bu klasörün içeriğini (`index.html`, `en/index.html`, bu README) o deponun
   **köküne** koyup gönder.
3. Depoda **Settings → Pages → Build and deployment**: kaynak *Deploy from a
   branch*, dal `main`, klasör `/ (root)`. Birkaç dakikada yayına girer.
4. Play Console → **Store listing → Privacy policy** alanına Türkçe adresi yaz.
   Hesap silme için ayrıca istenen adres: aynı sayfanın `#hesap-silme` bölümü.

## Bakım

Asıl kaynak uygulama deposundadır: `projectc/gizlilik/`. Buradaki dosyalar o
klasörden kopyalanır — **metin değişince ikisi birlikte değişir**, yoksa
yayındaki sayfa ile uygulamanın gösterdiği metin ayrışır.

Metin değiştiğinde birlikte güncellenecek üç yer:

- `gizlilik/index.html` ve `gizlilik/en/index.html` — üstteki tarih ve sürüm
- `paylasilan/.../ortak/AydinlatmaMetni.kt` — uygulama içi kısa sürüm, `AYDINLATMA_SURUMU`
- Bu depo (yayındaki kopya)

**Çeviriler (14 Aralık 2026).** Türkçe metin değişince 24 dilin sayfası ve uygulama içi kısa metnin 22 çevirisi
(`AydinlatmaCevirileri.kt`; Sırpça Kiril `AydinlatmaMetniSR.kt`, Latin eşini `SirpcaLatinicaTesti` yazar) AYNI dilimde değişir. Araçlar vault'ta: `hukuk_ceviri_denetle.py <dil>` (iskelet, sayı,
çevrilmemiş blok — İngilizce sayfayla karşılaştırır), `hukuk_dil_cubugu.py` (her sayfanın dil çubuğu ve hreflang
satırları; `sr-latn/` Kiril `sr/`'den ÜRETİLİR, elle yazılmaz; Arapçaya sağdan sola). Çeviri sayfası İngilizce
sayfanın etiket iskeletini birebir taşır — İngilizcede yapı değişirse bütün diller birlikte değişir.

Kullanım Koşulları (28 Ekim 2026'dan beri) ayrı bir metin: `kosullar.html` + `en/terms.html`
birlikte değişir, adresleri `AydinlatmaMetni.kt`'deki `kullanimKosullariAdresi`. Antrenör
Sözleşmesi ve gizlilik politikasıyla çelişmemeli — biri değişince öbürleri okunur.

Hukuki metinlerden biri değişince Arşiv'deki PDF'ler de yenilenir (vault `hukuki_pdf.py`;
yenisi `Arşiv/In1 uygulaması/Sözleşmeler/In1 metinleri/`e, eskisi Çöp Sepeti'ne).

Kendi YZ'ni bağla onay sayfası 13 Aralık 2026'da kendi alan adımıza taşındı: `projectc/site/connect.html` →
https://in1app.net/connect. Buradaki eski kopya (yayında `yz-bagla.html`) artık kullanılmıyor.

Verilerin kullanımını etkileyen bir değişiklikte rıza yeniden istenir
(politika bölüm 13) — **gerekiyorsa**. 28 Ekim 2026 (Sürüm 4, `AYDINLATMA_SURUMU`
2026-10-28): sürüm arttı ama yeniden rıza dalgası açılmadı, bilinçli — uygulama rızayı
sürümle tutmuyor ve yeni kalemlerin (antrenörle isteğe bağlı paylaşım) her birinin rızası
kendi anahtarı; gerekçe `AydinlatmaMetni.kt`'nin 28 Ekim notunda. 29 Ekim 2026 (Sürüm 5, `AYDINLATMA_SURUMU` 2026-10-29, Kullanım
Koşulları Sürüm 2): rapor fotoğrafları ve ekran görüntüsü bildirimi — aynı ölçüyle yeniden rıza dalgası yok;
Antrenör Sözleşmesi A13'te kaldı (avukat dönünce A14). 30 Ekim 2026 (Sürüm 6, `AYDINLATMA_SURUMU` 2026-10-30 — uygulama içi
metinde yalnız menü yolları değişti, rıza kaydından söz etmiyor): bulut yedeği silinince rıza ve geri çekme kaydı (tür + iki tarih) hesap
silinene kadar kalır (sunucu `riza_gecmisi`); İngilizcede eksik kalan "vücut fotoğrafları" bölüm 4'e eklendi. Aynı sürümde bölüm 9: bulut yedeği uygulamaca
uçtan uca şifrelenmez, telefondaki veri işletim sisteminin şifrelemesine bırakılır (harita bulguları A4 · A10, karar). Ayrıca
aylık şifreli felaket kurtarma kopyası (GitHub, 90 gün — iş akışı `sunucu-dokumu.yml`) sağlayıcı listesine,
yurt dışı aktarıma, saklama tablosuna ve bölüm 11'e yazıldı (harita A8).

**Her değişiklik üçünü birden gerektirmez** (5 Eylül 2026, Washington bölümü):
o gün yalnız web sayfalarına 7.2 eklendi ve `AYDINLATMA_SURUMU` bilerek
**değiştirilmedi** — uygulama içi kısa metin aynı kaldı, yeni bir işleme
doğmadı, eklenen şey yalnızca Washington sakinlerine yapılan bir açıklama.
Sürümü artırmak (o günkü ölçüyle) rızayı herkese yeniden sordururdu. Ölçü: *bu değişiklik
verinin kullanımını değiştiriyor mu?* Değiştirmiyorsa sayfaların üstündeki
**tarih** ilerler, sürüm ve `AYDINLATMA_SURUMU` yerinde kalır.
