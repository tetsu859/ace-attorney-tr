# Phoenix Wright: Ace Attorney Türkçe Yama

Nintendo DS oyunu **Phoenix Wright: Ace Attorney** (ABD) için ticari olmayan, Türkçe hayran çevirisi.

**Sürüm:** v0.3 (test sürümü), 18.12.2026

Bu depo **yalnızca yama dosyasını** içerir. Oyunun kendisi (ROM) yoktur ve paylaşılmaz. Yamayı kendi oyun kopyanıza uygulamanız gerekir.

> **v0.3 bir test sürümüdür.** Beş davanın metni çevrildi, ama oyun içinde yalnız 1. ve 2. dava baştan sona oynandı. Ayrıntılar [Test](#test) bölümünde.

| | |
|---|---|
| ![Phoenix Wright: İşte! balonu](img/ekran-1.webp) | ![Phoenix Wright: Lotta tanık kürsüsünde: Gün gibi net gördüm.](img/ekran-2.webp) |
| ![Phoenix Wright: Bu kötü! Çok kötü! Ne yapmalıyım!?](img/ekran-3.webp) | ![Phoenix Wright: Türkçe kanıt kartı](img/ekran-4.webp) |

## Uyumlu sürüm

| | |
|---|---|
| Oyun | Phoenix Wright: Ace Attorney (USA) |
| Oyun kodu | AGYE |
| Dosya boyutu | 67.108.864 bayt (64 MB) |
| SHA-1 | `0631d0cd418ac4f1cbc387a85303c8ad8b104d58` |

Yama **yalnızca bu sürümde** çalışır. Avrupa ya da Japonya baskısı ve önceden değiştirilmiş kopyalar farklı dosyalardır, yama bunlara uygulanamaz.

Yamalandıktan sonra çıkan dosyanın SHA-1 değeri: `78a907efc5c741249ce99eaa1b1c3322f10da352`

## İndirme

[Releases](../../releases) sayfasından en son sürümü indirin ya da doğrudan [`patch/`](patch) klasöründeki `.xdelta` dosyasını alın.

## Nasıl uygulanır

### Tarayıcıdan (önerilen, program kurmadan)
1. https://tetsu859.com/ace-attorney/ adresini açın.
2. **Ayrıntılar** düğmesine basın (klavyede L).
3. **Tarayıcıda yamala** bölümünde **ROM'unu seç** ile kendi `Phoenix Wright - Ace Attorney (USA).nds` dosyanızı seçin.
4. Site ROM'u tanır: doğru sürümse yamalar; yanlış sürümse, başka bir oyunsa ya da zaten Türkçe sürümse bunu söyler ve yamalamaz.
5. **Yamalı ROM'u indir** düğmesine basın; dosya `Phoenix Wright Ace Attorney (TR).nds` adıyla iner. Site çıkan dosyanın SHA-1 değerini de denetler.

ROM'unuz cihazınızdan çıkmaz: yama tarayıcının içinde uygulanır, hiçbir sunucuya gönderilmez. Chromium tabanlı tarayıcıda denendi; Safari ve Firefox'ta denenmedi. Telefonda büyük oyunlarda bellek yetmeyebilir; o zaman aşağıdaki araçlardan birini kullanın.

### Başka araçlarla
- **Windows:** [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher) ile *Original file* olarak ROM'u, *XDelta patch* olarak yama dosyasını seçip **Apply patch**'e basın. Önce ROM'unuzun yedeğini alın.
- **Android:** UniPatcher uygulamasıyla ROM'u ve yama dosyasını seçip uygulayın.
- **Linux / macOS:** şu komutla:

```
xdelta3 -d -s "Phoenix Wright - Ace Attorney (USA).nds" "Phoenix Wright Ace Attorney TR v0.3.xdelta" "Phoenix Wright Ace Attorney (TR).nds"
```

## Neler çevrildi

- Beş davanın bütün konuşmaları, sorgular, ifadeler ve iç sesler
- Kanıt ve kişi kartları ile açıklamaları, seçenekler, yer adları, sistem iletileri, kaydetme ekranı, menüler ve düğmeler
- Üç balon: İtiraz!, Bir dakika!, İşte! (alt ekrandaki küçük balon düğmeleri de)
- Resimlerdeki yazılar: krokiler, belgeler, kimlik kartları, gazete başlıkları, tabelalar, olay yeri şeridi, 3B incelenen kanıtların üstündeki yazılar
- Saatler 24 saat biçiminde, tarihler Türkçe

Karakter adları bilerek özgün bırakıldı. Adında espri olan 26 kişinin kartında bu espriyi anlatan kısa bir not var.

## Nerede çalışır

| Ortam | Durum |
|---|---|
| melonDS | denendi |
| DeSmuME | denenmedi |
| Flaş kart | denenmedi |
| DSi | denenmedi |
| 3DS | denenmedi |

Tablo sitedeki Ayrıntılar penceresiyle aynıdır. "denenmedi" çalışmaz demek değil, bizim denemediğimiz demektir; denediyseniz [Issues](../../issues) bölümünden bildirin.

## Bilinen eksikler

- Bölüm seçim ekranında dava adları İngilizce (ör. "Turnabout Samurai"); dava adları resimdedir, sonraki sürümde.
- Kanıt odasının uzaktan görünüşündeki şeritler (yazısı okunmayacak kadar küçük) özgün bırakıldı.
- Sesler ve seslendirilen ünlemler özgündür.

## Test

melonDS ile oyun içinde görülenler: 1. ve 2. dava baştan sona oynandı ve kazanıldı. 3. ve 4. davanın bir bölümü oynandı. 5. davanın yalnız başı görüldü.

Oyun içinde henüz görülmeyenler: 3. ve 4. davanın sonları, 5. davanın büyük bölümü. Metnin tamamı makineyle taşma ve kod denetiminden geçti, ama bu bölümlerde ekranda bozukluk kalmış olabilir. Gerçek konsolda (flaş kart, DSi, 3DS) denenmedi.

## Kayıt dosyası

İngilizce sürümde başladığınız oyuna devam edebilirsiniz. `.sav` dosyasının adını yamalı ROM'un adıyla aynı yapın (ör. `Phoenix Wright Ace Attorney (TR).sav`).

İngilizce oyundan ya da eski bir Türkçe sürümden gelen kaydı açarken **"Bölüm başından"** seçin: konuşmalar o bölümün başından Türkçe başlar. "Kayıt noktasından" seçerseniz konuşma cümlenin ortasından, İngilizce ya da karışık başlayabilir.

Emülatör kayıt anları (save state) ne İngilizce ve Türkçe ROM arasında ne de iki Türkçe sürüm arasında taşınır. Yamadan ya da güncellemeden önce oyunun içinden kaydedin.

**Güncelleme:** Yeni sürümün tam yaması yine **temiz (orijinal) ROM'a** uygulanır, eski Türkçe ROM'a değil. Adında "güncelleme" olan küçük bir yama çıkarsa o yalnız bir önceki Türkçe sürüme uygulanır. Yamalayıcı hata verdiyse çıkan dosyayı silin, kullanmayın: hata verse bile yarım, bozuk bir dosya bırakabilir. Doğru sonucun SHA-1 değeri [Uyumlu sürüm](#uyumlu-sürüm) bölümünde ve `OKUBENI.txt` dosyasında yazar.

## Hata bildirimi

Yazım hatası, taşan ya da kesilen satır, İngilizce kalan bir yer ya da donma görürseniz [Issues](../../issues) bölümüne ekran görüntüsüyle ve oyunun neresinde olduğunu (dava, gün, yer) belirterek yazın. 3., 4. ve 5. davadan gelen bildirimler özellikle değerli.

Bildirim formu yama sürümünü, nerede oynadığınızı (emülatör ya da konsol), oyunun neresinde olduğunu ve ne gördüğünüzü sorar.

## Sürüm notları

- **v0.3** (18.12.2026): yeni balon yazıları, kişi kartlarında ad notları, olay yeri şeridi ve süs yazıları Türkçe
- **v0.2** (18.12.2026): ilk açık sürüm (test)

Ayrıntılar [SURUM_NOTLARI.md](SURUM_NOTLARI.md) dosyasında.

## Yasal not

Bu ticari olmayan bir hayran çevirisidir. Phoenix Wright: Ace Attorney ve tüm içeriği Capcom'a aittir. Bu depo oyun verisi içermez. Yama ve yamalı ROM satılamaz.

## Öbür çeviriler

Bütün yamalar, ekran görüntüleri ve tarayıcıda yamalama: **[https://tetsu859.com/](https://tetsu859.com/)**

| Oyun | Sürüm | Depo |
|---|---|---|
| Trace Memory | v1.0 | [trace-memory-tr](https://github.com/tetsu859/trace-memory-tr) |
| Professor Layton and the Curious Village | v1.0 | [professor-layton-tr](https://github.com/tetsu859/professor-layton-tr) |
| Tomodachi Collection | v1.0 | [tomodachi-collection-tr](https://github.com/tetsu859/tomodachi-collection-tr) |
| Hotel Dusk: Room 215 | v1.0 | [hotel-dusk-tr](https://github.com/tetsu859/hotel-dusk-tr) |
| Chrono Trigger | v0.9 (test sürümü) | [chrono-trigger-tr](https://github.com/tetsu859/chrono-trigger-tr) |
| Phoenix Wright: Ace Attorney | v0.3 (test sürümü) | [ace-attorney-tr](https://github.com/tetsu859/ace-attorney-tr) |
