# FGG Madlions M3 Pro – Offline Sürücü

> **Uyarı – kullanmadan önce okuyun.** **Fabrika ayarlarına dön** düğmesi (komut `0x0F`) ve **Uyku** yazması (komut `0x07`) **gerçek bir farede denenmedi**. **Önizleme** modunda başlayın, kontrol edilene kadar fabrika sıfırlamasına basmayın ve uyku ayarlarını değiştirmeyin. Geri dönmek için **İlk ayarlara dön** düğmesini kullanın.

Resmi web sürücüsüne gerek kalmadan M3 Pro'nun ayarlarını değiştiren tek dosyalık bir sayfa. Kurulum yok, internet bağlantısı gerekmez.

[English](README.md)

![Altı renkli DPI seviyesi ve yanında farenin çizimi](screenshot-tr.png)

> Resmi değildir, FGG veya Madlions ile bağlantısı yoktur. Sorumluluk kullanana aittir.

## Kullanım

1. `index.html` dosyasını indirin, bilgisayarda Chrome veya Edge ile açın. Firefox ve Safari desteklemez.
2. **Cihaza bağlan** düğmesine basıp listeden fareyi ya da alıcısını seçin.
3. Ayarlar okunur ve ilk bağlantıda otomatik yedeklenir. Yedek o tarayıcıda saklanır.
4. İstediğinizi değiştirip o bölümün yazma düğmesine basın. Sayfa ayarı geri okur, fare kaydetmediyse uyarır.

Bir şey ters giderse **İlk ayarlara dön** düğmesini kullanın.

| Sekme | İçindekiler |
|---|---|
| DPI | Renkli en fazla altı seviye; sürgüyle veya sayı yazarak |
| Performans | Polling hızı, kaldırma mesafesi, açı yakalama, ripple, Motion Sync |
| Tuşlar | Fare işlevleri veya `M`, `Ctrl + M` gibi bir klavye tuşu |
| Uyku | Uyku süresi ve uyanma davranışı |
| Gelişmiş | Önizleme modu, yedek, fabrika ayarları, ışık, günlük |

Çizim, etkin seviyenin rengiyle aydınlanır ve farenin DPI tuşunu izleyecek şekilde yapılmıştır. Çizimdeki bir tuşa tıklayarak atamasını değiştirebilirsiniz.

**Önizleme modu** paketleri günlükte gösterir, fareye hiçbir şey yazmaz.

Dil tarayıcınıza göre seçilir. Sağ üstten veya `?lang=tr` / `?lang=en` ile değiştirebilirsiniz.

## Desteklenen cihaz

| Bağlantı | Kimlik |
|---|---|
| Kablo | `248A:5D2E` |
| 2.4G alıcı | `249A:5C2F` |

Başka modeller listede bilerek gösterilmez: aynı üretici kimliğini başka fareler de kullanıyor ve protokolleri farklı olabilir.

## Ne kadar test edildi?

Tek bir M3 Pro üzerinde, 2.4G alıcıyla, Aralık 2026'da denendi.

| Özellik | Durum |
|---|---|
| DPI | Çalışıyor, etkisi ölçüldü |
| Polling | Çalışıyor: 125 Hz ayarında ~129, 1000 Hz ayarında ~756 rapor/sn ölçüldü |
| Tuş atama | Çalışıyor, bir tuşa klavye harfi atanarak denendi |
| LOD, açı yakalama, ripple | Fare kaydediyor, etkisi ölçülmedi |
| Motion Sync | Kapatma komutu kabul edilmedi, açık kaldı |
| Işık | Fare kaydediyor. Tek LED durum gösterdiği için görünür etkisi olmayabilir |
| Uyku süresi | Yazma denenmedi |
| Fabrika ayarlarına dönme | Denenmedi |
| Kabloyla yazma | Denenmedi |
| Fare kapanıp açılınca ayarların kalması | Ayrıca denenmedi |

Firmware güncelleme yoktur; bu sayfa yalnızca ayar komutları gönderir. Makro desteği yoktur.

## Sorun giderme

- **Ayarlar okunamadı:** Fare uykuda olabilir. Hareket ettirip **Cihazdan oku** düğmesine basın.
- **Bağlanmıyor:** Fareyi kullanan diğer sürücü sekmelerini ve programları kapatın.
- **Linux'ta cihaz açılmıyor:** Kullanıcınızın `/dev/hidraw*` erişimi için udev kuralı gerekebilir.
- **Hata bildirirken:** Gelişmiş sekmesindeki **Günlüğü kopyala** düğmesiyle aldığınız metni ekleyin.

## Protokol özeti

32 baytlık HID raporu, rapor kimliği 0, usage page `0xFF01`, usage `0x10`.

| Bayt | Anlamı |
|---|---|
| 0 | Komut (yanıt aynı komutu tekrarlar) |
| 1 | Yanıtta durum: 0 = veri var, 1 = veri yok |
| 2 | Yazmada 1 |
| 3 | Veri uzunluğu |
| 4–30 | Veri |
| 31 | 4–30 arası baytların toplamı, `& 0xFF` |

| Bölüm | Oku | Yaz | Veri |
|---|---|---|---|
| Bilgi | `10` | – | |
| Tuşlar | `11` | `09` | 6 × (tip, kod1, kod2) |
| Polling | `12` | `02` | 1 = 1000, 2 = 500, 4 = 250, 8 = 125 Hz |
| DPI | `13` | `03` | aktif seviye `<< 4` \| adet, sonra 6 × (X, Y), 16 bit LE |
| DPI renkleri | `14` | `04` | 6 × RGB |
| Işık | `15` | `05` | mod, hız \| parlaklık `<< 4`, … |
| Sensör | `16` | `06` | LOD, açı yakalama, ripple, Motion Sync |
| Uyku | `17` | `07` | süre (10 sn birimiyle), hareketle uyan, hareketle ışık kapat, tuş tepki süresi |

DPI kodu: 16000'e kadar `DPI / 100`, üstünde `(DPI - 16000) / 1000 + 160`.

Protokol, resmi web sürücüsünün tarayıcıya gönderdiği kod incelenerek çıkarıldı. Bu depoda üreticinin kodu yoktur.

## Lisans

[MIT](LICENSE)
