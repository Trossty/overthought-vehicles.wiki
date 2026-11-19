# Sürüş, gövde, iç mekân ve ses

> Geliştirici notları (Türkçe). Oyuncu rehberi: [Home](Home) · Tüm notlar: [Developer Notes](Developer-Notes)

## Sürüş hissini ayarlama

Bütün ayar sabitleri tek yerde:
[`CarEntity.java`](https://github.com/Trossty/overthought-vehicles/blob/main/src/main/java/me/trossty/car/entity/CarEntity.java) dosyasının başı.

| Sabit | Etkisi |
|-------|--------|
| `MAX_SPEED` | En yüksek ileri hız |
| `MAX_REVERSE_SPEED` | En yüksek geri hız |
| `ACCELERATION` | Kalkış gücü |
| `BRAKE_STRENGTH` | Fren gücü |
| `ENGINE_DRAG` | Gaz bırakınca yavaşlama |
| `ROLLING_FRICTION` | Yerde sürtünme |
| `MAX_TURN_RATE` | Dönüş keskinliği |
| `FULL_GRIP_SPEED` | Direksiyonun tam tuttuğu hız |
| `MAX_STEER_ANGLE` | Tekerleğin görsel kıvrılma açısı |

## Kabin ve oturma

Araba 2.1875 blok yüksekliğinde ve kabini oyuk — dört duvar ve bir tavan, içi boş.

### Oturma noktası ayağın değil, kalçanın yeri

`getPassengerAttachmentPos`'tan dönen nokta doğrudan oyuncunun konumu olmuyor.
`Entity.updatePassengerPosition` ondan oyuncunun kendi `VEHICLE` bağlanma
noktasını çıkarıyor ve oyuncuda bu sıfır değil:

```java
// PlayerLikeEntity
public static final Vec3d VEHICLE_ATTACHMENT = new Vec3d(0.0, 0.6, 0.0);

// Entity.updatePassengerPosition
konum = araç.konum + aracınOturmaNoktası - yolcununVehicleNoktası
```

`EntityAttachmentType.VEHICLE`'ın enum varsayılanı `ZERO`, ama oyuncu bunu
`EntityDimensions` üzerinden eziyor — yani varsayılana bakıp geçmek 0.6 bloktan
hata demek. Oturma noktası pratikte oyuncunun **kalçasının** gittiği yer.

Oturma noktasına göre oyuncunun ölçüleri (vanilla `BipedEntityModel` araçtaki
oyuncunun yalnızca bacaklarını döndürüyor, gövde ve kafa yerinde kalıyor):

| Parça | Oturma noktasına göre |
|---|---|
| Ayak | -0.60 |
| Kalça / bacaklar | +0.15 |
| Omuz | +0.90 |
| Göz | +1.02 |
| Kafa tepesi | +1.40 |

### Sayılar

`SEAT_HEIGHT = 0.6` seçildi, çünkü 0.6 oyuncunun kendi 0.6'sını tam götürüyor:

| | Dünya y |
|---|---|
| Tekerlekler | 0 – 0.375 |
| Oyuncunun ayağı | 0.00 (arabanın tabanı) |
| Gövde sacı / kabin tabanı | 0.375 – 0.75 |
| Oyuncunun kalçası ve bacakları | 0.75 (tam kabin tabanında) |
| Omuz | 1.50 |
| Göz | 1.62 (ayaktakiyle aynı) |
| Cam bandı | 1.25 – 2.00 |
| Kafa tepesi | 2.00 (camın üst kenarı) |
| Kabin tavanı (iç) | 2.125 |
| Tavan (dış) | 2.1875 |

Bacaklar kabin tabanına oturuyor, kafa tam camı dolduruyor, tavana 0.1 blok pay
kalıyor. Koltuğu buradan oynatırsan tavanı da birebir oynatman gerekiyor —
tek serbestlik derecesi var.

### Camlar

Camlar dokuda saydam bırakılmış delikler: model `entityCutoutNoCull` kullandığı
için alfası sıfır olan pikseller tamamen eleniyor. Böylece dışarıdan içerideki
sürücü görünüyor ve ayrı bir cam malzemesine gerek kalmıyor.

İki koltuk yan yana duruyor. Kabin içi 1.0 blok geniş, koltuklar `±0.22`'de;
oyuncuların gövdeleri sığıyor ama kolları kapılara biraz taşıyor — Minecraft'ta
araç içindeki oyuncularda bu normal, modelleri daraltmadan çözümü yok.

Çarpışma kutusu 1.5'ten 2.1875'e çıktı.

## İç mekân ve animasyon

Kabin oyuk olduğu için içi gerçekten görünüyor, o yüzden içi de var. Hepsi
`tools/GenVehicles.java` içindeki yardımcılarla kuruluyor:

- `frontSeats` / `rearBench`: koyu yanaklı, kumaş (`SEAT_CLOTH`) ortalı koltuklar;
  istenirse krom çubuklu baş dayamaları. Minder kalçanın altında kalacak kadar
  ince, oyuncuyu yutmuyor.
- `dash`: yumuşak siyah üst, kaplama bandı, altında halı kaplı ayak boşluğu;
  orta konsolda turkuaz ekranlı radyo ve krom menfezler, uçlarda menfezler,
  torpido gözü ve kolu; konsol tabana iner, koltuk arası tünelde vites kolu
  (krom çubuk, siyah topuz) ve el freni.
- `gauges`: sürücünün önünde siyah siperlik, iki krem kadran ve kırmızı ibreler.
- `carpet`: kabin tabanı halı.

Corolla, Wrangler, Hilux, Şahin, Mustang ve Atego'nun
kabinleri bunlarla döşeli. Fotoğraf sahnesi: `cabins` (sürücü gözü, aşağı bakış,
camdan).

**Direksiyon yuvarlak.** 16 parçalı bir jant (her parça 22.5° döndürülmüş ince
bir kutu), yatay ve aşağı inen iki kol, sekizgen göbek ve gümüş bir amblem;
kolonun üstünde koyu bir kılıf.

Direksiyon, kolonun eğimini taşıyan `steering_mount`'un **çocuğu**. Bu şart:
`ModelPart` roll'ü pitch'in dışında uyguluyor, yani hem eğilip hem dönen tek bir
parça kolonun ekseni etrafında değil kabinin ekseni etrafında dönerdi.

### Gövde grubu

Karosere bağlı her şey `chassis`'in altında, dört tekerlek değil. Sebebi bu:
viraja yatarken ya da gaza çökerken gövde kendi içindeki bir nokta etrafında
dönüyor, tekerlekler yolda düz kalıyor.

| Hareket | Kaynak | Büyüklük |
|---------|--------|----------|
| Direksiyon dönüşü | `steerAngle` | yol tekerleklerinin 4 katı (tam kilitte ~112°) |
| Viraja yatma | `steerAngle` × hız | tam kilit + tam gazda ~4° |
| Çökme / dalma | yumuşatılmış ivme | ±3.4° ile sınırlı |
| Rölanti titremesi | `age` | 0.16 birim, 0.08 blok/tick üstünde sönüyor |

İvme `CarEntity.animateWheels` içinde tutuluyor ve `lerp(0.3)` ile yumuşatılıyor;
ham tick farkı gövdeyi çökertmek yerine titretecek kadar gürültülü.

### Egzoz

Motor dönerken — yani biri araçtaysa ve depoda yakıt varsa — arkada solda duman
çıkıyor. Rölantide tembel, gazda sık; hız 0.25'i geçince kalın `SMOKE`'a
dönüyor. Park etmiş ama içinde biri olan bir arabanın çalıştığının tek dışarıdan
görünen işareti bu.

### Tampon ve lambalar

Tamponlar artık gövde renginde düz bir blok değil: `bumper()` gri bir tampon ve
dış yüzünde 0.15 taşan siyah bir sürtünme bandı çiziyor (14 tamponun hepsi).
`lamps()` her ince far ve stop kutusuna siyah bir çerçeve ve ortada parlak bir
iç kısım (`LAMP_GLOW` / `TAIL_GLOW`) ekliyor; farlar düz renk lekesi yerine
kasası olan lambalar gibi duruyor.

### Motosiklet: CBR

CBR600RR'ın deposu dizde geniş, üstte daralıyor; üstünde açık tonlu bir sırt,
beyaz şerit ve krom yakıt kapağı. Motorun önünde radyatör, altında koyu bir alt
kaporta ve iki havalandırma yarığı; camın arkasında kadranlı gösterge; kuyrukta
askılı plaka ve iki sinyal.

## Boya

Elinde boyayla arabaya sağ tıkla. 16 vanilla rengi de var. Araba zaten o renkteyse
tıklama normal biniş davranışına düşüyor, boya boşa gitmiyor.

Renk üç yerde birden korunuyor:

| Nerede | Nasıl |
|--------|-------|
| Dünyada duran arabada | `DataTracker` ile, yakındaki herkesin istemcisine gidiyor |
| Kayıt/yükleme arasında | `writeCustomData` içinde `Color` alanı |
| Araba kırılıp eşyaya döndüğünde | `overthought_vehicles:color` veri bileşeni |

Son satır önemliydi: `VehicleEntity.killAndDropItem` düz bir eşya yığını üretiyor,
yani boya sessizce kaybolurdu. Onu geçersiz kıldım. Eşya ikonu da boyayı
gösteriyor: ikonun boyalı kutuları beyaz çiziliyor ve `overthought_vehicles:paint` renk kaynağı
(`PaintTintSource`) onları eşyanın `overthought_vehicles:color`'ıyla, boyanmamışsa aracın fabrika
rengiyle boyuyor. Araçtaki gibi üç ton var (`paint`, `paint_dark`,
`paint_light`). Vanilla bu renk kaynakları listesini dışarı açmadığı için
`TintSourceTypesAccessor` karışımıyla ekleniyor. İpucu balonunda da rengin adı
yazıyor.

### Nasıl çalışıyor

Model renk filtresiyle boyanmıyor — filtre tekerlekleri, camları ve farları da
boyardı. Onun yerine renk başına bir gövde dokusu üretiliyor ve renderer dokuyu
değiştiriyor. 16 doku da [`tools/GenCarTextures.java`](https://github.com/Trossty/overthought-vehicles/blob/main/tools/GenCarTextures.java)
tarafından üretiliyor.

Açık ve koyu tonlar ana renkten çarpanla değil, beyaza ve siyaha karıştırılarak
türetiliyor. Çarpan olsaydı siyah arabada hiç kontrast kalmazdı.

## Animasyonlar ve 3B eşyalar

**3B eşyalar.** Sprey boya ve araba anahtarı artık düz resim değil, kutulardan
yapılmış model: sekizgen gövdeli, etiketi ve kapağı boyanın rengini alan bir
kutu; plastik başlı, kilit/açma tuşlu, dişli bir anahtar ve halkası. Elde, yerde
ve envanterde ayrı açılarla duruyorlar. Dokular `tools/GenItems3D.java` ile
üretiliyor.

**Sürücü araçla birlikte.**

- Motosiklet virajda yattığında **üstündeki oyuncu da aynı eksende yatıyor**
  (oyuncu çizimine bir mixin: `LivingEntityRendererMixin`). Eğim, motorun
  çizildiği formülle aynı (`CarEntityRenderer.leanDegrees`), dönme ekseni de
  aynı (sele hizası). Bu yüzden sürücü selede kalıyor.
- Sürücünün elleri kumandalarda (`BipedEntityModelMixin`). Arabada eller
  direksiyonun üstünde. Sağa kırınca sol el kalkıyor, sağ el iniyor. Motorda
  eller gidonda ve gidon dönünce biri ileri itiyor, öbürü geri çekiyor. Dizler
  de içe toplanıyor. Bir şey kullanırken ya da vururken eller serbest kalıyor.
- Tanımlı her kabinli araçta (araba, kamyonet, tanker) sürücü koltuğunun önünde
  **dönen bir direksiyon** var. Simidi, kolları, göbeği ve kolonu var; ön
  tekerden 2.5 kat fazla dönüyor. Torpido sürücüye normal uzanma mesafesinden
  yakınsa direksiyon torpidonun hemen önüne çekiliyor, içine gömülmüyor.
- **Sürücü artık camın arkasından görünüyor.** Önceden cam oyuncudan önce
  çiziliyor ve onu derinlikte siliyordu. Şimdi tanımlı araçların camı ayrı bir
  model ve sonraki bir çizim grubunda geliyor (`getBatchingQueue(1)`). Kaporta
  `entityCutoutNoCull` ile katı çiziliyor.

**İki tekerlilerde gidon.** Araç tanımındaki kutulara isteğe bağlı
`"steers": true` eklendi. Böyle işaretlenen kutular (çatal, ön çamurluk, far
kafası, gidon, aynalar) ön tekerle birlikte dönüyor. Dönme ekseni ön göbekten en
yüksek dönen kutuya çekilen çizgi, yani çatalın kendi eğimi (rake). Bu sayede
gidon yerinde dönüyor, kaymıyor.

**Park pozları.** Bunlar istemci tarafında yumuşakça oturuyor:

- Kimse binmeyen motor yan sehpasına yatıyor (9°, tekerin yere değdiği çizgide).
- Bağlı olmayan römork burnunu jokey tekerine indiriyor (6.5°, aksın etrafında).
- Takınca ikisi de doğruluyor.

**Kilit flaşörü.** Anahtarla kilitleyince sinyaller bir kez, açınca iki kez
yanıp sönüyor. Kıvılcım tasarımdaki her turuncu lambadan çıkıyor; turuncu lambası
olmayan araçta dört köşeden. Sunucu bunu bir entity status ile bildiriyor
(`STATUS_LOCKED` / `STATUS_UNLOCKED`).

**Hareketli bloklar.**
Araç İstasyonu'nun üstündeki planın üzerinden bir ışık geçiyor (16 kare).

**İstasyon ekranı.**

- Standdaki araç kendi kendine dönüyor. **Fareyle sürükleyerek** de
  çevrilebiliyor.
- Yeni bir araç seçince standa küçük bir sekmeyle oturuyor.
- İnşa edince araç bir an hızla dönüyor, ışık parlayıp sönüyor ve kıvılcımlar
  saçılıyor.

## Gösterge paneli

Arabaya binince eşya çubuğunun iki yanında, ekranın altında tek sıra hâlinde
analog kadranlar beliriyor: solda hızölçer ve onun dışında **devir saati**,
sağda yakıt ve onun dışında küçük sıcaklık kadranı.

**Devir saati:** otomatik şanzıman (`Gearbox.tick/getEngineRpm`); vites
sayısı ve oranları aracın tanımından gelir (`performance.gears`, her vitesin
kırmızı çizgide ulaştığı azami hız payı, sonuncusu 1): verilmezse 5 ileri,
Mustang/Jeep/Hilux/CBR 6, Atego 8, Vespa tek oranlı (CVT). Kısa alt vitesler,
uzun üst vitesler; devir kırmızı çizginin %90'ına gelince vites
büyür, %36'nın altına düşünce küçülür. Her geçiş 6 tik sürer: çekiş kısa bir an
kesilir, devir yeni vitese iner, motor sesi alçalıp kısılır, sonra yeniden çeker.
Ortadaki pencerede vites (`R`, `1`–`8`).

Her vitesin itişi beşlinin kendi değerlerinden okunur (aradakiler logaritmik
ara değer), sonra **motorun tork eğrisiyle** çarpılır (`CarSetup.torque`):
sıralı dört yüksek devirde (%70), sıralı altı ve V6 ortada, V8 aşağıda (%50),
dizel erkenden (%40) tepe yapar; elektrik motoru kalkışta tam iter, %45'ten
sonra gücü tükenir. Eğri vites aralığında ortalama 1'dir: araç toplamda aynı
yolu alır, yalnızca farklı hisseder.

| | Hızölçer | Yakıt | Sıcaklık |
|---|---|---|---|
| Ölçek | 0'dan aracın azami hızının biraz üstüne, 30'un katına yuvarlanmış | E – ¼ – ½ – ¾ – F | rakamsız |
| İbre | mutlak hız (geri viteste de ileri gösterir) | depodaki yakıt | motor sıcaklığı |
| Uyarı | %35'in altında anahtar ikonu kırmızı yanar | %10'un altında pompa ikonu kehribar yanar | kaynarken termometre kırmızı yanar |

Sıcaklık kadranında rakam yok, çünkü gerçek bir araba da sana soğutma suyunun
kaç derece olduğunu söylemiyor — ibrenin kırmızıda olup olmadığını söylüyor.
Kırmızı bölge, motorun gerçekten güç kaybetmeye başladığı orana (`OVERHEAT_AT`)
baskılı: ibrenin bandın içine girmesiyle gücün düşmesi aynı olay.

Üçüncü kadran büyük yüzün küçültülmüşü değil, **kendi boyutunda** (48 piksel)
baskılanıyor: yeniden örneklenmiş bir çerçeve, yanındaki iki keskin çerçevenin
arasında hemen belli olurdu. Sağ tarafta duruyor çünkü sol taraf sohbetin yeri.

Hız, arabanın gerçek sürat değerinden geliyor ve dünyanın kendi biriminde,
**blok/saniye** okunuyor: bir saniye yirmi tik, yani `blok/tik × 20`. Kadranın
sonu sabit değil: `getRatedTopSpeed()` — aracın gövdesi, motoru, yakıtı,
turbosu ve parça sınıfları, aşınma hariç — ×1,12 ve 3'ün katına yuvarlanmış.
Fabrika Corolla 15'te biten bir kadran görüyor; turbolu, performans motorlu bir
V8 daha uzununu. Kadranın altındaki yazılar (sayaç, menzil) kadrana sığmazsa
küçülüyor.

İbreler ani zıplamıyor: her kare hedefe doğru `NEEDLE_RESPONSE` kadar
yaklaşıyorlar, kare süresi hesaba katıldığı için hız salınımı FPS'ten bağımsız.
Araçtan inince ibreler sıfırlanıyor, böylece bir sonraki binişte gerçek
göstergeler gibi sıfırdan süpürerek yerine oturuyorlar.

Kadranın değişmeyen kısmı — çerçeve, kadran yüzü, kademe çizgileri, kırmızı
bölgeler ve sönük ikonlar — PNG'ye baskılı (devir saatinin çizgileri ve kırmızı
bölgesi motora göre değiştiği için her karede çiziliyor). Yalnızca ibre, rakamlar
ve yanan uyarı ikonu her karede çiziliyor; aksi hâlde sabit bir resim için her
karede birkaç yüz çizim çağrısı harcanırdı.

Kadranlar hiçbir zaman üst üste dizilmiyor; küçük pencerede hepsi birlikte
küçülüyor. Ölçek iki sınırın küçüğü: sıra eşya çubuğunun iki yanına sığmalı ve
ekran yüksekliğinin en fazla %22'sini kaplamalı (`MAX_HEIGHT_SHARE`). Büyük
ekranda tam boyda kalıyorlar. Ölçek 0,45'in altına inecekse rakamlar
okunmayacağı için kadranlar hiç çizilmiyor.

### Ayarlar

| Yer | Sabit | Etkisi |
|-----|-------|--------|
| `DashboardHud` | `DIAL_STEP_KMH`, `DIAL_HEADROOM` | Hız kadranının yuvarlama adımı ve azami hızın üstündeki pay |
| `vehicle/*.json` | `performance.gears` | Aracın vites sayısı ve oranları |
| `CarSetup` | `UPSHIFT`, `DOWNSHIFT`, `torque` | Vites atılan devir oranları ve tork eğrisi |
| `DashboardHud` | `NEEDLE_RESPONSE` | İbre yumuşatması (büyük = daha çevik) |
| `DashboardHud` | `WARNING_FRACTION` | Pompa ikonunun yandığı yakıt oranı |
| `CarEntity` | `DAMAGE_WARNING_FRACTION` | Anahtar ikonunun yandığı hasar oranı |
| `DashboardHud` | `HOTBAR_GAP` | Kadranla eşya çubuğu arasındaki boşluk |
| `GenGaugeTextures` | `RADIUS`, `SWEEP` | Kadran boyutu ve yay açıklığı |

Geometri sabitleri `DashboardHud` ile `tools/GenGaugeTextures.java` arasında
aynı adlarla tekrarlanıyor — birini değiştirince dokuları yeniden üret:

```bash
java tools/GenGaugeTextures.java src/main/resources/assets/overthought_vehicles/textures/gui
```

## Sesler

Motor ve korna sesleri modun kendi sentezlenmiş `.ogg` dosyaları — vanilla sesi
veya yer tutucu kullanılmıyor.

| Dosya | İçerik |
|-------|--------|
| `assets/overthought_vehicles/sounds/engine_<ses>_<bant>_<katman>.ogg` | Yanmalı motor döngüleri: 5 ses (`single`, `four`, `six`, `v8`, `diesel`) × 2 bant (`firing`, `load`) × 4 katman, kusursuz 0.800 sn döngü |
| `assets/overthought_vehicles/sounds/turbo_whistle.ogg` | Turbo kompresörünün 2.5 kHz ıslığı, oktavı ve hava sesi, 0.800 sn döngü |
| `assets/overthought_vehicles/sounds/horn.ogg` | 440 Hz + 554.37 Hz iki sesli akor, testere dişi harmonikler, 0.650 sn |

**Motor sesi fizikten geliyor** (`sound/EngineAcoustics`, `client/sound/CarEngineSound`):

- Notanın temeli ateşleme frekansı: `devir / 60 × silindir / 2`. 3000 devirde
  bir dörtlü saniyede 100 kez, bir V8 200 kez ateşler.
- Minecraft bir sesi en fazla bir oktav aşağı/yukarı çalar, o yüzden her ses
  bir oktav arayla dört katmanda sentezlendi (dörtlüde 30, 60, 120, 240 Hz
  ateşlemede; tek silindirde 15'ten başlar). Notanın iki yanındaki iki katman
  eşit güçle (cos/sin) karışır, her biri notayı tam verecek perdeyle çalar.
  Egzozun rezonansı her katmanda hertz olarak sabit, devir çıkınca o da
  kaymıyor.
- Her katman ateşleme düzenine göre iki bant: `firing` bandı temel, ilk
  harmonikler ve iki turluk çevrimin ara düzenleri (V8'in gurultusu, tekin
  tokluğu); `load` bandı üst harmonikler ve yanma gürültüsü. Yük bandı gazla
  ve devirle açılır; gaz kesilince gider, motor boşta "oyuk" ses verir.
- Ses yüksekliği motordan geçen gazdan: güç ∝ devir × nefes doluluğu (gaz
  kapalı ~0.2, açık 1), duyulan genlik bunun karekökü.
- Vites büyütürken gaz kesilir, debriyaj ayrılır, devir kendi kendine
  (her tik kırmızı çizginin %6'sı) yeni vitesinkine düşer; küçültürken ara gaz devri alt vitesin
  isteyeceğine çıkarır. Kalkışta tork konvertörü devri tekerin üstüne kaçırır.
- Turbo mili egzozla (gaz × devir) gecikmeli dolar, yavaş söner; ıslık milin
  hızıyla incelir ve yükselir. Basınç hız² × gaz; gaz kapanınca basınç
  boşaltılır ve `blowoff` çalar (vites aralarında da).
- Pedal sunucuya `PedalsC2SPayload` ile gider, herkes aynı gazı, kesmeyi,
  ara gazı ve blow-off'u duyar. Elektrik motoru, pervane ve dıştan takma
  motor kendi tek döngüleriyle devirle çalar.

**Yol sesi** ayrı bir dosya değil: tekerin altındaki bloğun kendi adım sesi,
araba döndükçe çalınıyor (`client/sound/RoadSurface`). Ses grubuna bakıldığı
için başka modun blokları da kendi seslerini veriyor. Çakıl en sık ve en yüksek,
kum/toprak/çamur, sonra çim ve kar, tahta; taş (asfaltın Minecraft'taki
karşılığı) neredeyse sessiz. Aynı pürüzlülük değeri, hızla çarpılıp sürücünün
kamerasını hafifçe sarsıyor (`mixin/client/CameraMixin`).

İkisi de **mono**, 44.1 kHz, 16-bit. Mono olmaları şart: Minecraft yalnızca tek
kanallı sesi konuma göre sağa/sola yayar ve uzaklığa göre kısar. Stereo bir dosya
her yerde tam sesle çalar — yani araba sesi haritanın öbür ucundan duyulurdu.

### Yeniden üretmek / değiştirmek

Kaynak WAV'lar ve onları üreten kod `sounds-src/` içinde:

```bash
cd sounds-src && javac GenSounds.java && java GenSounds
```

Sonra tekrar `.ogg`'ye çevir:

```bash
oggenc -q 4 -o ../src/main/resources/assets/overthought_vehicles/sounds/engine_four_firing_0.ogg engine_four_firing_0.wav
```

`oggenc` yoksa: `brew install vorbis-tools`.

### Ses ayarı

| Yer | Sabit | Etkisi |
|-----|-------|--------|
| `EngineAcoustics` | `LAYERS` = 4 | Ses başına katman; `GenSounds.LAYERS` ile aynı olmalı |
| `EngineAcoustics.Voice` | `baseHz` | Bir sesin en alt katmanının ateşleme frekansı |
| `EngineAcoustics` | `CLOSED_BREATH` = 0.2 | Gaz kapalıyken nefes doluluğu |
| `EngineAcoustics` | `BLOW_OFF_BOOST` = 0.25 | Blow-off'un duyulacağı en düşük basınç |
| `Gearbox` | `FREE_FALL` / `FREE_RISE` | Debriyaj ayrıkken devrin düşüş / ara gazda çıkış hızı |
| `Gearbox` | `STALL` = 0.3 | Kalkışta konvertörün devri kaçırdığı pay |
| `Gearbox` | `SPOOL_UP` / `SPOOL_DOWN` | Turbonun dolma / sönme hızı |
| `CarEngineSound` | `FLOOR` / `MAX_VOLUME` | Rölantinin oyun içi alt sınırı ve tam ses |
| `CarEntity.honk()` | `1.4F, 1.0F` | Korna sesi ve perdesi |

## 3B eşyalar

Parçalar, bidon, teşhis panosu ve üç araç artık düz resim değil, küplerden
kurulmuş model: envanterde, elde, yerde ve çerçevede 3B görünüyorlar. 24 modelin
hepsini [`tools/GenItemModels.java`](https://github.com/Trossty/overthought-vehicles/blob/main/tools/GenItemModels.java) yazıyor:

```
java tools/GenItemModels.java [onizleme.png]
```

- Bütün modeller tek dokuyu paylaşıyor: `item/materials.png`, her malzemeye
  16×16'lık bir kare. Her yüz, kendi boyu kadar texel alıyor; yani bir texel
  burada da bloğun on altıda biri.
- Silindirler (teker, disk, filtre) ortadan geçen ve her biri biraz daha
  döndürülmüş dilimlerden oluşuyor; 8 ya da 16 kenar.
- Araba eşyası tek model; rengi `overthought_vehicles:color` bileşenine göre eşya tanımındaki
  `tints` veriyor. Renk başına ayrı model ve doku yok.
- Modeller kuzeye bakacak şekilde yazılıyor: ön yüz −z, envanterde sağda görünen
  yüz o.
- Elde tutuş vanilla blok açısında (`[75, 45, 0]`): araçlar elde tekerleri
  aşağıda, dik duruyor.

Kalan düz sprite'lar da 3B oldu ([`tools/gen_paint_tar.py`](https://github.com/Trossty/overthought-vehicles/blob/main/tools/gen_paint_tar.py)):
dört yol boyası tel saplı sekizgen teneke kutu, katran parlak bir yığın, petrol
sızıntısı eşyası üstünde bir damla duran düzensiz bir birikinti; asfalt eşyası
ince bir dilim yerine yarım yükseklikte bir plaka gösteriyor. Sızıntının blok
modeli artık arası boş düzensiz bir birikinti (cutout katmanı), siyah kareler
değil.

## Dokular

Araba ve eşya dokuları kodla üretiliyor, böylece renk değiştirmek kolay:

- [`tools/GenCarTextures.java`](https://github.com/Trossty/overthought-vehicles/blob/main/tools/GenCarTextures.java) — 256×256 varlık dokusu (oyuk kabin daha çok UV alanı istiyor)
- [`tools/GenJerryCan.java`](https://github.com/Trossty/overthought-vehicles/blob/main/tools/GenJerryCan.java) — benzin bidonu eşya dokusu
- [`tools/GenWorkbenchTextures.java`](https://github.com/Trossty/overthought-vehicles/blob/main/tools/GenWorkbenchTextures.java) — tezgâh blok dokuları
- [`tools/GenItemModels.java`](https://github.com/Trossty/overthought-vehicles/blob/main/tools/GenItemModels.java) — bütün eşyaların 3B modelleri, ortak malzeme dokusu (`item/materials.png`) ve eşya tanımları; dosya adı verilirse envanter görünümünün önizlemesini de çizer
- [`tools/GenGaugeTextures.java`](https://github.com/Trossty/overthought-vehicles/blob/main/tools/GenGaugeTextures.java) — gösterge kadranı yüzleri
- [`tools/GenPartTextures.java`](https://github.com/Trossty/overthought-vehicles/blob/main/tools/GenPartTextures.java) — lift, rafineri, pompa, depo ve boru blok dokuları, boru, valf ve lift modelleri.
- [`tools/gen_paint_tar.py`](https://github.com/Trossty/overthought-vehicles/blob/main/tools/gen_paint_tar.py) — boya kutuları, katran, petrol sızıntısı (blok ve eşya), asfalt eşyası
- [`tools/gen_pump_lift.py`](https://github.com/Trossty/overthought-vehicles/blob/main/tools/gen_pump_lift.py) — yakıt pompası ve lift modelleri
- [`tools/gen_tank.py`](https://github.com/Trossty/overthought-vehicles/blob/main/tools/gen_tank.py) — sıvı tankının cam ve kapak dokuları
- [`tools/GenPlantModels.java`](https://github.com/Trossty/overthought-vehicles/blob/main/tools/GenPlantModels.java) — rafineri, jeneratörler, akü dolabı, şarj direği, pumpjack

Her dosyanın tek bir sahibi var: hangi üreticiyi çalıştırırsan çalıştır, başka bir üreticinin dosyasını değiştirmez.
- [`tools/GenWheelTextures.java`](https://github.com/Trossty/overthought-vehicles/blob/main/tools/GenWheelTextures.java) — lastik tipine göre teker dokuları
- [`tools/pickup.bbmodel`](https://github.com/Trossty/overthought-vehicles/blob/main/tools/pickup.bbmodel) — kamyonetin Blockbench projesi (Modded Entity, 256×256)
- [`tools/GenEvItems.java`](https://github.com/Trossty/overthought-vehicles/blob/main/tools/GenEvItems.java) — elektrik motorunun 3B modeli
- [`tools/GenAsphalt.java`](https://github.com/Trossty/overthought-vehicles/blob/main/tools/GenAsphalt.java) — katran, katmanlı asfalt, 12 yol işareti, 4 boya kutusu: dokular, modeller, 392 parçalı blockstate, tarifler, ganimet tablosu
- [`tools/GenTablet.java`](https://github.com/Trossty/overthought-vehicles/blob/main/tools/GenTablet.java) — OBD tabletinin elde çizilen çerçeve, arka yüz ve dolgu dokuları ile eşya modelindeki ekran dokusu (modelin kendisi `tools/items/tools.js`'te)
- Blockbench kiti ([`tools/blocks/kit.js`](https://github.com/Trossty/overthought-vehicles/blob/main/tools/blocks/kit.js)) ile çizilenler: [`tools/items/fine_parts.js`](https://github.com/Trossty/overthought-vehicles/blob/main/tools/items/fine_parts.js) — devirdaim pompası, termostat, yakıt pompası, enjektörler, ateşleme bobinleri, fren kaliperi, rotil ve susturucu; [`tools/blocks/vehicle_crate.js`](https://github.com/Trossty/overthought-vehicles/blob/main/tools/blocks/vehicle_crate.js) — araç kasası; [`tools/blocks/fuel_tank.js`](https://github.com/Trossty/overthought-vehicles/blob/main/tools/blocks/fuel_tank.js) — sıvı tankı. Her betik Blockbench'te çalışır, modelleri yazar ve yanına bir `.bbmodel` bırakır.
- [`tools/LangCheck.java`](https://github.com/Trossty/overthought-vehicles/blob/main/tools/LangCheck.java) — iki dil dosyasının anahtar kümesini, yer tutucu sayılarını ve koddaki `translatable` anahtarlarını karşılaştırır (`java tools/LangCheck.java`)
