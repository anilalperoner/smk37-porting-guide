# SMK-37 port rehberi

**[English](README.md)**

[fm1-base](https://github.com/charlesvestal/fm1-base) üzerine kurulmuş bir **M-VAVE FM-1** firmware'ini **M-VAVE SMK-37
Pro** klavyeye taşımanın yolu: kart katmanı, kontrollerin eşlenmesi, flash kuralları, bilgisayarda ve klavyede test,
stoka dönüş ve yayın.

İki gerçek porttan yazıldı, ikisi de bir SMK-37 Pro'da çalışıyor:

| Firmware | Ne | Repo |
|---|---|---|
| CHOPPAH | profikid'in FM-1 için yaptığı Amen break chopper, portlandı | [choppah-smk37-pro](https://github.com/anilalperoner/choppah-smk37-pro) |
| YANKI | space delay'li özgün bir mono synth, SMK için fm1-base üzerinde yazıldı | [yanki-smk37-pro](https://github.com/anilalperoner/yanki-smk37-pro) |

## Oku

1. **[smk37-first-backup](https://github.com/anilalperoner/smk37-first-backup)**: tam flash yedeği. Her şeyden önce.
2. **[PORTING.tr.md](PORTING.tr.md)**: adım adım rehber.
3. **[CHECKLIST.tr.md](CHECKLIST.tr.md)**: yayından önce neler test edilir.
4. **[FAQ.tr.md](FAQ.tr.md)**: yolda karşılaşılan derleme, kurulum ve cihaz sorunları ve çözümleri.
5. **[hello-smk37](https://github.com/anilalperoner/hello-smk37)**: her kontrolü okuyan bir başlangıç firmware'i.
   Kendininkine başlamak için kopyala.
6. **[smk37-switch](https://github.com/anilalperoner/smk37-switch)**: test ederken klavyeyi firmware'ler arasında geçir.
7. **[awesome-smk37](https://github.com/anilalperoner/awesome-smk37)**: SMK-37 için bütün firmware'ler, araçlar ve belgeler.

SLOOP ya da Felucca fork'u mu? Onların katmanı ve adımları genkigenki'nin
[fm1-to-smk37](https://github.com/genkigenki/fm1-to-smk37) port kitinde (`docs/03-porting-steps.md`). Donanım ve
güncelleme protokolü için de referans o kit; bu rehber onun üzerine kurulu.

![Bir portun katmanları](docs/img/layers.svg)

## Tek ekranda

- SMK-37 Pro ile FM-1 aynı çipi (JieLi AC791N), aynı güncelleme yolunu ve aynı boot ROM'u paylaşıyor. Port, bir kart
  katmanı artı fazla kontrollerin eşlenmesinden ibaret.
- SMK'ya ait her şey `BOARD=smk37`'nin arkasında; **FM-1 derlemesi bayt bayt aynı kalıyor**.
- Firmware sadece uygulama alanına, kendi kayıt alanına ve güncelleme hazırlık alanına yazar. **Asla**
  `0x0–0x3FFF`, `0xC0000–0xC1FFF` (Bluetooth + kalibrasyon), `0xF4000–0xFDFFF`, `0xFF000–`.
- Stok **V016**'dan kur; aynı kurulum aracıyla V016'ya dön. SMK'da klasik kurulum.
- Kimlik `SMK-37 Pro_9XY`. Hiçbir repoda M-VAVE dosyası ya da flash yedeği olmaz.

Resmi değildir, M-VAVE ile bağı yoktur. Flash'lamak senin sorumluluğunda.

## Emeği geçenler ve lisans

genkigenki ([fm1-to-smk37](https://github.com/genkigenki/fm1-to-smk37)), Charles Vestal
([fm1-base](https://github.com/charlesvestal/fm1-base)), Leo Kuroshita ([felucca-bsp](https://github.com/hugelton/felucca-bsp)),
profikid ([CHOPPAH](https://github.com/profikid/fm1-break-choppah)), illuminus5 ([Skiff](https://github.com/illuminus5/skiff))
ve kagaimiq'in ([jl-uboot-tool](https://github.com/kagaimiq/jl-uboot-tool)) çalışmaları üzerine kurulu. Metin
Anıl Öner ([aniloner.com](https://aniloner.com)), MPL-2.0 ([LICENSE](LICENSE)). Düzeltmeler için issue aç.
