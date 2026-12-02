# SSS ve sorun giderme

**[English](FAQ.md)** · [Rehber](PORTING.tr.md) · [Kontrol listesi](CHECKLIST.tr.md)

CHOPPAH portlanırken, YANKI ve hello-smk37 yazılırken karşılaşılan sorunlar ve çözümleri.

## Derleme

| Görürsen | Sebep ve çözüm |
|---|---|
| `no toolchain` | `JIELI_TOOLCHAIN`, içinde `pi32v2/` **olan** klasörü göstermeli, bir üstünü değil. Varsayılan `~/.jieli/toolchain` (`jieli-linux-toolchains-*`'e bağlantı). |
| Bootstrap gitee'den indirirken duruyor | gitee arada bağlantıyı koparıyor: tekrar çalıştır (yapılanı atlar). Ya da SDK'yı `AC79NN_SDK_V1.2.1_2023-12-13` etiketinden seyrek klonla (`cpu/wl82/tools`). |
| `FileNotFoundError: .../fw-AC79_AIoT_SDK/include_lib` | Bu, fm1-base şablonunun FM-1 derlemesi; o bütün SDK'yı istiyor. Bu rehberdeki SMK derlemeleri sadece üç dosyayla çalışır. |
| Yamalar Windows'ta uygulanmıyor | Git LF'yi CRLF'ye çevirdi: `git clone -c core.autocrlf=false ...` ile klonla, Git Bash'te değil WSL'de derle. |
| FM-1 derlemesi artık bayt bayt aynı değil | SMK'ya ait bir şey `#if BOARD_SMK37` dışında kalmış, FM-1 yoluna yeni bir derleyici bayrağı girmiş ya da referans başka bir günden (`__DATE__`). Referansı bugün yeniden derle, sonra adım adım ara. |
| Release derlemesi reddediyor: `needs a screenshot` | `fm1.toml`'daki `screenshot` var olmalı: repoda en az 240 × 240, kare bir PNG. Simülatörde al (senaryoda `shot screen.png`). |
| `words.tsv: needs a '# url: …/words/' line` | Ekran okuyucunun kelime listesi, henüz sitesi olmasa bile URL satırı istiyor. |
| Aynı kaynak release'ten farklı paket veriyor | Fontları imaja Pillow çiziyor: sürümünü sabitle (CI Python 3.13 ve Pillow 13.0.0 kullanıyor), aynı gün derle. |
| Başlık dosyası değişikliği bir şey yapmıyor | Derleme bazen kaçırıyor: onu içeren dosyalara `touch` at, yeniden derle, hash'i karşılaştır. |
| İmaj `0x97400`'e sığmıyor / RAM dolu | Büyük tamponlar statik RAM'e değil pool'a; her derlemede ölç (derleme imajı, RAM'i ve pool'u yazar). Bir özelliği sessizce çıkarma: seçenekleri listele. |

## Kurulum

| Görürsen | Sebep ve çözüm |
|---|---|
| `needs mido and python-rtmidi` | Paketlerin kurulu olduğu venv'i etkinleştir (`source …/bin/activate`) ya da `pip install mido python-rtmidi`. |
| Kurulum aracı klavyeyi bulamıyor | Sadece şarj eden kablo ya da MIDI portunu bir DAW veya Web MIDI kullanan bir tarayıcı sekmesi tutuyor. |
| %3'te takılıyor, `USB LOST` | Hızlı kurulum SMK'da çalışmıyor. Katmanın kurulum aracı kendiliğinden klasik kuruluma geçer; eski bir araçta `--classic` gerekir. |
| Yarıda kalınca ekranda UPDATE MODE | Aynı kurulumu tekrar çalıştır: yükleyici kaldığı yerden devam eder. |
| Kurulum aracı paketi bu modele ait değil diye reddediyor | FM-1 paketiyse doğru: SMK onu her yolda reddeder. `BOARD=smk37` ile derle (Elite ya da MKE için `MODEL=` de). |
| Kurulumdan sonra yanlış sürüm çalışıyor | Eski bir kopya kurulmuş. Her kopyadan sonra SHA-256'yı, her kurulumdan sonra `--info`'yu kontrol et. |
| Güncellemeden sonra ayarlar sıfırlandı | Ayar kaydının boyu ya da magic'i değişti. Yeni alanları sona ekle, eski ve kısa kaydı da kabul et. |

## Klavyede

| Görürsen | Sebep ve çözüm |
|---|---|
| Bırakınca pitch bükmesi açık kalıyor | Tekerleğin merkezi döngü çağrısı başına takip edilmiş. Zamana göre takip et (en fazla 250 ms'de bir adım), 250 ms hareketsiz kalınca yeniden ortala; bir kalibrasyon ekle (CHOPPAH: GLOBAL + üç kez KNOB BANK). |
| Pad vuruştan sonra "basılı" kalıyor | Pad tabanının üstünde duruyor: bırakmayı tepeye göre de algıla (felucca-bsp yaması `0002`). |
| Bütün pad LED'leri bir an yanıyor | LCD ile pad LED'leri SPI1'i paylaşıyor: LED verisini sadece LCD transferlerinin arasında gönder. |
| FX, SEQ, PLAY, REC bir şey yapmıyor | Bir düğme döngüsü 14'e kadar dönüyor (FM-1'in sayısı): kartın sayısını kullan (`FM1_NBTN` / `PLAT_SMK_NBTN`). |
| Knob bir tıkta iki adım atıyor | Tık başına bir adım: katmanın encoder okumasını kullan, kendininkini ekleme. |
| MASTER'ı kısmak bir süre bir şey yapmıyor | Sanal konumu tepeyi geçmiş: sınırla. |
| Ekranda K5–K8 olması gereken yerde K1–K4 yazıyor | FM-1'den gelen etiketler: `BOARD_SMK37` arkasında düzelt, FM-1 metnini koru. |
| Debounce ya da basılı tutma süreleri tuhaf | Tarama karesiyle sayılmışlar; SMK başka bir hızda tarıyor. Milisaniyeyle say (`plat_ms()`). |

## Yayın

| Soru | Cevap |
|---|---|
| İnsanlar geri dönebilsin diye stok V016 dosyasını koyabilir miyim? | Hayır, M-VAVE'in dosyası. [smk-37-pro-docs](https://github.com/jonathaslacerda/smk-37-pro-docs)'a ya da M-VAVE'in sitesine link ver. |
| Firmware'im The Firmware Hub'a girebilir mi? | Gerçek cihazda test edildiyse (V016'dan kurulup geri dönülmüşse), kendi adı ve yapımcısı, açık lisansı ve paylaşılabilir sesleri varsa. Plak sample'ları içeren başkasının firmware'inin portu giremez. |
| Hangi kimlik numarası? | `SMK-37 Pro_9XY`: fm1-base'de `--release X.Y`. Sadece `--info`'da sürümleri ayırt eder. |
