# Phoenix Wright: Ace Attorney Türkçe Yama

Nintendo DS oyunu **Phoenix Wright: Ace Attorney** (ABD) için ticari olmayan, Türkçe hayran çevirisi.

**Sürüm:** v1.0, 29.12.2026

Bu depo **yalnızca yama dosyasını** içerir. Oyunun kendisi (ROM) yoktur ve paylaşılmaz. Yamayı kendi oyun kopyanıza uygulamanız gerekir.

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

Yamalandıktan sonra çıkan dosya: 67.108.864 bayt, SHA-1 `fa005d70126fabe5634dc4d8d44a3d0d9e55b686`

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
xdelta3 -d -s "Phoenix Wright - Ace Attorney (USA).nds" "Phoenix Wright Ace Attorney TR v1.0.xdelta" "Phoenix Wright Ace Attorney (TR).nds"
```

### v0.4'ten güncelleme
v0.4'ü kurduysanız küçük güncelleme yamasını o ROM'a uygulayabilirsiniz:

| Yama | Uygulanacağı ROM (SHA-1) |
|---|---|
| `Phoenix Wright Ace Attorney TR v0.4 - v1.0 (güncelleme).xdelta` | Türkçe v0.4 (`0f9182646b5956677265c539bc9352d6e15ea30a`) |

Sonuç, tam yamayla çıkan dosyanın aynısıdır. Daha eski bir Türkçe sürümünüz varsa tam yamayı temiz (orijinal) ROM'a uygulayın. Güncelleme yaması sitede değil, yalnız xdelta araçlarıyla uygulanır.

## Neler çevrildi

- Beş davanın bütün konuşmaları, sorgular, ifadeler ve iç sesler
- Kanıt ve kişi kartları ile açıklamaları, seçenekler, yer adları, sistem iletileri, kaydetme ekranı, menüler ve düğmeler
- Üç balon: İtiraz!, Bir dakika!, İşte! (alt ekrandaki küçük balon düğmeleri de)
- Resimlerdeki yazılar: krokiler, belgeler, kimlik kartları, gazete başlıkları, tabelalar, olay yeri şeridi, 3B incelenen kanıtların üstündeki yazılar
- Saatler 24 saat biçiminde, tarihler Türkçe

Karakter adları ile "Dynamite Samurai" ve "Samurai Boogey-Woogey" gibi birkaç film ve ürün adı bilerek özgün bırakıldı. Adında espri olan 26 kişinin kartında bu espriyi anlatan kısa bir not var.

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

- Oyun baştan sona elle oynanmadı; davaları oyunu süren bir programla oynattık.
- Gerçek konsolda (flaş kart, DSi, 3DS) denenmedi.
- 5. davada parmak izi tozunu üfleme gerçek mikrofonla denenmedi.
- Kanıt odasının uzaktan görünüşündeki şeritler (yazısı okunmayacak kadar küçük) özgün bırakıldı.
- Sistem iletilerinden biri İngilizce sürümde de Japonca kalmış; oyunda çıkıp çıkmadığını bilmiyoruz, dokunmadık.
- Sesler ve seslendirilen ünlemler özgündür.

## Test

melonDS ile, oyunu süren bir programla oyun içinde görülenler:

- Beş dava da sonuna kadar oynandı ve kazanıldı; seçimler ve kanıtlar oyunun kendi tablolarından alındı.
- Her davada bir kez de yanlış kanıtla kaybedildi: ceza, hüküm ve oyun bitti ekranları görüldü.
- 5. davanın özel ekranları: 3B kanıt inceleme, luminol, parmak izi ve güvenlik kamerası görüntüsü.
- Oyuncunun kaydına giren kanıt ve kişi kartlarının tamamı Mahkeme Kaydı'nda açıldı.
- 30.151 konuşma kutusunun hepsi oyunun kendi kutusunda çizildi (20.285'i davalar oynanırken, gerisi doğrudan açılarak); sınırını aşan tek satır var, özgün oyunda da öyle.

Davalar v0.4 ile oynandı; v1.0'da değişen yazılar ve resimler ayrıca, sahnelerine atlanarak açılıp bakıldı. Oyunun her yolu yürünmedi: 2. davanın ilk bölümü bölüm başından açıldı, 5. dava tıkandığı yerde kendi kaydından sürdürüldü.

## Kayıt dosyası

İngilizce sürümde başladığınız oyuna devam edebilirsiniz. `.sav` dosyasının adını yamalı ROM'un adıyla aynı yapın (ör. `Phoenix Wright Ace Attorney (TR).sav`).

İngilizce oyundan ya da eski bir Türkçe sürümden gelen kaydı açarken **"Bölüm başından"** seçin: konuşmalar o bölümün başından Türkçe başlar. "Kayıt noktasından" seçerseniz konuşma cümlenin ortasından, İngilizce ya da karışık başlayabilir.

Emülatör kayıt anları (save state) ne İngilizce ve Türkçe ROM arasında ne de iki Türkçe sürüm arasında taşınır. Yamadan ya da güncellemeden önce oyunun içinden kaydedin.

"Kayıt noktasından" devam etmek isterseniz kaydınızı önce sitedeki [kayıt dönüştürücüden](https://tetsu859.com/araclar/kayit/) geçirin: İngilizce oyundan ya da eski bir Türkçe sürümden v1.0'a taşır, dosya tarayıcınızdan çıkmaz.

**Güncelleme:** Yeni sürümün tam yaması yine **temiz (orijinal) ROM'a** uygulanır, eski Türkçe ROM'a değil. Adında "güncelleme" olan küçük yama yalnız bir önceki Türkçe sürüme uygulanır. Yamalayıcı hata verdiyse çıkan dosyayı silin, kullanmayın: hata verse bile yarım, bozuk bir dosya bırakabilir. Doğru sonucun SHA-1 değeri [Uyumlu sürüm](#uyumlu-sürüm) bölümünde ve `OKUBENI.txt` dosyasında yazar.

## Hata bildirimi

Yazım hatası, taşan ya da kesilen satır, İngilizce kalan bir yer ya da donma görürseniz [Issues](../../issues) bölümüne ekran görüntüsüyle ve oyunun neresinde olduğunu (dava, gün, yer) belirterek yazın. Gerçek konsoldan gelen bildirimler özellikle değerli.

Bildirim formu yama sürümünü, nerede oynadığınızı (emülatör ya da konsol), oyunun neresinde olduğunu ve ne gördüğünüzü sorar.

## Sürüm notları

- **v1.0** (29.12.2026): beş dava oyun içinde sonuna kadar görüldü; parmak izi kartları Türkçe, 3B kanıtlardaki yazılar yeniden çizildi
- **v0.4** (23.12.2026): dava adları bölüm seçiminde ve dava açılışında Türkçe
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
| Professor Layton and the Curious Village | v1.1 | [professor-layton-tr](https://github.com/tetsu859/professor-layton-tr) |
| Tomodachi Collection | v1.1 | [tomodachi-collection-tr](https://github.com/tetsu859/tomodachi-collection-tr) |
| Hotel Dusk: Room 215 | v1.0 | [hotel-dusk-tr](https://github.com/tetsu859/hotel-dusk-tr) |
| Chrono Trigger | v1.0 | [chrono-trigger-tr](https://github.com/tetsu859/chrono-trigger-tr) |
| Pokémon Black | v1.0 | [pokemon-black-tr](https://github.com/tetsu859/pokemon-black-tr) |
| Phoenix Wright: Ace Attorney | v1.0 | [ace-attorney-tr](https://github.com/tetsu859/ace-attorney-tr) |
| Inazuma Eleven | v1.0.1 | [inazuma-eleven-tr](https://github.com/tetsu859/inazuma-eleven-tr) |
| The World Ends With You | v1.0 | [the-world-ends-with-you-tr](https://github.com/tetsu859/the-world-ends-with-you-tr) |
