# fm1-base tabanlı bir firmware'i SMK-37 Pro'ya portlamak

**[English](PORTING.md)** · [README](README.tr.md) · [Kontrol listesi](CHECKLIST.tr.md) · [SSS](FAQ.tr.md)

M-VAVE SMK-37 Pro'ya iki firmware bu yolla getirildi:
[CHOPPAH](https://github.com/anilalperoner/choppah-smk37-pro) (başkasının FM-1 uygulaması, portlandı) ve
[YANKI](https://github.com/anilalperoner/yanki-smk37-pro) (fm1-base üzerinde SMK için yazılmış yeni bir uygulama).
İkisi de gerçek bir SMK-37 Pro'da çalışıyor ve stok V016'ya sorunsuz dönüyor.

Arka plan, donanım ve güncelleme mekanizması genkigenki'nin [fm1-to-smk37](https://github.com/genkigenki/fm1-to-smk37)
port kitinden geliyor. Bu rehberle birlikte kitin `docs/01-hardware.md`, `02-update-and-recovery.md` ve
`08-pitfalls.md` dosyalarını da oku. Kitin adım adım bölümü (`03-porting-steps.md`) **SLOOP ve Felucca fork'ları**
için yazılmış. Bu rehber kitin anlatmadığı diğer aileyi, **[fm1-base](https://github.com/charlesvestal/fm1-base)
üzerine kurulmuş uygulamaları** anlatıyor.

> Not: fm1-base ve felucca-bsp'de upstream'de `smk37-inhouse` adlı bir dal var. Resmi SMK desteği oraya girdiğinde
> 3. bölümün bir kısmının yerini o alacak. Başlamadan önce kontrol et.

## İçindekiler

0. [Firmware'in hangi aileden?](#0-firmwarein-hangi-aileden)
1. [Başlamadan önce](#1-başlamadan-önce)
2. [Kaynağı al, referans derlemeyi kaydet](#2-kaynağı-al-referans-derlemeyi-kaydet)
3. [SMK-37 kart katmanı](#3-smk-37-kart-katmanı)
4. [Uygulama katmanı: kontrolleri eşle](#4-uygulama-katmanı-kontrolleri-eşle)
5. [Derleme ve bütçeler](#5-derleme-ve-bütçeler)
6. [Bilgisayarda test](#6-bilgisayarda-test)
7. [Klavyede test](#7-klavyede-test)
8. [Kurtarma](#8-kurtarma)
9. [Yayın](#9-yayın)
10. [Öğrenilen dersler](#10-öğrenilen-dersler)

## 0. Firmware'in hangi aileden?

| Görürsen | Aile | Nereye |
|---|---|---|
| `base/` (`charlesvestal/fm1-base`'in submodule'ü ya da klonu), `fm1.toml` içeren `app/`, `base/tools/build.py`'yi çağıran `build.sh` | **fm1-base** | bu rehber |
| `firmware/hal/`, `firmware/src/`, `tools/build.py`, `isod89/sloop-fm1` geçmişi | SLOOP | kitin `03-porting-steps.md`'si, katman `genkigenki/sloop-fm1` deposunun `smk37` dalında |
| `firmware/`, `web/`, `hugelton/Felucca` geçmişi | Felucca | kitin `03-porting-steps.md`'si, katman `genkigenki/Felucca` deposunun `smk37` dalında |

Geçmişi olmayan, kopyalanmış bir kaynak ağacıysa `tools/build.py` ve HAL klasörünü en yakın sürümle elle karşılaştır.

## 1. Başlamadan önce

**Donanım ve güvenlik**

- **M-VAVE V016**'da (`SMK-37 Pro_016`) bir SMK-37 Pro.
- **Önce o cihazın tam flash yedeği**: bkz. [smk37-first-backup](https://github.com/anilalperoner/smk37-first-backup).
  Birebir aynı iki 1 MiB'lık okuma, `0xC1224`'te `trimdat`, iki ayrı yerde.
- Geri dönüş için M-VAVE'in `SMK-37 Pro_016.fwsc` dosyası. M-VAVE'in dosyası: bilgisayarında tut, asla repoya koyma.

**Uyman gereken flash haritası**

![SMK-37 Pro flash haritası](docs/img/flash-map.svg)

| Aralık | Ne | Firmware'in |
|---|---|---|
| `0x00000–0x03FFF` | boot | **asla yazmaz** |
| `0x04000–0x9CFFF` | uygulama alanı (yuva `0x97400` = 619.520 B) | sadece güncelleme yükleyicisi yazar |
| `0x9D000–0xBAFFF` | kayıt alanı: ayarlar, projeler (stok firmware'in VM'i) | uygulamanın verisi |
| `0xBB000–0xBFFFF` | güncelleme hazırlık alanı; güncelleme kaydı `0xBFF00` | güncelleme yolu |
| `0xC0000–0xC1FFF` | Bluetooth eşleşmesi + fabrika kalibrasyonu | **asla yazmaz** |
| `0xC2000–0xE9FFF` | USRFLASH (referans portlarda kullanıcı sample'ları) | isteğe bağlı veri |
| `0xF4000–0xFDFFF` | stok kaynaklar (USR) | **asla yazmaz** |
| `0xFF000–0xFFFFF` | key_mac, cihaza özel | **asla yazmaz** |

Kart katmanı bunu iki kez zorlar (uygulamanın flash kodu da yükleyici de bu adresleri reddeder), testler de kontrol
eder. Bunu gevşetme.

**Bilgisayar**

- Linux x86-64 (ya da WSL2). JieLi araç zinciri sadece Linux için var. Windows'ta
  `git clone -c core.autocrlf=false ...` ile klonla, yoksa yamalar uygulanmaz.
- `git`, `python3`, bir C derleyicisi; kurulum aracı için bir venv içinde `mido python-rtmidi`.
- JieLi pi32v2 araç zinciri, `~/.jieli/toolchain` içinde:
  `curl -fL https://pkgman.jieliapp.com/s/linux-toolchain | tar -xJ -C ~/.jieli`, sonra
  `jieli-linux-toolchains-*` klasörünü `~/.jieli/toolchain` olarak bağla. `JIELI_TOOLCHAIN`, içinde `pi32v2/` olan
  klasörü göstermeli.
- JieLi AC79 SDK'sından üç dosya (etiket `AC79NN_SDK_V1.2.1_2023-12-13`, klasör `cpu/wl82/tools`):
  `uboot.boot`, `cfg_tool.bin`, `cfg/eq_cfg_hw.bin`, `~/fw-AC79_AIoT_SDK/cpu/wl82/tools` içine (`AC79_SDK` ile
  değiştirilebilir). gitee arada bağlantıyı koparıyor, tekrar dene. YANKI'nin
  [`scripts/bootstrap.sh`](https://github.com/anilalperoner/yanki-smk37-pro/blob/main/scripts/bootstrap.sh) dosyası
  bunların hepsini dosyaların SHA-256'larıyla yapıyor, kopyalanabilir.

## 2. Kaynağı al, referans derlemeyi kaydet

Her upstream'i bir commit'e sabitle. Bu rehberdeki katman şunlarla test edildi:

| Proje | Commit | Uygulamadaki klasör |
|---|---|---|
| [fm1-base](https://github.com/charlesvestal/fm1-base) | `c8e0599` | `base/` |
| [felucca-bsp](https://github.com/hugelton/felucca-bsp) | `18eadad` | `base/bsp/` |
| uygulaman (CHOPPAH: [fm1-break-choppah](https://github.com/profikid/fm1-break-choppah)) | ör. `8068c7a` | repo kökü, `app/` |

```sh
git clone https://github.com/<yazar>/<uygulama>.git && cd <uygulama>
git checkout -b smk37 <uygulama-commit>
git submodule update --init --recursive
git -C base log -1 --oneline       # uygulama hangi fm1-base'i kullanıyor
```

Uygulama `c8e0599`'dan farklı bir fm1-base commit'i kullanıyorsa ya `base/`'i `c8e0599`'a taşı (uygulama orada
derleniyorsa) ya da katmanı `git am -3` ile uygulayıp çakışmaları çöz (3. bölüm).

**Referans.** FM-1 paketini değiştirmeden derle, hash'lerini sakla. SMK'ya ait her şey `BOARD=smk37`'nin arkasında
durmalı ve FM-1 derlemesi bayt bayt aynı kalmalı:

```sh
./build.sh
sha256sum app/build/*.fwsc app/build/*.bin > ../fm1-reference.sha256
```

Derlemeler `__DATE__` içerdiği için karşılaştırmayı aynı gün yap (ya da referansı o gün yeniden derle:
`git worktree add ../baseline <uygulama-commit>`).

## 3. SMK-37 kart katmanı

![Bir portun katmanları](docs/img/layers.svg)

Katman iki yama serisinden oluşuyor: biri felucca-bsp, biri fm1-base için. En güncel kopya YANKI'nin
[`patches/`](https://github.com/anilalperoner/yanki-smk37-pro/tree/main/patches) klasöründe: CHOPPAH beta 1'in
katmanı + pad bırakma ve pitch tekerleği düzeltmeleri.

**felucca-bsp** (`base/bsp`)

| Yama | Ne yapar |
|---|---|
| `0001` boards/smk37 | FM-1 adlarıyla giriş HAL'i (`fm1_input.h`: fabrika kalibrasyonlu 37 hıza duyarlı tuş, 18 düğme + LED, 8 encoder, 16 pad, 4 fader, 2 tekerlek, mux'lu ADC'den pil), LCD pinleri ve başlatma (`fm1_lcd_hw.h`), pad LED'leri (SPI1 grup B'de WS2812), `smk_board.h` (flash haritası, ikinci korumalı yasaklı alanlar, yazma pencereleri); `chip/ota.c` stok kayıt adıyla `0xBB000`'de hazırlar ve SMK'da FM-1 paketini reddeder; yükleyici `0x4000–0x9CFFF`'e yazar ve VM'de sadece kayıtları temizler |
| `0002` pad bırakma | pad vuruştan sonra tabanının biraz üstünde kalabiliyor: bırakmayı tepeye göre de algıla |

**fm1-base** (`base`)

| Yama | Ne yapar |
|---|---|
| `0001` SMK-37 hedefi | `tools/build.py`: `BOARD=smk37`, `MODEL=pro\|elite\|mke`, `0x97400` yuvası (linker script'in karta özel kopyası), kimlik `SMK-37 Pro_9XY`, çıktı `ADI-smk37.fwsc`; `fm1pkg_make.py`: SMK bölge tablosu (stok V016 paketindeki gibi); `device/`: flash politikası (sadece kayıt ve hazırlık alanı), JEDEC `0xEB6014`, TRS MIDI girişi yok (pini matrisin bir satırı), SMK düğmelerine göre panel haritası, uygulamanın MASTER'ı olarak K1, `plat_smk_*` API'si (`include/plat.h`); `host/plat_host.c`: simülatöre SMK kontrolleri; `fm1_install.py`: 36 bloklu stok paket, SMK port adları, her yolda model kontrolü; `tests/smk37_*` testleri |
| `0002` | SCALE etiketleri, FX kütüphanesi pad knob'ları, pitch tekerleğinde daha geniş dinlenme bandı, SMK'da klasik kurulum |
| `0003` | sadece `bsp` işaretçisini taşır: `--exclude=bsp` ile uygularken dışarıda kalır |
| `0004`–`0007` | pitch tekerleği: merkez yavaşça takip eder, 250 ms hareketsiz kalınca yeniden ortalanır, kayma çağrı başına değil zamana göre, GLOBAL + KNOB BANK ile öğretilir |
| `0008` | `firmware.json` SMK modelini ve flash parçalarını yazar |

Uygula (uygulamanın kökünden):

```sh
P=/yol/yanki-smk37-pro/patches
(cd base/bsp && git checkout -b smk37 18eadad && git am -3 $P/felucca-bsp/*.patch)
(cd base     && git checkout -b smk37 c8e0599 && for p in $P/fm1-base/*.patch; do git am -3 --exclude=bsp "$p"; done)
```

(Commit istemiyorsan `git am` yerine `git apply`, YANKI'nin bootstrap'ının yaptığı gibi.) Sonra:

```sh
./build.sh && sha256sum -c ../fm1-reference.sha256     # FM-1 değişmemiş
BOARD=smk37 ./build.sh                                  # SMK paketi derlenip bağlanıyor
```

Bu noktada uygulama SMK'da FM-1 haliyle zaten çalışır: ortadaki 27 tuş (F3–G5) FM-1'in tuşları, K2–K8 onun
knob'ları, düğmeler üstlerinde yazan adlarıyla. Klavyenin geri kalanı henüz bir şey yapmaz.

### Katmanın eklediği API (`include/plat.h`, `#if BOARD_SMK37` altında)

FM-1 çağrıları anlamını korur: `plat_keys` = klavye tuşları 5..31, `plat_buttons` = panel haritasına göre FM-1'in
14 düğmesi, `plat_enc(EN_*)` = K2..K8. SMK'nın ekstraları:

| Çağrı | Verdiği |
|---|---|
| `plat_smk_buttons()`, `plat_smk_button_edges(&released)` | 18 düğmenin hepsi (`PLAT_SMK_KNOB_BANK` ... `PLAT_SMK_REC`), basılı / son çağrıdan beri basılan |
| `plat_smk_keys(&lo,&hi)`, `plat_smk_key_edges(&lo,&hi)`, `plat_key_vel(k)` | 37 tuşun hepsi (0 = C3 .. 36 = C6), hız 1..127 |
| `plat_smk_pads()`, `plat_smk_pad_edges()`, `plat_smk_pad_vel(p)`, `plat_smk_pad_pressure(p)` | 16 pad (0..7 üst sıra, 8..15 alt), hız, basılıyken basınç |
| `plat_smk_fader(f)` | fader 0..3: 0..127, okunana kadar -1 |
| `plat_smk_bend()`, `plat_smk_mod()` | pitch tekerleği -8192..8191 (kendini kalibre eder), mod tekerleği 0..127 |
| `plat_smk_enc(k)` | K1..K8 (0..7): son çağrıdan beri kaç adım. K2..K8 `plat_enc` ile ortak: önce okuyan dönüşü alır |
| `plat_smk_leds(bits)`, `plat_smk_pad_rgb(p, 0xRRGGBB)` | düğme LED'leri (+ `PLAT_SMK_LED_PLAY_RED`), pad renkleri (değişince karede bir gönderilir) |
| `plat_master_set(q12)` | MASTER 0..4096: K1'de potansiyometre yok, uygulama `plat_smk_enc(0)`'ı okuyup bunu ayarlar |

SMK'da `PLAT_DATA_OK` hep yanlıştır (orada `0x97000..` uygulama alanı): FM-1'in veri pencereleri yok.

## 4. Uygulama katmanı: kontrolleri eşle

**Port değil de yeni bir firmware mi yazıyorsun?** [hello-smk37](https://github.com/anilalperoner/hello-smk37)'yi
kopyala: kart katmanı, derleme, testler ve her kontrolü okuyan bir uygulama hazır. `app/app.c` dosyası aşağıdaki her
çağrının en kısa çalışan örneği.

SMK kodunu `#if BOARD_SMK37` arkasında **tek bir dosyada** topla (CHOPPAH: `app/ui/smk.c`, 476 satır) ve uygulamanın
birkaç yerinden çağır (giriş okuma, çizim, kayıt). `BOARD_SMK37`'yi uygulamanın her yerine dağıtma.

FM-1 davranışından başla (uygulamanın kılavuzu geçerli kalsın), sonra SMK'nın kontrollerini ekle:

| SMK-37 | Tipik kullanım | Notlar |
|---|---|---|
| K1 | MASTER | Pot yok: `plat_smk_enc(0)`'ı oku, konumu kendin tut, `plat_master_set`'i çağır. dB olarak göster; yavaş çevirişte ince, hızlıda büyük adım (knob sonsuz encoder, hissedilir tık yok). Konumu tavanda sınırla, yoksa geri çevirmek uzun süre bir şey yapmaz. |
| K5–K8 | FM-1'in K1–K4'ü | FM-1'den gelen ekrandaki "K1".."K4" SMK'da K5..K8 olmalı (makro + string birleştirme, FM-1 metni değişmeden). |
| KNOB BANK | K5–K8'de ikinci bank | CHOPPAH: PAN / DENSITY / MATH / CHAOS. YANKI: 3 bank (synth + 2 × 8 efekt). |
| 4 fader, FADER BANK | seviyeler, filtre, send'ler | **Soft takeover**: fader ancak kayıtlı değeri geçince kontrolü alır. |
| 16 pad | performans, efektler | Hız = miktar. SCALE + pad = kilitle iyi bir alışkanlık. Pad, basılıyken düzen değişse bile başlattığını bitirmeli: pad başına durum tut. |
| dış tuşlar C3–E3, G#5–C6 | ek notalar / davullar | `plat_smk_key_edges` 37 tuşun hepsini verir. |
| pitch / mod tekerleği | bükme, filtre ya da LFO | katman kalibre eder; perde hassas bir uygulamaysa kalibrasyon sayfası ekle. |
| düğme / pad LED'leri | durum | pad renklerini sadece değişince gönder. |

**Kayıtlı veri.** Uygulamanın kayıtlarını `0x9D000–0xBAFFF` içinde tut (katman orayı eşliyor). Ayar yapısına yeni
alan eklerken **sona ekle**: eski kayıtlar kısa yüklenir, yeni alanlar varsayılanda kalır. Yüklerken kaydın
uzunluğunu ve sürümünü kontrol et ki başka bir firmware'den kalan veri seninki sanılmasın.

**Kimlik.** Paket kimliği `SMK-37 Pro_9XY`; fm1-base'de `--release X.Y` → `9XY` (YANKI 0.6 = `SMK-37 Pro_906`).
Geliştirme derlemeleri `_900`. Kurulum aracının `--info`'su bunu gösterir, test edenler sürümleri ayırt edebilir.

## 5. Derleme ve bütçeler

```sh
BOARD=smk37 ./build.sh                    # app/build/<uygulama>-smk37.fwsc  (MODEL=elite|mke: burada denenmedi)
cp app/build/<uygulama>-smk37.fwsc ../    # iki kart build/ ara dosyalarını paylaşıyor: SMK paketini kenara al
./build.sh && sha256sum -c ../fm1-reference.sha256
```

| Bütçe | Sınır | CHOPPAH beta 1 |
|---|---|---|
| uygulama imajı | 619.520 B (`0x97400`) | ~559 KB |
| statik RAM | 98.304 B | ~96,5 KB (**çok dar**) |
| pool | ~344 KB | ~317 KB |
| paket | | 656 KB |

Katman, FM-1 derlemesine göre yaklaşık 1,8 KB flash ve 1,2 KB RAM ekliyor. Büyük tamponlar (delay hattı gibi) statik
RAM'e değil pool'a girer. Bir şey sığmazsa söyle ve seç; bir özelliği sessizce çıkarma.

Derlemeler aynı kaynak ve aynı günde birebir aynı çıkar: CHOPPAH'ın `apply.sh`'si release paketini bit bit yeniden
üretir, YANKI'de bunu bir etiketten yapan bir CI işi var.

## 6. Bilgisayarda test

- **Simülatör:** `BOARD=smk37 ./build.sh --host`, uygulamayı simüle edilmiş bir SMK'da derler. Bir senaryo dosyası
  (`tests/scenarios/smk37.txt`) tuşlara, padlere, faderlere, knob'lara basar, değerleri kontrol eder;
  `shot dosya.png` 240×240 ekran görüntüsü alır (README ve hub görselleri için iyi).
- **Katmanın testleri** (`base/tests/smk37_*`):
  `smk37_flash_test` (her yazma yolu yasak alanları reddediyor mu), `smk37_ota_test` (`0xBB000`'de hazırlık; FM-1
  paketi reddediliyor; `STOCK=` ile M-VAVE'in V016'sı kabul ediliyor), `smk37_ldr_test` (yükleyici gerçek bir flash
  imajında: `DUMP=yedegin.bin` ile sadece uygulama alanı değişiyor, gerisi bayt bayt aynı), `smk37_install_test`
  (kurulum aracının her yolunda model kontrolü).
- **Sadece DSP:** ses motorunu platform çağrısı olmadan düz C'de tut (YANKI: `app/dsp/`), bilgisayarda WAV'a
  çal ve klavyeye girmeden önce dinle.

`DUMP`, `STOCK` ve FM-1 paketleri senin dosyaların: değişken olarak ver, asla commit'leme.

## 7. Klavyede test

Katmanın kurulum aracıyla yükle (`base/tools/fm1_install.py`, `mido python-rtmidi` gerekir):

```sh
sha256sum <uygulama>-smk37.fwsc
python3 fm1_install.py <uygulama>-smk37.fwsc   # y ile onayla; 1–2 dakika, kabloyu çekme
python3 fm1_install.py --info                  # SMK-37 Pro_9XY [running]
```

- **Hızlı kurulum SMK'da %3'te takılıyor** ("USB LOST"). Katmanın kurulum aracı SMK modellerinde kendiliğinden klasik,
  bütün paket kurulumuna geçer (eski bir araçta `--classic`).
- V016'dan başla. Başka bir özel firmware'den geliyorsan önce V016'ya dön.
- İlk açılış, firmware'in kendisine ait olmayan veriyi (stok ayarları) temizler. Kalibrasyona ve Bluetooth'a dokunulmaz.

[Kontrol listesini](CHECKLIST.tr.md) baştan sona geç: her tuş yumuşak ve sert vuruşla, padler, faderler uçtan uca,
tekerlekler, her knob, her düğme, LED'ler, ses, USB MIDI, kapatıp açınca ayarlar; sonra aynı kurulum aracıyla
**V016'ya dön ve tekrar geri gel**, her seferinde `--info`.

## 8. Kurtarma

| Durum | Ne yapılır |
|---|---|
| Kurulum yarıda kaldı | Kapatıp aç, aynı kurulumu tekrar çalıştır: yükleyici kaldığı yerden devam eder. |
| Stok'a dönüş | `python3 fm1_install.py "SMK-37 Pro_016.fwsc"` |
| Açılışta çöküyor | fm1-base başarısız açılışları sayar, iki kez çökünce USB'si açık bir güvenli moda geçer; oradan V016'yı yükle. |
| Çipin boot modu gerekiyor | fm1-base katmanı: açılışta REC basılı (`enter_uboot`); açılışta OCTAVE- + OCTAVE+ düğme ayarıdır, boot modu değil. Sonra [smk37-first-backup](https://github.com/anilalperoner/smk37-first-backup)'taki gibi `jl-uboot-tool`. |
| USB'de hiçbir şey cevap vermiyor | Boot alanı bozuksa mask ROM kendiliğinden UBOOT'a girer; değilse JieLi USB_KEY dongle'ı (FM-1 için yapıldı, SMK'da denenmedi). |

`0x0–0x3FFF`, `0xC0000–0xC1FFF` ve `0xFF000–` aralıklarına **sadece kendi** yedeğinden ve sadece bozulduysa yaz.

## 9. Yayın

- **Ad ve emek.** Port, orijinal projenin adını, logosunu ve açılış ekranını korur; önce asıl yazarı an. Kendi
  firmware'in kendi adını ve kendi yapımcı adını alır.
- **Kaynak.** Kaynağı yayınla: ya bir repo, ya da sabitlenmiş upstream commit'leri üzerine yama serileri + bunları
  klonlayıp uygulayan bir `apply.sh` (CHOPPAH). Commit'leri yaz.
- **Lisanslar** değiştirdiğin dosyaları izler: fm1-base MPL-2.0, felucca-bsp dosya dosya lisanslı (başlıklarına bak),
  uygulama kendi lisansında. Skiff'ten alınan kod o kısmı GPL-3.0 yapar.
- **Asla yayınlama:** M-VAVE'in firmware'ini, görsellerini, kılavuzlarını ya da kimsenin flash yedeğini.
  `.gitignore`'a `*.bin` ekle.
- **Paket:** `<uygulama>-smk37.fwsc` ve SHA-256'sını bir GitHub release'ine ekle; beta olduğunu ve kaç cihazda
  denendiğini yaz.
- **README:** ne olduğu, "önce tam yedek al", "V016'dan başla", kurulum, neyi yazıp neyi asla yazmadığı, geri dönüş,
  denenen gidiş-dönüş, bilinen sorunlar, nasıl bildirileceği.
- **[The Firmware Hub](https://thefirmwarehub.com/submit/):** gerçek cihazda test edilmiş (V016'dan kurulup geri
  dönülmüş) bir firmware, kendi adı ve yapımcısı (başka bir yapımcınınki değil), paylaşılabilir sesler (sentezse
  `"sounds": "own"`; plaklardan sample olmaz), açık lisans ve bir `fmhub.json` istiyor.
- Orijinal uygulamaya upstream pull request, yazarı isterse en iyi son.

## 10. Öğrenilen dersler

- **Pitch tekerleği:** merkezi döngü çağrısı başına değil **zamana göre** takip et (en fazla 250 ms'de bir adım).
  Döngü saniyede binlerce kez döner, yavaş bir itiş merkezi sürükler ve bırakınca bükme açık kalır. Ölü bölge ±12.
- **Padler** vuruştan sonra tabanlarının üstünde kalabilir: bırakmayı tepeye göre de algıla, iki tarama arasında
  basılıp bırakılan vuruşları da kapat.
- **LCD ve pad LED'leri SPI1'i paylaşır:** LED verisini sadece LCD transferlerinin arasında gönder, yoksa renkler bozulur.
- **En dar bütçe RAM.** Her derlemede statik RAM'i ölç.
- **Hızlı kurulum SMK'da çalışmıyor**, klasik kurulum çalışıyor.
- **Encoder'lar:** tık başına bir adım; K1'in sonu yok.
- **Zamanlama:** SMK'nın giriş taraması FM-1'in hızında çalışmıyor: tarama karesiyle sayılan her şey (debounce, basılı
  tutma süreleri) zamanla sayılmalı.
- **Düğme döngüleri** `14u` üzerinden dönerse FX, SEQ, PLAY ve REC (id 14..17) kaçar: kartın sayısını kullan.
- **Başlık dosyası değişiklikleri** derlemede bazen fark edilmiyor: onları içeren dosyalara `touch` at, yeniden derle,
  hash'leri karşılaştır.
- **Paketleri kurulum klasörüne kopyalarken** her kopyadan sonra SHA-256'yı kontrol et; bir keresinde eski kopya kuruldu.
- **Değişiklikleri önce konuş**, anlaşınca derle; her kontrolü bir kontrol tablosuna yaz (`SMK37.md` / `CONTROLS`) ve
  senaryo dosyasıyla birlikte güncel tut.
