# SMK-37 port kontrol listesi

**[English](CHECKLIST.md)** · [Rehber](PORTING.tr.md)

Her sürüm için bunu bir issue'ya ya da bir metin dosyasına kopyala ve işaretle. Hangi cihazda ve hangi firmware'den
gelerek denediğini yaz.

## Önce

- [ ] Bu cihazın tam flash yedeği: birebir aynı iki 1 MiB okuma, `0xC1224`'te `trimdat`, iki ayrı yerde
- [ ] M-VAVE `SMK-37 Pro_016.fwsc` elinde (sadece bilgisayarında)
- [ ] Klavye V016'da (`--info`: `SMK-37 Pro_016 [running]`)

## Derleme

- [ ] Upstream commit'leri sabitlendi ve yazıldı (uygulama, fm1-base, felucca-bsp)
- [ ] FM-1 derlemesi referansla bayt bayt aynı (`sha256sum -c`)
- [ ] `BOARD=smk37` derlemesi bağlanıyor; uygulama imajı ≤ 619.520 B; statik RAM ölçüldü
- [ ] Kimlik istenen gibi `SMK-37 Pro_9XY`
- [ ] Simülatör senaryosu geçiyor; ekran görüntüleri alındı
- [ ] `smk37_flash_test`, `smk37_ota_test`, `smk37_ldr_test` (kendi `DUMP`'ınla), `smk37_install_test` geçiyor
- [ ] Paketin SHA-256'sı yazıldı

## Kurulum

- [ ] Katmanın kurulum aracıyla V016'dan kuruldu (klasik kurulum), hata yok
- [ ] `--info` yeni kimliği gösteriyor
- [ ] İlk açılış: ekran, ses, çökme döngüsü yok

## Kontroller (her biri, iki yönde)

- [ ] 37 tuş C3–C6, yumuşak ve sert: hız takip ediyor
- [ ] Ortadaki F3–G5 tuşları FM-1 tuşlarının işini yapıyor
- [ ] Dış tuşlar (C3–E3, G#5–C6)
- [ ] 16 pad: vuruş, hız, basılı tutma, bırakma (takılı pad yok), hızlı çift vuruş
- [ ] Pad LED'leri: renkler doğru, ekran çizilirken titreme yok
- [ ] 4 fader uçtan uca, soft takeover, FADER BANK
- [ ] K1 MASTER: ince ve büyük adım, tepede duruyor, geri çevirince hemen iniyor
- [ ] K2–K8 tık başına bir adım, doğru yönde; KNOB BANK
- [ ] Pitch tekerleği: yavaş ve hızlı itişten sonra sıfırda duruyor; mod tekerleği
- [ ] 18 düğmenin hepsi, FX, SEQ, PLAY, REC dahil; düğme LED'leri
- [ ] Ekran etiketleri SMK adlarıyla (K5–K8, SCALE ...), kesik yazı yok
- [ ] Ses çıkışı (kulaklık / hat), USB ses, USB MIDI giriş/çıkış, kullanılıyorsa MIDI clock
- [ ] Ayarlar kapatıp açınca korunuyor

## Geri dönüş

- [ ] Aynı kurulum aracıyla V016'ya dönüş: `--info` `SMK-37 Pro_016` gösteriyor
- [ ] Stok firmware çalışıyor; kalibrasyon yerinde (tuşlar, padler); Bluetooth eşleşmesi duruyor
- [ ] Tekrar porta geçiş: ayarlar beklendiği gibi

## Yayın

- [ ] Kaynak yayında (repo ya da yamalar + `apply.sh`), commit'ler yazılı
- [ ] Lisanslar ve emeği geçenler; M-VAVE dosyası yok, yedek yok
- [ ] README: önce yedek, önce V016, kurulum, neyi yazar / asla yazmaz, geri dönüş, denenen gidiş-dönüş, bilinen sorunlar
- [ ] Release beta olarak işaretli, denenen cihaz sayısı yazılı, SHA-256 ekli
