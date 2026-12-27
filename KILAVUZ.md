# eta-112 kullanım kılavuzu

> Kısa tanıtım ve hızlı başlangıç için [README.md](README.md) dosyasına bakın.

Pardus ETAP akıllı tahtalar için bakım aracı. Canlı (USB) ortamdan da, çalışan
sistemden de kullanılabilir.

> ⚠️ **Bu depo yalnızca Linux ortamında çalışmak için hazırlanmıştır.** BIOS/EEPROM
> işlevlerini **Windows** üzerinde kullanacaksanız Windows portu deposunu ziyaret edin:
> **[eta-112-win](https://github.com/enseitankado/eta-112-win)**.

- **Kullanıcı hesapları** — kurulu sistemin hesap parolalarını sıfırlar.
- **BIOS parolası** — yönetici/kullanıcı parolasını okur, ayarlar, temizler.
- **MAC adresi** — onboard MAC'i okur, doğrular ve Realtek eFuse'una kalıcı yazar.
- **Windows ürün anahtarı** — BIOS'taki OEM anahtarı (ACPI MSDM) okur ve değiştirir.
- **Ağdan uyandırma (WOL)** — BIOS'taki ayarı okur, açar, kapatır (Faz 1 ve Faz 2 AMD).
- **Açılış sırası** — BIOS'un tahtayı önce nereden (disk, USB...) açacağını okur ve
  değiştirir (Faz 1 ve Faz 2 AMD).
- **Dokunmatik sürücü** — `eta-touchdrv` sürümlerini sırayla deneyip kalibrasyon
  sorununu düzelteni bulur; panelin EEPROM kalibrasyonunu okur ve karşılaştırır.
- **Saatle açılma** — kapalı tahtayı seçilen gün ve saatte kendiliğinden açar.

BIOS parolası, MAC adresi, Windows ürün anahtarı, ağdan uyandırma ve açılış sırası firmware/donanım seviyesindedir —
disk silinse de kalıcıdır ve yalnızca **desteklenen modellerde** çalışır.

---

## Çalıştırma

Kurulum gerektirmez. Aşağıdaki komutu kopyalayarak bir terminale yapıştırın.

```bash
curl -fsSL https://raw.githubusercontent.com/enseitankado/eta-112/main/baslat.sh | sudo bash
```

Açılan **renkli açılır menüde** ok tuşlarıyla gezinip **Enter** ile seçim yapılır:

```
  ETA-112
────────────────────────────────────────────────────────────
  ▸ 1 Kullanıcı hesapları
    2 BIOS EEPROM
    3 Dokunmatik sürücü (Deneysel)
    4 Saatle açılma
      Çıkış
────────────────────────────────────────────────────────────
  ↑/↓ gez · Enter seç · 1-9 doğrudan · Esc Esc → Çıkış
```

---

### Kullanıcı hesapları

Kurulu işletim sistemi otomatik bulunur. Diskte birden çok kurulum varsa önce hedef
seçilir:

```
  ETA-112 > Kullanıcı hesapları > Hedef kurulum
────────────────────────────────────────────────────────────
  ▸ 1 Pardus ETAP 23  (/dev/sda2, 120G)  ← çalışan sistem
    2 Debian 12  (/dev/sdb1, 500G)
    3 Pardus 21  (/dev/nvme0n1p3, 80G)
      İptal
────────────────────────────────────────────────────────────
  ↑/↓ gez · Enter seç · 1-9 doğrudan · Esc geri
```

Ardından hesap seçilir. Liste varsayılan olarak giriş yapabilen hesapları gösterir;
sondan bir önceki satır sistem hesaplarını da katar:

```
  ETA-112 > Kullanıcı hesapları > Hesap seç
────────────────────────────────────────────────────────────
  ▸ 1 root             UID 0      root
    2 etapadmin        UID 1000   ETAP Yonetici
    3 ogretmen         UID 1001   Ogretmen
    4 ogrenci          UID 1002   Ogrenci
    5 misafir          UID 1003   Misafir Hesabi
    6 Tüm hesapları göster (sistem hesapları dahil)
      İptal
────────────────────────────────────────────────────────────
  ↑/↓ gez · Enter seç · 1-9 doğrudan · Esc geri
```

Yeni parola iki kez girilir, uygulanır ve doğru ayarlandığı **kriptografik olarak
doğrulanır**. Bitince hedef disk serbest bırakılır.

---

### BIOS EEPROM

Firmware ve donanım seviyesindeki beş işlev:

```
  ETA-112 > BIOS EEPROM
────────────────────────────────────────────────────────────
  ▸ 1 BIOS parolası
    2 MAC adresi
    3 Windows ürün anahtarı
    4 Ağdan uyandırma (WOL)
    5 Açılış sırası
      Geri
────────────────────────────────────────────────────────────
  ↑/↓ gez · Enter seç · 1-9 doğrudan · Esc geri
```

**Desteklenen donanımlar (2026):**

Model, anakart, işlemci ve BIOS sürümüyle birlikte tablo:
[README.md: desteklenen donanımlar](README.md#desteklenen-donanımlar)

---

### BIOS EEPROM → BIOS parolası

```
  ETA-112 > BIOS EEPROM > BIOS parolası
────────────────────────────────────────────────────────────
  ▸ 1 Parolaları oku
    2 Parola ayarla
    3 Parola temizle
    4 Model / destek bilgisi
      Geri
────────────────────────────────────────────────────────────
  ↑/↓ gez · Enter seç · 1-9 doğrudan · Esc geri
```

- **Parola ayarla** yazmadan önce onay sorar. **Parola temizle** yalnızca hangi parolanın
  silineceğini (`all` / `yonetici` / `kullanici`) sorar, ayrıca onay istemeden yazar.
  **BIOS parolası değişikliğinin etkili olması için bilgisayarı yeniden başlatın.**
- BIOS özelliği yalnızca **desteklenen modellerde** çalışır; desteklenmiyorsa işlem yapılmaz
  ("DESTEKLENMİYOR" mesajı).

---

### BIOS EEPROM → MAC adresi

```
  ETA-112 > BIOS EEPROM > MAC adresi
────────────────────────────────────────────────────────────
  ▸ 1 MAC oku        güncel adresler ve Faz OUI durumu
    2 MAC değiştir   eFuse'a kalıcı yazar — geri alınamaz
    3 MAC doğrula    yazmadan önce sına — donanıma dokunmaz
      Geri
────────────────────────────────────────────────────────────
  ↑/↓ gez · Enter seç · 1-9 doğrudan · Esc geri
```

Değişiklik Realtek NIC'in eFuse'una yazılır: işletim sisteminden bağımsızdır, disk
değişse de kalır. **MAC değiştir** seçilince mevcut MAC, daha önce yazılanlar ve kalan
yazma hakkı gösterilir; onaylanınca yazılıp geri-okunarak doğrulanır.

- Yeni MAC modele ait izinli aralıkta olmalı.
- ⚠ eFuse yazması **sınırlı sayıdadır ve geri alınamaz**.

---

### BIOS EEPROM → Windows ürün anahtarı

```
  ETA-112 > BIOS EEPROM > Windows ürün anahtarı
────────────────────────────────────────────────────────────
  ▸ 1 Anahtarı oku
    2 Anahtarı değiştir
      Geri
────────────────────────────────────────────────────────────
  ↑/↓ gez · Enter seç · 1-9 doğrudan · Esc geri
```

BIOS'a gömülü OEM anahtarı (ACPI MSDM) okur; Windows kurulunca bu anahtarla
kendiliğinden etkinleşir. Yazma, MSDM tablosunu sağlama toplamıyla birlikte günceller
ve geri-okunarak doğrulanır; **etkili olması için yeniden başlatma gerekir**.

- Biçim: `XXXXX-XXXXX-XXXXX-XXXXX-XXXXX`
- Yalnızca MSDM içeren cihazlarda (Windows 8/10/11 dönemi). Windows 7 dönemi
  cihazlarda SLIC vardır; okunabilir anahtar içermez.

---

### BIOS EEPROM → Ağdan uyandırma (WOL)

```
  ETA-112 > BIOS EEPROM > Ağdan uyandırma (WOL)
────────────────────────────────────────────────────────────
  ▸ 1 Durumu oku
    2 Aç
    3 Kapat
      Geri
────────────────────────────────────────────────────────────
  ↑/↓ gez · Enter seç · 1-9 doğrudan · Esc geri
```

Kapalı tahtanın ağdan gelen uyandırma paketiyle açılmasını sağlayan BIOS ayarıdır.
Şimdilik iki modelde çalışır; diğerlerinde ayarın yeri doğrulanmadığı için araç işlem
yapmaz:

| Model | BIOS ekranındaki yeri | Denemenin sonucu |
|---|---|---|
| Faz 1 (VESTEL 14MB24A, BIOS 4.6.5) | Power Management Setup → Resume By PME | ayar yazılıyor, tahta ağdan uyanmadı |
| Faz 2 AMD (VESTEL 14MB37C1, BIOS L0.30) | Advanced → ACPI Configuration → PCI Devices Power On | açıkken uyandı, kapalıyken uyanmadı |

```bash
sudo eta-112.py wol oku      # BIOS ve işletim sistemi tarafındaki durum
sudo eta-112.py wol ac       # aç
sudo eta-112.py wol kapat    # kapat
```

- Uyandırma için iki tarafın da açık olması gerekir: BIOS ayarı ve işletim sistemindeki
  ağ kartı ayarı (`ethtool -s <kart> wol g`). **Durumu oku** ikisini de gösterir, araç
  yalnız BIOS tarafını değiştirir.
- ⚠ İkisi açık olsa da tahta kapalıyken ağ kartına elektrik gitmiyorsa uyandırma çalışmaz.
  Kolay kontrol: tahta kapalı ve fişteyken ağ yuvasındaki ışık yanmalıdır. Denenen Faz 1
  tahtada ışık sönüyordu ve tahta ağdan uyanmadı. Böyle bir tahtada
  [saatle açılmayı](#saatle-açılma) kullanabilirsiniz.
- Yazmadan önce onay sorulur ve yedek `/var/backups/eta-112-bios/` dizinine alınır. Tek
  bayt değişir, sonra ayar geri okunup karşılaştırılır.
- **Faz 1:** BIOS flash'ına yazılır. ⚠ Yazma sürerken elektriği kesmeyin; yarıda kalırsa
  tahta açılmayabilir. Yedek BIOS parolasını da içerir, bu yüzden yalnız root okuyabilir;
  paylaşmayın. Değişiklik **yeniden başlatınca** etkili olur.
- **Faz 2 AMD:** ayar UEFI üzerinden yazılır, flash'a doğrudan dokunulmaz. Değişiklik
  tahtanın **bir sonraki kapanışından** itibaren geçerlidir. Tahta Legacy (CSM) ile
  açılmışsa araç ayarı yalnız gösterir, değiştirmez.

---

### BIOS EEPROM → Açılış sırası

```
  ETA-112 > BIOS EEPROM > Açılış sırası
────────────────────────────────────────────────────────────
  ▸ 1 Sırayı oku
    2 Önce USB, sonra disk
    3 Önce disk, sonra USB
    4 Yalnız disk (USB, CD ve ağdan açılmaz)
    5 Kendim sıralayacağım
      Geri
────────────────────────────────────────────────────────────
  ↑/↓ gez · Enter seç · 1-9 doğrudan · Esc geri
```

BIOS'un tahtayı açarken hangi aygıtı önce deneyeceğini belirler. Şimdilik Faz 1 ve Faz 2
AMD tahtada çalışır; iki BIOS sırayı farklı tuttuğu için seçenekler de farklıdır.

#### Faz 1 (VESTEL 14MB24A, BIOS 4.6.5)

BIOS ekranındaki yeri **Boot → Set Boot Priority**. Bu tahtada denendi: "Önce USB"
seçiliyken takılı bellekten, "Yalnız disk" seçiliyken aynı bellek takılı olduğu halde
diskten açıldı.

```bash
sudo eta-112.py acilis oku                   # şimdiki sıra
sudo eta-112.py acilis ayarla once-usb       # önce USB, sonra disk
sudo eta-112.py acilis ayarla yalniz-disk    # yalnız diskten açılır
sudo eta-112.py acilis ayarla usb-disk,disk  # kendi sıranız
```

- Sıraya yazmadığınız aygıtlar **kapatılır**; tahta onlardan açılmaz.
- USB bellekler bu BIOS'ta çoğunlukla "USB KEY" değil **"USB Hard Disk"** (`usb-disk`)
  sayılır. Hazır sıralarda bütün USB türleri birlikte durur; kendi sıranızı yazarken
  ikisini de ekleyin.
- Tahtanın şu an açıldığı aygıt sıradan çıkarılamaz; araç böyle bir sırayı reddeder.
- **Yalnız disk** seçilince USB ile kurtarma ya da kurulum yapılamaz. Gerekince sırayı
  bu araçla ya da BIOS ekranından geri değiştirin.
- Yazma WOL ayarındaki gibidir: onay sorulur, BIOS'un yedeği `/var/backups/eta-112-bios/`
  dizinine alınır, yalnız sıra listesi değişir ve BIOS geri okunup karşılaştırılır.
- ⚠ Yazma sürerken elektriği kesmeyin; yarıda kalırsa tahta açılmayabilir.
- Değişiklik **yeniden başlatınca** etkili olur.

#### Faz 2 AMD (VESTEL 14MB37C1, BIOS L0.30)

BIOS ekranındaki yeri **Boot → Boot Option Priorities**. Bu BIOS'ta liste takılı aygıtlara
göre değişir, bu yüzden menüde dört hazır sıra vardır:

```bash
sudo eta-112.py acilis oku                   # şimdiki liste
sudo eta-112.py acilis ayarla once-usb       # önce USB, sonra disk
sudo eta-112.py acilis ayarla once-disk      # önce disk, sonra USB (BIOS'un kendi düzeni)
sudo eta-112.py acilis ayarla once-ag        # önce ağ (PXE), sonra USB ve disk
sudo eta-112.py acilis ayarla disk-ag        # önce disk, sonra ağ (PXE) ve USB
```

- BIOS takılan USB belleği listeye kendisi ekler, çıkınca siler ve normalde diskin
  arkasına koyar. **Önce USB** seçilince listenin başına `ETA-112: once USB` adlı bir
  işaret girdisi konur; BIOS sonradan takılan belleği bunun arkasına, yani diskin önüne
  ekler. İşaret girdisi hiçbir aygıtı göstermez, BIOS onu geçip sıradakini dener.
  Bu tahtada denendi: "Önce USB" seçiliyken takılı bellekten açıldı, bellek çıkarılınca
  ETAP her zamanki gibi açıldı.
- **Önce disk** işaret girdisini siler.
- **Ağdan açılış (PXE)** bu BIOS'ta vardır ama kapalı gelir ve BIOS ekranında menüsü
  gizlidir. `once-ag` ve `disk-ag` onu açar (yalnız IPv4), `once-usb` ve `once-disk`
  kapatır. Ağ girdisini listeye bir sonraki açılışta BIOS'un kendisi ekler ya da siler.
  Bu tahtada denendi: açılış dosyası ağdan indirildi ve tahta onunla açıldı.
- Ağdan açılış için ağda UEFI (x64) destekleyen bir PXE sunucusu gerekir. Sunucu yoksa
  `once-ag` seçiliyken her açılış yaklaşık 1 dakika uzar, sonra diske geçilir. `disk-ag`
  açılışı uzatmaz; ağ yalnız disk açılmazsa denenir.
- ⚠ `once-ag` seçili tahta, ağda ilk yanıt veren PXE sunucusundan açılır. Yalnız
  güvendiğiniz bir ağda kullanın, işiniz bitince `once-disk` ile kapatın.
- Ağdan açılış açıkken takılan USB bellek ağın arkasına düşer. Önce USB denensin
  istiyorsanız `once-usb` seçin.
- USB'den açılış bu modelde bütünüyle kapatılamaz. **Önce disk** seçiliyken USB ancak
  disk açılmazsa ya da BIOS'un açılış menüsünden seçilirse denenir.
- Bellek UEFI ile açılabilir olmalıdır. Kendini sabit disk olarak tanıtan USB aygıtlar
  (harici diskler ve bazı bellekler) tahtanın diskinin arkasına düşer; onları BIOS'un
  açılış menüsünden seçin.
- Sistem güncellemesi `pardus` girdisini yeniden başa alabilir. **Sırayı oku** bunu
  gösterir; sırayı bir kez daha ayarlamak yeter.
- "BIOS'un ayar alanı şu an dolu" uyarısı çıkarsa tahtayı bir kez yeniden başlatıp yeniden
  deneyin. BIOS bu alanı dolunca açılışta kendisi boşaltır.
- Flash'a doğrudan yazılmaz; liste UEFI üzerinden değişir ve geri okunur. Eski liste
  `/var/backups/eta-112-bios/` dizinine kaydedilir. Sistem UEFI ile açılmış olmalıdır.

---

### Dokunmatik sürücü

`eta-touchdrv` sürümlerini sırayla deneyip "düzeldi mi?" diye sorar; onayladığınız
sürümü kalıcı hale getirir. Kalibrasyon kayması / yanlış dokunma noktası gibi
sorunların hangi sürücü sürümünden geldiğini bulmak içindir.

⚠ Bu bölüm **deneyseldir**. Menüye girerken seçeneklerin tam olarak test edilmediği ve
donanım/yazılım yapılandırmasına zarar verebileceği uyarısı gösterilir; açıkça `e`
yanıtı verilmeden alt menü açılmaz.

```
  ETA-112 > Dokunmatik sürücü
────────────────────────────────────────────────────────────
  ▸ 1 Durum
    2 Sürümleri listele
    3 Sürüm dene — hızlı
    4 Sürüm dene — tam
    5 Kalibrasyonu oku
    6 Kalibrasyon karşılaştır
    7 Ekrana dokunarak kalibre et
    8 Başlangıç durumuna dön
    9 Sabitlemeyi kaldır
      Geri
────────────────────────────────────────────────────────────
  ↑/↓ gez · Enter seç · 1-9 doğrudan · Esc geri
```

Deneme iki kademeli. Kalibrasyon polinomunu kullanıcı uzayındaki sunucu uyguladığı
için kalibrasyon sorunlarında **hızlı** kademe hem doğru hem yeterlidir:

| | Ne değişir | Süre |
|---|---|---|
| **Hızlı** | yalnız sunucu ikilisi | saniyeler |
| **Tam** | kernel modülü + sunucu + servis + udev | dakikalar (DKMS derler) |

- Paketler çalışma anında GitHub'dan indirilip **sha256 ile doğrulanır**. İnternetsiz
  ortamda `--yerel <depo>/dokunmatik` kullanın.
- Panel tipi (OTD/4 kamera ↔ Optical/2 kamera) `lsusb` ile bulunur; hangi servis
  örneğinin başlatılacağını ve hangi sunucu ikilisinin değiştirileceğini bu belirler.
  Panel tanınmazsa araç **varsaymaz**: menüde sorar, betikte `--tip otd|optical`
  bekler.
- Başlangıç durumu yedeklenir; onay vermeden çıkarsanız otomatik geri yüklenir.
- Onaylanan sürüm `apt-mark hold` + apt pin ile sabitlenir (yoksa otomatik güncelleme
  geri alır). Kaldırmak için `dokunmatik serbest`.

Arşiv, sürüm matrisi ve deneme sırasının nasıl çıkarıldığı:
[`dokunmatik/README.md`](dokunmatik/README.md)

#### Kalibrasyonu cihazdan okuma

Sürüm denemesi sonuç vermezse sorun sürücüde değil, **panelin EEPROM'undaki
kalibrasyon verisinde** olabilir:

```bash
sudo eta-112.py dokunmatik kalibrasyon oku --cikti saglam.json    # sağlam tahtada
sudo eta-112.py dokunmatik kalibrasyon oku --cikti sorunlu.json   # sorunlu tahtada
     eta-112.py dokunmatik kalibrasyon karsilastir saglam.json sorunlu.json
```

Karşılaştırma blokları bayt ve `float32` olarak gösterir; kalibrasyon polinomunun
katsayıları doğrudan görülür. Tek fark `c1` katsayısının işaretiyse panelin eksenleri
takas olmuş demektir.

⚠ Okuma protokolü doğrulanmıştır, **yazma komutu doğrulanmamıştır**. `kalibrasyon yaz`
yalnızca aynı panelden alınmış bir yedeği geri yüklemek içindir; `--onayliyorum`,
otomatik yedek ve ayrı teyit ister, OTD (`2621:*`) panellerde kapalıdır. Kesinlik
dökümü: [`dokunmatik/belgeler/kalibrasyon-protokolu.md`](dokunmatik/belgeler/kalibrasyon-protokolu.md)

OTD (`2621:*`) panellerde ham blok yedeği alınıp geri yüklenebilir. Yazma yükünün
düzeni varsayıma dayandığı için önce **no-op testi** ile sınanır — bir blok kendi
değeriyle yazılır, hiçbir bayt değişmez (`x & x = x`), yanlış adresleme yazmadan
önce/sonra dökülen pencere karşılaştırılarak yakalanır:

```bash
sudo eta-112.py dokunmatik kalibrasyon yazma-testi --onayliyorum            # sına
sudo eta-112.py dokunmatik kalibrasyon depo --bolum 0x80 --tam --cikti ccb.json
sudo eta-112.py dokunmatik kalibrasyon depo-yaz ccb.json --onayliyorum      # geri yaz
```

Geri yükleme blok 0'ı (seri / `ProductKey`) atlar, yazmadan önce hedefi yedekler ve
her bloğu geri okuyup doğrular. Kalibrasyon panele özgü olduğu için bu bir
**kurtarma** adımıdır; ardından panelin kendi aracıyla yeniden kalibre edilmeli.

#### Ekrana dokunarak kalibrasyon

Menüdeki **Ekrana dokunarak kalibre et**, `eta-touchdrv` paketindeki üretici aracını
açar. Ekranda sırayla artı işaretleri çıkar, her birinin merkezine dokunulur:

```bash
sudo eta-112.py dokunmatik kalibrasyon ekran              # 4 nokta
sudo eta-112.py dokunmatik kalibrasyon ekran --gelismis   # 16 nokta (yalnız Optical)
sudo eta-112.py dokunmatik kalibrasyon ekran --sifirla    # kalibrasyonsuz duruma dön
```

| Panel | Araç | Açtığı aygıt |
|---|---|---|
| OTD (`2621:*`) | `OtdCalibrationTool` | `/dev/OtdOpticTouch` |
| Optical (`6615:*`) | `calibrationTools` | `/dev/optictouch` |

⚠ Bu araçlar yalnız **0.1.x kernel modülüyle** çalışır. Araçlar tüm paketlerde hâlâ
bulunsa da 0.2.0'dan beri modül `/dev/OtdUsbRaw000` / `/dev/IRTouchOptical000`
oluşturuyor ve araç eski düğümü bulamıyor. eta-112 uyumluluğu sürüm numarasından
değil, aracın açtığı düğümün varlığından anlar. Uyumsuzsa aracı çalıştırmaz,
gereken sürümü ve o sürümün bu çekirdekte kurulup kurulamayacağını söyler. 0.1.x
modülünün 6.8+ çekirdeklerde (ETAP 23) derlenmesi beklenmediği için bu tahtalarda
seçenek şimdilik yalnızca bilgi verir.

Araç, çalışan Xorg'un ekranında (`-auth` dosyasıyla) açılır ve 5 dakikada
bitmezse kapatılır. Yeni katsayılar panele yazılır; önceki kalibrasyon yedeklenemez,
yalnızca sıfırlanabilir.

---

### Saatle açılma

```
  ETA-112 > Saatle açılma
────────────────────────────────────────────────────────────
  ▸ 1 Durumu göster
    2 Saat ve gün ayarla
    3 Kapat
      Geri
────────────────────────────────────────────────────────────
  ↑/↓ gez · Enter seç · 1-9 doğrudan · Esc geri
```

Kapalı tahtayı seçtiğiniz gün ve saatte kendiliğinden açar. Ağ gerekmez.
Tahtanın donanım saatine alarm kurulur; saat gelince tahtayı bu alarm açar.

- **Durumu göster**: tahtanın modelini, ayarlı saati, günleri ve sıradaki açılışın
  tarihini gösterir. Alarm kurulu değilse ya da model denenmemişse uyarır.
- **Saat ve gün ayarla**: önce saati (`07:45`), sonra günleri sorar: hafta içi, her gün ya
  da kendi yazdığınız günler. Ayarı değiştirmek için de burası kullanılır.
- **Kapat**: alarmı siler ve tahtaya kurulan dosyaları kaldırır.

```bash
sudo eta-112.py saat oku                              # ayar ve sıradaki açılış
sudo eta-112.py saat ayarla 07:45                     # hafta içi 07:45
sudo eta-112.py saat ayarla 07:45 --gunler hergun     # her gün
sudo eta-112.py saat ayarla 08:10 --gunler pzt,çar    # yalnız seçilen günler
sudo eta-112.py saat kapat                            # kapat, alarmı sil
```

Günler `haftaici`, `hergun`, `haftasonu` ya da `pzt,sal,çar,per,cum,cmt,paz` biçiminde
yazılır. `--gunler` yazılmazsa önceki günler korunur; ilk ayarda hafta içi seçilir.

Araç ayarlamadan önce donanıma bakar:

- **Model:** alarmla açılma şimdilik Faz 1 (VESTEL 14MB24A, BIOS 4.6.5) ve Faz 2 AMD
  (VESTEL 14MB37C1, BIOS L0.30) tahtada denendi. Diğer modellerde araç uyarır ve onay
  ister; komut satırında `--yes` bu soruyu atlar. Onay verirseniz birkaç dakika
  sonrasına ayarlayıp tahtayı kapatarak bir kez deneyin.
- **BIOS ayarı (Faz 2 AMD):** BIOS'taki **Advanced → ACPI Configuration → RTC Alarm Power
  On** ayarı **By OS** olmalıdır; değilse BIOS alarmı tahta kapanırken siler. Araç başka
  bir değer bulursa söyler ve onayınızla düzeltir.
- **Donanım saati:** açılış alarmı olup olmadığına ve alarmın seçilen günler arasındaki en
  uzun süreye kurulup kurulamadığına bakılır. Bazı donanım saatleri alarmı en çok bir gün
  sonrasına kurabilir; araç o zaman **Her gün** seçmenizi ister.

Bilmeniz gerekenler:

- Tahtanın fişi takılı kalmalıdır.
- Tahta o saatte zaten açıksa bir şey olmaz.
- Resmî tatiller bilinmez; uzun tatilde tahta açılmasın istiyorsanız **Kapat**'ı seçin.
- Ayar tahtanın kendi sisteminde yapılmalıdır. Canlı (USB) ortamda yalnızca durum
  gösterilir.
- Alarm tek seferliktir ve yeniden başlatınca silinir. Bu yüzden tahtaya küçük bir
  zamanlayıcı kurulur (`eta-112-saatle-ac.timer`); her açılışta ve tahta açıkken 10
  dakikada bir sıradaki alarmı yeniden kurar. Ayar `/etc/eta-112/saatle-ac.json`
  dosyasındadır.
- Tahta BIOS ekranından ya da başka bir işletim sisteminden kapatılırsa alarm kurulu
  olmayabilir.
- Elektrik kesintisinden sonra alarmın tahtayı açıp açmadığı denenmedi.

---

## Notlar

- Araç **root** ister (`sudo`).
- Menüsüz de kullanılabilir: `eta-112.py <kullanici|bios|mac|wkey|wol|acilis|dokunmatik|saat> --help`
- Geliştirirken: `eta-112.py` değiştirilince `./gom.sh` çalıştırılmalı — `baslat.sh`
  Python kaynağını gömülü taşır.
