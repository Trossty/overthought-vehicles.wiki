# Atölye, parçalar ve hasar

> Geliştirici notları (Türkçe). Oyuncu rehberi: [Home](Home) · Tüm notlar: [Developer Notes](Developer-Notes)

## Blok tasarımları

Düz küp olan atölye blokları gerçek 3B modellere çevrildi (`tools/gen_shop_blocks.py`
ile üretildi; dokular `shop_steel`, `shop_red`, `shop_chrome`, `shop_rubber`,
`shop_hazard`, `shop_wood`):

- **Araç Tezgâhı:** ahşap tabla, kırmızı çelik ayaklar, alt raf, kırmızı
  çekmeceli dolap, köşede mengene, lokma kutusu ve üstünde bir anahtar.
- **Araç İş İstasyonu:** tekerlekli kırmızı takım dolabı, yan tutamaklar,
  klavye ve geriye eğik **arıza tespit ekranı** (eski animasyonlu ekran dokusu).
- **Araç Lifti:** makaslı lift. Platform 2 blok geniş, 3 blok uzun (model blok
  dışına taşıyor; çarpışma hâlâ tek blok). Koyarken baktığın yöne göre uzanıyor
  (`facing` özelliği), yani arabayı süreceğin yöne. Kalkınca zemin şasesi, iki
  çift makas kolu (eğim yüksekliğe göre hesaplanıyor), krom hidrolik piston ve
  kırmızı kirişler görünüyor; inikken düz bir tırtıllı plaka. Model:
  `tools/gen_pump_lift.py`.
- **Yakıt Pompası:** MrCrayfish'in pompası tarzında uzun, ince kırmızı kabin;
  önde beyaz çerçeve, koyu başlık. Üstteki siyah LCD canlı: yakıtın adını ve
  doluluk yüzdesini yeşil yazıyor (%15'in altında sarı), gece de parlıyor.
  Altta MrCrayfish'teki gibi kabine gömülü kare bir cam bölme var: beyaz
  çerçeve, köşelerinde parıltı çizgileri olan şeffaf cam ve arkasında
  seviyesine kadar dolu benzin kütlesi; yukarıdan bakınca yüzeyi görünüyor
  (`FuelPumpRenderer`). Tabanca önden bakınca sağ yanda asılı, siyah hortum
  yere inip kabine geri giriyor. Fotoğraf sahnesi: `gasPump`.
  Arkası da boş değil: beyaz köşe çıtaları, panjurlu ve kulplu servis kapağı,
  adadan çıkan besleme borusu; üst kabinde karşı şerit için ikinci bir LCD ve
  isim plakası.
- **Tank:** cıvatalı köşebent dikmeler ve kenarlar, her yanda tek parça cam,
  ortasında cıvatalı rögar kapağı, sarı dolum kapağı ve havalığı olan kabartmalı
  sac kapak, tahliye tapalı taban (bkz. Sıvı Tankı; model
  [`tools/blocks/fuel_tank.js`](https://github.com/Trossty/overthought-vehicles/blob/main/tools/blocks/fuel_tank.js), cam ve kapak dokusu `tools/gen_tank.py`).
- **Yakıt Borusu ve Valfi:** her kol blok sınırında cıvatalı bir flanşla
  bitiyor, iki boru birleşince araya bir flanş çifti giriyor; bağlantı kutusu
  borudan sadece biraz kalın. Valf düz geçen bir boru, iki ucunda flanş, üstünde
  sürgü gövdesi, kapak, mil ve el çarkı; çark açıkken sarı, kapalıyken kırmızı
  (`tools/GenPartTextures.java`).
- **Şarj Direği:** artık bir buçuk blok boyunda, araba tavanı hizasında: kaide,
  yüzünde yeşil şerit olan ince beyaz gövde, ekranı çerçeveli başlık, sağda
  kılıfında duran fiş ve aşağıda halka yapıp kılıfa çıkan kablo. Eşya modeli
  ayrıca küçültülüyor (`models/item/charging_post.json`).
- **Akü Dolabı:** taşan kapak ve arkasında havalandırma ızgarası, kutup başları
  arasında bakır bara, kapıyı çerçeveleyen köşe dikmeleri, menteşeler, sarı
  kulp ve iki yanda uyarı plakası.

Jeneratörlerin dumanı ufak `SMOKE` (biyoyakıtta `WHITE_SMOKE`); dizel iri duman
yerine iki küçük puf çıkarıyor. Fotoğraf sahnesi: `blockGallery`.

## Araç Tezgâhı

**Parçaları** burada yapıyorsun — arabayı değil. Tezgâh gövde, motor, şanzıman,
süspansiyon, lastik ve tanker varili üretiyor; bunları bir araca çeviren tek yer
[araç lifti](#araç-lifti). Tezgâhın kendisi normal çalışma tezgâhında yapılıyor:

```
I I I      I = demir külçe
# C #      C = çalışma tezgâhı
#   #      # = herhangi bir kalas
```

Tezgâha sağ tıkla, soldaki listeden ne inşa edeceğini seç, malzemeleri 3x3
ızgaraya koy ve **İnşa Et**'e bas.

| Ürün | Malzeme |
|------|---------|
| Araba Gövdesi | 6 demir külçe, 2 cam |
| Motor | 4 demir külçe, 2 bakır külçe, 1 kızıltaş bloğu |
| Şanzıman | 3 demir külçe, 2 bakır külçe, 2 kızıltaş tozu |
| Süspansiyon | 3 demir külçe, 1 bakır külçe, 2 balçık topu |
| Lastik | 3 siyah yün, 1 demir külçe |
| Benzin Bidonu | 3 demir külçe, 1 bakır külçe |
| Tanker Varili | 6 demir külçe, 2 bakır külçe |
| Kamyonet Kasası | 6 meşe kalası, 3 demir külçe |

Sağdaki malzeme listesinde eksik olanların sayısı kırmızı görünüyor, **İnşa Et**
düğmesi de malzeme tamamlanana kadar pasif kalıyor.

Izgara depolama değil, tezgâhın üstü: pencereyi kapattığında içindekiler sana
geri dönüyor — tıpkı vanilla çalışma tezgâhı gibi. Bu yüzden tezgâhın blok
varlığı yok, dolayısıyla kaybolacak bir envanteri de yok.

Tarifler veri paketi değil, kodda ([`ModVehicleRecipes`](https://github.com/Trossty/overthought-vehicles/blob/main/src/main/java/me/trossty/car/workbench/ModVehicleRecipes.java)):
tezgâh ızgaraya göre eşleştirme yapmıyor, listeden seçtiğini kuruyor. Yeni bir
araç eklemek o listeye bir satır eklemek demek.

## Araç Lifti

Arabayı havaya kaldıran ve arabanın tek servis noktası olan blok. **Penceresi
yok:** sağ tık mandalı çeviriyor (yukarı/aşağı). Eskiden burada bir montaj ve
yenileme penceresi vardı; araçlar Araç İstasyonu'nda, yenileme Araç Tezgâhı'nda
yapılıyor.

```
i i i      i = demir külçe
I P I      I = demir bloğu
I I I      P = piston
```

### Ve artık gerçekten kaldırıyor

Lift uzun süre bir kapıydı: oyun "bu arabanın altında lift var mı" diye sorardı,
kıpırdayan bir şey yoktu. Kaldırmayan lift masadır.

Şimdi rampa **dört çeyrek blok** çıkıyor — tam bir blok, çünkü tek bloğun modeli
kendi bloğunun en fazla 16 birim üstüne uzanabiliyor. Piston kolu çıkıyor,
tablası arabanın altına giriyor ve araba tablayla birlikte yükseliyor,
tekerlekler boşta kalıyor.

| Kontrol | Ne yapıyor |
|---------|------------|
| Sağ tık | Mandalı çeviriyor: yukarı/aşağı |
| Kızıltaş | Enerji verildiği sürece yukarıda tutuyor |

Kızıltaş mandalın üstüne biniyor, yerine geçmiyor: elle yukarı bırakılmış bir
lift, kol kapanınca yukarıda kalıyor.

Tabla yerden yüksekteyken üstündeki aracı **o sahipleniyor**: araba tablayı
birebir takip ediyor (inerken de), motor hızı sıfırda tutuluyor çünkü
tekerlekler havada. Bu aynı zamanda arabanın iki karış yukarıdaki tabladan
yuvarlanıp düşmesini engelleyen şey. Seviye 0'a inince lift elini tamamen
çekiyor — inmiş liftin üstünden geçmek metal bir plakanın üstünden geçmek.

### Tamir artık havada yapılıyor

**Tamir yalnızca burada, üstelik yalnızca araba kalkmışken.** Hırpalanmış bir
arabaya demir külçeyle tıklamak, araba bir liftin üstünde değilse hiçbir şey
yapmıyor; tıklama binmeye düşüyor, yani yolda kalmıyorsun — arabayı sürüp garaja
götürüyorsun. **İnmiş lift de saymıyor:** tekerleklerinin üstünde duran arabanın
altına kimse giremez, liftin bütün varlık sebebi bu
([`VehicleLiftBlock.isServicing`](https://github.com/Trossty/overthought-vehicles/blob/main/src/main/java/me/trossty/car/block/VehicleLiftBlock.java)).
Lift, arabanın blok konumunun ±2 blok yatay, 3 blok aşağı kutusunda aranıyor,
çünkü araba 2.5 blok uzunluğunda, kimse bloğuna göre park etmiyor ve artık
kalkmış araba liftin bir blok üstünde duruyor.

### Ayarlar

| Yer | Sabit | Etkisi |
|-----|-------|--------|
| `VehicleLiftBlockEntity` | `MAX_LEVEL` | Kaç çeyrek blok çıktığı (model sınırı 4) |
| `VehicleLiftBlockEntity` | `RAISE_PER_LEVEL` | Bir seviyenin kaç blok kaldırdığı |
| `VehicleLiftBlockEntity` | `TICKS_PER_STEP` | Bir seviyenin süresi |
| `VehicleLiftBlockEntity` | `HOLD_REACH` | Tablanın sahiplendiği yarıçap |
| `VehicleLiftBlock` | `REACH` | Tamir için lift arama kutusu |

## Parçalar ve atölye

Demir külçeyle tamir, gövdenin göçüklerini düzeltiyor. Altındaki parçalara
hiçbir şey yapmıyor — bu da buranın doldurduğu boşluk: hiç çarpmamış bir araba
bile yoruluyor ve o zaman ihtiyacı olan şey çekiç değil, **teşhis**.

Arabada aşınan, sökülen ve takılan **24 parça** var. Dördü bu sistemi bir aşınma
çubuğu listesinden fazlası yapıyor.

**Hiçbir parçaya bedava ulaşılmıyor.** Her parça, üstünde duran parçayı
biliyor. Balata tekerleğin arkasında, disk balatanın arkasında, debriyaj
şanzımanın arkasında. Bir parçaya dokunabilmek için üstündeki her şeyin sökülmüş
olması gerekiyor — yani araba üzerinde çalışmak bir menü değil, bir **sıra**.

**Parça yok da olabiliyor.** Durum 0 "bitmiş" değil, "takılı değil" demek;
aşınma 1'de duruyor. Sökme işlemini mümkün kılan şey bu ve `essential`
bayrağının sebebi de bu: şaftı sökülmüş araba yavaşlamıyor, hiç gitmiyor.

**Her biri kendi işini yapıyor.** Hiçbiri "biraz daha aşınma" değil.

**Her parçanın bir sınıfı var.** Aynı parça ekonomik, standart veya performans
olarak yapılabiliyor; yaptığı iş aynı, dayanma süresi farklı. Ayrıntısı
[aşağıda](#parça-sınıfı-ekonomik-standart-performans).

### Sistemler ve sökme sırası

Girinti, neyin neyin altında olduğunu gösteriyor.

| Sistem | Parça | Adet | Ne yapıyor | Şart mı |
|--------|-------|------|------------|---------|
| Motor Bölümü | Hava filtresi | 1 | Hız ve yakıt tüketimi | — |
| | ↳ Ateşleme bobinleri | silindir başına 1 | Kıvılcım; yorgunu yalnızca yük altında tekletir | **evet** (benzinli) |
| | &nbsp;&nbsp;↳ Bujiler | silindir başına 1 (4/6/8) | Gaz tepkisi, tekleme | **evet** |
| | &nbsp;&nbsp;&nbsp;&nbsp;↳ Motor | 1 | Azami hız | **evet** |
| | ↳ Enjektörler | silindir başına 1 | Yakıt tüketimi; takılanı silindirini tekletir, zengin yakar | **evet** |
| | Yağ filtresi | 1 | Motor ve şanzıman ömrü | — |
| | Radyatör | 1 | Motor sıcaklığı | — |
| | Devirdaim pompası | 1 | Su dolaşımı; yorulunca sızdırır, yoksa motor kaynar | — |
| | Termostat | 1 | Isınma; yorulunca açık ya da kapalı takılır | — |
| Elektrik | Akü | 1 | Çalıştırma ve korna | **evet** |
| | ↳ Alternatör | 1 | Akü şarjı | — |
| Aktarma | Şaft | 1 | Güç aktarımı | **evet** |
| | ↳ Şanzıman | 1 | Hızlanma ve geri vites | **evet** |
| | &nbsp;&nbsp;↳ Debriyaj | 1 | Kavrama, hızlanma | **evet** |
| Yürüyen Aksam | Lastikler | 4 | Yol tutuşu | **evet** |
| | ↳ Fren kaliperleri | 4 | Fren; sıkışanı sürter ve aracı o yana çeker | — |
| | &nbsp;&nbsp;↳ Fren balataları | 4 | Fren gücü | — |
| | &nbsp;&nbsp;&nbsp;&nbsp;↳ Fren diskleri | 4 | Fren gücü | — |
| | ↳ Süspansiyon | 4 | Darbe emilimi | — |
| | ↳ Rotiller | 4 | Direksiyon; aşınınca tıkırdar, araç yolda gezinir | — |
| | Direksiyon kutusu | 1 | Direksiyon tepkisi | **evet** |
| Gövde | Egzoz | 1 | Ses ve bir miktar güç | — |
| | Susturucu | 1 | Ses; çürüdükçe yükselir (OBD görmez) | — |
| | Yakıt pompası (depo içi) | 1 | Yakıt beslemesi; yorulunca tam gazda öksürür | **evet** |

Elektrikli arabada bobin, enjektör, yakıt pompası, termostat ve susturucu
yok; dizelde bobin yok (enjektörler var). Bir aracın hiç olmayan parçası
kimsenin yolunu kapatmıyor: dizelde bujiler bobinin arkasında sayılmıyor.

Motora ulaşmak için önce hava filtresi, sonra bobinler, sonra bujiler çıkıyor.
Balataya ulaşmak için teker ve kaliper. Debriyaja
ulaşmak için şaft ve şanzıman. Oyun hangisinin yolu kapattığını söylüyor ve
**en dıştakini** söylüyor — şaft hâlâ takılıyken "debriyajı sök" demenin anlamı
yok.

### Motor vinçle çıkıyor, sehpaya oturuyor

Kaputlu bir arabanın motoru elle sökülmüyor, elle takılmıyor, lift de onu
serbest bırakmıyor: üstten, **motor vinciyle** çıkıyor.

1. Kaputu aç, hava filtresini, bobinleri ve bujileri sök.
2. Vinci arabanın burnuna koy. Koyarken arabaya bakıyorsan bom kaputun üstüne
   gelir; kanca bölmenin ortasından en çok 1,5 blok uzakta olmalı.
3. Vince **boş elle** tıkla (ya da motora, ya da servis ekranındaki **Sök**'e):
   motor kancaya çıkıyor. Cebe hiç girmiyor. Turbo varsa motorla birlikte
   sökülüp sana geliyor.
4. **Çömelip** tıklamak bomu saat yönünde çeyrek tur döndürüyor; motor kancada
   onunla dönüyor.
5. Kanca bir **motor sehpasının** üstüne gelince tıkla: motor sehpaya oturuyor.
   Oradan anahtarla açılıyor, iç parçaları tek tek çıkıyor.

Geri takmak aynı yolun tersi: toplanmış motoru sehpadan kancaya al (açık
motor kaldırılmıyor), bomu bölmeye çevir, tıkla. Motor yalnızca **boş
bölmeye** iniyor; içeride motor varsa önce o çıkıyor. Dükkândan alınmış bir
motor elde vince tıklanınca boş kancaya asılıyor. Vinç kırılırsa kancadaki
motor yere düşüyor.

Kaputu olmayan araçlarda (motosiklet, tekne, uçak) motor eskisi gibi liftten
elle sökülüyor.

### Motorun içi

Motorun tek bir yüzdesi yok; o yüzde içindekilerin ortalaması:

| İç parça | Ne aşındırır | Bitince |
|----------|--------------|---------|
| Segmanlar (silindir başına) | Kilometre, kirli yağ, kirli yakıt | O silindirin kompresyonu düşer; en kötüsü yağ yakar (mavi duman) |
| Supaplar (silindir başına) | Kirli yakıt; kopan triger kayışı **eğer** | Eğik supaplı silindir neredeyse hiç sıkıştırmaz, teklemeyle güç kaybı |
| Silindir kapak contası | Hararet (motor kaynarken çok hızlı) | Conta yanar: iki komşu silindir düşer, su eksilir, beyaz duman |
| Krank yatakları | Az ya da kirli yağ | Vuruntu, yağ dolu olsa bile |

Silindirler birbirinin aynısı aşınmıyor; her aracın kendine göre zayıf bir
silindiri olur. Kopan kayış her zaman ilk silindirin ve aşağı yukarı yarısının
supaplarını eğer; yeni kayış motoru çalıştırır ama eğik supaplar eğik kalır,
o silindirler güç vermez. Kompresyon ölçer her silindiri kendi segmanından,
supabından ve contasından okur.

Motor söküldüğünde içindekiler **motor eşyasında** kalır. Sehpada anahtarla
açınca dört parça çıkar: **pistonlar**, **supaplar**, **conta** ve **krank mili**.
Piston ve supap takımı her silindirin değerini taşır; ipucunda
`Silindir silindir: 1: %90 2: %30 …` diye görünür, eğik supap %0'dır. Aynı
parçaları geri takmak aynı motoru verir; kötüsünü yenisiyle değiştirmek yalnızca
o kısmı düzeltir. Supaplar demirden yapılır:

```
N N
N N      N = demir parçası, I = demir külçe
I I
```

### Servis ekranı

Arabaya **çömelip sağ tıklamak** (ya da **Teşhis Panosu** ile tıklamak) servis
penceresini açıyor: bütün araba tek sayfada.

- Sol taraf arabanın sökülme sırası. Her satır bir parça, girintisi üstündeki
  parçanın altında olduğunu gösteriyor, altındaki çubuk durumu. Yeşil → sarı →
  kırmızı; takılı olmayan parça gri ve `—`.
- Sağ taraf seçili parça: ne işe yaradığı, durumu, yolunu kapatan şey, elindeki
  yedeğin hâli.
- **Sök** ve **Tak** düğmeleri. İkisi de arabanın kendi `removePart` /
  `fitPart` metotlarından geçiyor — yani lift kuralı ve sökme sırası tek yerde
  yazılı, her yerde aynı.
- Altta motor sıcaklığı ve arabanın neden gitmediği.

Pencere parça durumlarını ağ üzerinden hiç taşımıyor: durumlar arabanın
*tracked data*'sında, yani arabayı gören her istemcide zaten var. Taşınan tek
şey hangi araba olduğu.

### Tıklamak hem soru hem iş

Elinde parçayla arabaya sağ tıklamak, ekranı açmadan hızlı yol:

- **Lift yoksa / inmişse** → takılı parçanın durumunu söylüyor. Hiçbir şey
  harcanmıyor.
- **Üstü kapalıysa** → "önce hava filtresi sökülmeli" diyor.
- **Kalkmış liftteyse** → parça değişiyor. Yenisi takılıyor, eskisi **ne hâldeyse
  o hâlde** yere düşüyor; saklayıp sonra geri takabilirsin, çünkü düşen eşya
  durumunu `part_condition` bileşeninde taşıyor.
- **Boş yuvaya** takmak takma, dolu yuvaya takmak değiştirme — boş yuvada geri
  verilecek bir şey yok.

### Belirtiler

Arabanın derdini ölçmeden önce **hissediyorsun**:

| Belirti | Sebebi |
|---------|--------|
| Motor tekliyor, hız bir an düşüyor | Yorgun bir buji, bobin ya da enjektör, ya da kompresyonu kaçıran silindir |
| Yalnızca yük altında tekliyor, rölantide temiz | Yorgun ateşleme bobini |
| Tekliyor, siyah duman, yakıt çabuk gidiyor | Takılan enjektör |
| Tam gazda öksürüyor, son hız düşük; yavaşta normal | Yorgun yakıt pompası |
| Motor hiç ısınmıyor, yakıt fazla gidiyor | Açık takılmış termostat (ya da hiç yok) |
| Radyatör sağlam ama hararet | Kapalı takılmış termostat ya da devirdaim pompası yok |
| Motorun önünden su damlıyor, antifriz azalıyor | Devirdaim pompasının salmastrası |
| Fren basmadan bir yana çekiyor, son hız düşük | O köşede sıkışan kaliper |
| Yolda sağa sola gezinip tıkırdıyor | Aşınmış rotil (direksiyon kutusu hep aynı yana çeker) |
| Egzoz gürültülü | Çürümüş susturucu — okuyucu görmez, kulakla bulunur |
| Frenlerken araç bir yana çekiyor | O köşenin balatası/diski diğer taraftan zayıf |
| Düz yolda bir yana çekiyor | Kot ayarı ya da yorgun bir amortisör |
| Kaputtan buhar, güç %55'e düşüyor | Radyatör bitmiş ya da yok |
| Fren tutmuyor | Balata, disk, lastik |
| Yakıt çabuk bitiyor | Tıkalı hava filtresi |
| Araba hiç çalışmıyor | Şart parçalardan biri yok ya da akü bitik |

Aşırı ısınma dumanı göçük dumanından **farklı parçacık** kullanıyor (bulut,
duman değil): iki arıza farklı parça istiyor, sürücü koltuğundan aynı
görünmemeli.

### Ucuz parça pahalıyı yiyor

Sistemin öğretmek için kurulduğu tek ders: **değiştirmediğin ucuz parça,
arkasındaki pahalıyı mahvediyor.**

- Bitmiş **balata** arkasındaki **diski** 4 katı hızda yiyor.
- Kirli **yağ filtresi** motoru ve şanzımanı 2.2 katı hızda yiyor.
- Bitmiş **alternatör** aküyü boşaltıyor; boşalan akü arabayı durduruyor.

Üçü de ucuz parçalar. Üçü de ihmal edilince pahalı fatura kesiyor.

### Parça sınıfı: ekonomik, standart, performans

Car Mechanic Simulator'daki "ucuz marka / pahalı marka" ayrımı. Aynı şanzıman
üç ayrı sınıfta yapılabiliyor; sınıf hem **ne kadar dayandığını** hem de
**arabanın nasıl gittiğini** değiştiriyor:

| Sınıf | Malzeme | Aşınma | Performans |
|-------|---------|--------|------------|
| Ekonomik | ×1 | ×1.70 | ×0.94 |
| Standart | ×2 | ×1.00 | ×1.00 |
| Performans | ×3 | ×0.55 | ×1.07 |

Performans çarpanı parçanın kendi işine uygulanıyor (motor ve ateşleme parçaları
çekişe, fren parçaları frene, direksiyon kutusu dönüşe…) ve parçalar üst üste
biniyor. Gerçek istemcide, aynı 40 tick'lik gazla ölçülen yol:

| Araba | Yol (blok) |
|-------|-----------|
| hepsi ekonomik | 12,6 |
| hepsi standart | 15,1 |
| hepsi performans | 18,3 |
| V8 | 20,1 |
| V8 + turbo | 23,8 |
| karda yol lastiği / kar lastiği | 9,0 / 15,1 |
| toprakta spor lastik / arazi lastiği | 9,8 / 15,1 |

Ekonomik sınıf bilerek **tezgâhın eskiden o fiyata yaptığı parçanın kendisi**:
hiçbir şey pahalanmadı, sadece artık daha iyisini alma seçeneği var. Tezgâhta
malzeme panelinin altında üç düğme var (Eko / Std / Per) ve seçilen sınıf
malzeme sayılarını yerinde çarpıyor — düğmeye bastığında panelde yazan sayılar
değişiyor, yani neye ne ödediğini görüyorsun.

Aşınma tarafı tek bir yerde hissediliyor: `CarParts.wear()`. Yukarıdaki bütün
kurallar aşınmayı bu metoda veriyor, dolayısıyla ucuz parça yaptığı her işte
daha hızlı bitiyor ve o kuralların hiçbirinin sınıfı bilmesi gerekmiyor.

Nerede görünüyor:

- **Eşya ipucunda**, standart parçada bile — karşılaştıramadığın üç sınıf, tek
  sınıf kadar işe yarar.
- **Servis ekranının** sağ panelinde, takılı parçanın durumunun altında. "Bu
  neden yine bitti" sorusunun yarısı orada.
- **Arabanın kendisinde**: 24 parçanın sınıfı iki bit ile tek bir `long`'a
  paketli (24 × 2 = 48 bit; eski kayıtlardaki `int` aynen okunur). Araç eşyasında bu sayı yazılıysa
  araç yere o sınıflarla konur.

Sınıf iki kuralı da değiştirdi:

- **Sağlam parça da yükseltilebiliyor.** "Bu zaten yeni" reddi artık yalnızca
  gelen parça *daha iyi değilse* geçerli. Olmasa, sağlam arabaya iyi şanzıman
  takmanın tek yolu standart olanı önce bitirmek olurdu.
- **Servis ekranı sınıfa göre seçiyor.** Envanterdeki en iyi yedek artık önce
  sınıfa, sonra duruma bakıyor: biraz yol yapmış performans parçası, kutusundan
  çıkmamış ucuz parçadan iyidir — ucuz olan sen daha çıkmadan yine bitecek.

Lift de buna uyuyor: bir arabayı ucuz lastiklerle kurduysan **ucuz lastiklerle**
yola çıkıyor. `consume()` ızgaradan aldığı parçaların en kötü sınıfını geri
bildiriyor (üç iyi bir ucuz lastik takılı arabanın bir ucuz lastiği var), lift
de bunu arabanın sınıf alanına basıyor.

### Yenileme: tamir mi, yenisi mi

Yorgun parçanın ikinci bir çıkışı var. **Araç Tezgâhı penceresinde** her parça için bir
*yenileme* tarifi duruyor: yorgun parçanın kendisi + yenisinin **yarı
malzemesi** → aynı parça **%60**'ta geri.

Üç kural:

- **%60 bilerek yeniden eksik.** Yenileme, bir daha hiç parça almamanın yolu
  değil; yorgun parçadan ucuza kurtulmanın yolu. Yenilemelerle idare edilen
  araba, %60'ta bir araba.
- **Zaten %60'ın üstündeki parça yenilenemiyor.** `countWornInput` yalnızca
  eşiğin altındakileri sayıyor; sağlam bir parçayı yenilemeye vermek, malzeme
  ödeyip onu kötüleştirmek olurdu.
- **Sınıf değişmiyor.** Yenilenen ucuz şanzıman hâlâ ucuz şanzıman — yenileme
  ona zaman kazandırıyor, karakter değiştirmiyor. Sınıf sisteminin yarattığı
  asıl karar bu: *bu parçayı yamayayım mı, yoksa iyisini mi alayım?*

Yenilemenin ek malzemeleri elle yazılmıyor; tezgâhın o parça için zaten var olan
tarifinden **yarıya bölünerek** türetiliyor (`VehicleRecipe.refurbish`), yani
tarif değişirse yenileme de kendiliğinden onunla değişiyor.

Yenileme tarifleri tezgâh listesinin sonunda duruyor ve düğme seçili tarife göre
"Build" ile "Refurbish" arasında geçiyor. (Bir dönem lifte ait ayrı bir penceredeydi;
liftin işi arabayı kaldırmak, pencere kaldırıldı.)

### Fren aşınması sunucuda ölçülüyor

Fren tuşu yalnızca sürücünün istemcisinde var. Bu yüzden frenler, sunucunun
arabanın **gerçekten kaybettiği hızdan** ücretlendiriliyor: `wearBrakes` iki tik
arasındaki hız farkını alıyor. Araba hâlâ yuvarlanıyorsa bu frendir; sıfıra
düştüyse bu çarpmadır ve frene yazılmıyor.

### Sıcaklık

Sıcaklık, yükün ve radyatörün söylediği yere doğru gidiyor:

```
hedef = min(1, (0.25 + 0.40 × yük) / soğutma)
```

Sağlam radyatörde soğutma 1, yani tam gazda bile hedef 0.65 — kaynama eşiği
0.85'in altında. Bitmiş radyatörde soğutma 0.55 → hedef 1.18, yani sürekli tam
gaz kaynatıyor. Radyatör yoksa 0.15 → anında kaynıyor. Kaynayan motor azami
hızın **%55**'ini veriyor.

### 3B servis: parçayı menüde değil, arabanın üstünde değiştirmek

Lifte kaldırılmış bir arabanın yanına geldiğinde, **o an elinin değdiği her
parça arabanın üzerinde kendi yerinde işaretleniyor**: radyatör burunda, şanzıman
tabanın altında, balatalar ön tekerleğin içinde. Her işaretin üstünde adı ve
durumu havada duruyor, nişan aldığın parça beyaz yanıyor, **sağ tık** onu söküyor
ya da yerine yenisini takıyor. Servis penceresi duruyor — arabanın tamamını tek
bakışta okumak için hâlâ en iyi yer — ama anahtar işi artık arabanın üstünde
yapılıyor.

Yalnızca **erişilebilir** parçalar işaretleniyor; bu da söküm sırasının gözle
görünür hâli. Motor; hava filtresi, bobinler ve bujiler sökülene kadar nişan alınacak bir
şey değil, çünkü orada henüz bir işaret yok. Bir parçayı söktüğünde onun boş
yuvası kırmızı işaretle duruyor (yerine takabilmen için) ve altındaki parçanın
işareti beliriyor.

| İşaret | Anlamı |
|--------|--------|
| Açık gri çerçeve, yeşil yazı | Takılı ve sağlam |
| Sarı / kırmızı yazı | Takılı ama yıpranmış |
| Kırmızı çerçeve, "yok" | Yuva boş, elindeki yedeği takabilirsin |
| Kalın beyaz çerçeve + yandaki kutu | Nişan aldığın parça — sağ tık buna işliyor |

**Görünüş Create modundan alındı**, çünkü bu modun yanında duracağı mod o.
Renkler ve ölçüler Create'in kendi kaynağından: işaretler dolgu değil çerçeve
(Create'in "value box"ı gibi), etiketler arkasında kutu olmadan koyu konturlu
açık yazı (`0xEDEDED` üstüne `0x333333`), nişan alınan çerçeve yerine snap
etmek yerine üstüne oturuyor (Create'in "chasing outline"ı). Nişan aldığın
parça için imlecin 20 piksel yanında **mühendis gözlüğü ipucu kutusu** açılıyor:
başında parçanın kendisi, Create altını (`0xF1DD79`) başlık, altında durum,
sınıf ve tıklamanın ne yapacağı — 24 tikte son 8 pikseli kayarak yerine geliyor.

**Nişan alma işaretlerin kendisine bakıyor.** Arabanın çarpışma kutusu ortasında
duran ~2 bloklık bir kare; 5 blokluk bir arabanın burnu, ön tekerlekleri ve
bagajı onun dışında kalıyor. Bu yüzden işaretler oyunun imlecinden bağımsız,
gözden ilk katı bloğa kadar uzanan ışınla seçiliyor; tıklama da araca, lifte,
zemine ya da boşluğa düşse yakalanıyor (`UseEntity/UseBlock/UseItemCallback`).

**Sökmek ve takmak ayrı tıklamalar.** Takılı bir parçaya boş elle (ya da başka
bir şeyle) tıklamak onu söküyor; sökülen parça envanterine gidiyor ama **çalıştığın
ele değil** — boş ele düşseydi bir sonraki tık onu geri takar, ondan sonraki yine
sökerdi. Boş yuvaya ancak **yedeği elinde tutarak** tıklarsan takılıyor; dolu
yuvaya yedekle tıklamak değiş tokuş, eskisi cebine gidiyor. Yaratıcı modda da
boş yuva artık kendiliğinden dolmuyor.

**Sökülen parça modelden de kalkıyor.** Lastikler sökülünce tekerlek yerine
çıplak göbek görünüyor; diskler de sökülünce göbek de gidiyor.

**Her aracın kendi parça haritası var**
([`PartLayout`](https://github.com/Trossty/overthought-vehicles/blob/main/src/main/java/me/trossty/car/entity/PartLayout.java)). Kutular
araç tanımından hesaplanıyor: lastik kutusu aracın kendi ön tekerleğinde,
balata/disk/amortisör onun iç tarafında, motor bölmesi ön aks ile burun
arasında ve kaput yüksekliğine göre, şanzıman/debriyaj/şaft iki aks arasında
tabanın altında, egzoz kendi kuyruğunda. Motosikletin ayrı bir haritası var
(motor tekerlerin arasında). Koltuğu ön aksın üstünde olan araçta (Atego gibi
kabini öne çıkık kamyon) motor bölmesi kabin tabanının altında, iki ön tekerin
frenleri arasında: motor aksın arkasında boylamasına, bujiler üstünde, akü ve
hava filtresi arkasında, enjektör ve bobinler yanlarında, önde devirdaim
pompası, termostat ve tamponun arkasında radyatör; direksiyon kutusu aksın
önünde. Corolla ile Atego'nun motoru aynı yerde değil; bunu, "hiçbir kutu
başka kutunun içine gömülü değil, hepsi aracın üstünde" kuralını ve motor
bölmesinden hiçbir parçanın bir koltuğun içinde olmadığını
`partBoxesFitEachVehicle` testi her araç için kontrol ediyor.

**Plakalar dünyaya yazılıyor.** İsimler aracın kendi çiziminde, kameraya dönük
yazı olarak çiziliyor (`submitText`, `SEE_THROUGH`), yani kamera sallansa da
görüş açısı değişse de parçanın üstünde sabit duruyor ve kaportanın arkasında
kalmıyor. Sağlam takılı parçalara plaka yazılmıyor — yeşil çerçeve yeterli —
yalnızca yıpranmış ve eksik olanlar yazılıyor; nişan aldığın parçanınki de
imlecin yanındaki kutuya geçiyor. Birbirine yarım genişliklerinden yakın plakalar
**aracın üstündeki konumlarına göre** üst üste diziliyor, ekrana göre değil;
bu yüzden etrafında yürürken yer değiştirmiyorlar.

**Aracın kendisine dair üç satır tavanın üstünde:** gövde ve sürüş değerleri
ön yarının, yakıt arka yarının üstünde. Liftte olmasa da araca baktığında
görünüyorlar; sürerken görünmüyorlar.

| Nerede | Ne yazıyor | Ne zaman |
|--------|-----------|----------|
| Tavan, ön | `Gövde · %74`, en yüksek hız / çekiş / tüketim | Arabaya baktığında |
| Tavan, arka | `Yakıt · %31` ya da aşırı ısınma uyarısı | Arabaya baktığında |
| Parça noktaları | Eksik ya da yıpranmış parçanın adı ve durumu | Araba liftte kalkıkken |

> **Tuzak — `/tp ... facing` ayaklardan nişan alıyor.** İstemci testinde kamerayı
> bir parçaya çevirirken bu bir metre altından nişan almaya yol açıyor; gözden
> hesaplanmış bir hedef noktası vermek gerekiyor. Bir de oyuncu 20 tik beklerken
> nişandan kayıyor, bu yüzden çekimden hemen önce yeniden nişan alınıyor.

### Tezgâh pencereyle çalışıyor, liftin penceresi yok

Bir dönem tezgâhın ve boş liftin üstünde 3B düğmeler vardı; kaldırıldı. Tezgâha
sağ tıklayınca penceresi açılıyor; liftin penceresi yok.

Listede uzun araç adları kesilmiyor: sığmayan ad 0.7'ye kadar küçültülüyor,
ancak bu da yetmezse sonu kırpılıyor.

### Create ile uyum

Mod NeoForge 1.21.1'e taşındı, yani Create ile aynı oyuna yüklenebiliyor.
Create'e karşı oyun içinde henüz denenmedi; bağlantı NeoForge'un ortak
kapılarından (capability) geçiyor, Create'in boruları da tam bunu soruyor:

- **Benzin artık gerçek bir akışkan** (`overthought_vehicles:petrol`). Dünyaya dökülmüyor, kovası
  yok, akmıyor — Create'in kendi çayı ve iksirleri gibi yalnızca depolarda
  tutulup sayılıyor.
- **Yakıt deposu bir akışkan deposu olarak görünüyor** (NeoForge
  `Capabilities.FluidHandler.BLOCK`). Create'in boruları ve pompaları yanındaki bloğa
  tam olarak bunu soruyor; cevap veren depo, iki mod birbirini hiç duymadan
  tesisata bağlanıyor. Bu, deponun aynı sayısına açılan ikinci bir kapı — modun
  kendi borusu, pompası ve rafinerisi eskisi gibi çalışıyor.
- **Ölçü:** 1 birim benzin = 1 mB. Araba deposu 1 kova, yakıt deposu 16 kova.
- **Deneme aktarımı iz bırakmıyor.** Öbür modlar önce `SIMULATE` ile sorar;
  depo o zaman hiçbir şeyi değiştirmeden yalnızca ne kadar alacağını söyler.

Bu kapı artık istasyonun her yerinde var (`fluid/PetrolSlot`):

| Blok | Başka modun borusu ne yapabilir |
|------|------|
| Yakıt deposu | benzin koyar, alır |
| Yakıt borusu, valf | benzin koyar, alır — başka modun borusu bu modun borusunun yerine geçebilir |
| Pompa (iki yarısı da) | benzin koyar |
| Pumpjack (her parçası) | ham petrol alır |
| Rafineri (her parçası) | ham petrol koyar; ham benzin / ham dizel / biyoyakıt alır |
| Hidrojenle arıtıcı | ham benzin / ham dizel koyar; benzin / dizel alır |
| Biyoyakıt ve dizel jeneratörü | kendi yakıtını koyar |

Ters yön de çalışıyor (`fluid/ForeignFluids`): bu modun borusu yanındaki
**herhangi bir** NeoForge sıvı deposuna — başka modun borusu, tankı, makinesi —
kol uzatıyor ve ona karşı yerli depo gibi yarı dolu oturuyor; valf de tek yönlü
olarak oraya basıyor ya da oradan çekiyor.

### Parçaların nereden geldiği

Lift tarifi değişmedi: bir araba gövde, motor, şanzıman, 4 süspansiyon ve 4
lastikten çıkıyor ve **içindeki 24 parçanın hepsi yeni** oluyor. Geri kalan 20
parça ayrı ayrı tezgâhta yapılıyor ve yalnızca **bakım** için gerekiyor — teşhis
seni tezgâha tek bir şey için gönderiyor. Atölye döngüsünün tamamı bu.

Tezgâh listesi 21 tarife çıktığı için kaydırılabilir bir ızgaraya dönüştü (4
sütun, 3 satır, tekerlekle kayıyor); eskiden tek sütundu ve 8. tariften sonra
envanterin üstüne taşıyordu.

> **Izgara kataloğu malzeme gözlerinin üstüne oturmuş.** Malzeme ızgarası
> 44, 18'de 3×3 duruyordu — yani katalog ızgaraya dönüştüğü andan beri tam
> onun altında. Gözler duruyordu ve çalışıyordu, ama hiçbir şey çizilmiyordu
> ve oraya yapılan tıklama malzeme koymak yerine tarif seçiyordu; tezgâhı
> doldurmanın tek yolu shift-tıklamaktı. Hiçbir test bunu yakalayamazdı,
> **istemci testinin ekran görüntüsü yakaladı**. Artık kataloğun altında, tek
> sıra dokuz göz; pencere de o kadar uzadı (166 → 190).

### Çalışmayan yaklaşımlar

- **Aşınmanın 0'a inmesi.** Sökülmüş parçayla bitmiş parça ayırt edilemez
  oluyordu. Aşınma artık 1'de duruyor, 0 yalnızca "takılı değil" demek.
- **"Yolu kapatan parça" olarak en içtekini söylemek.** `blockedBy()` zinciri
  dıştan içe sıralıyor; döngü son eşleşeni tutunca oyun "bujileri sök" diyordu,
  oysa üstünde hâlâ hava filtresi vardı. İlk eşleşende dönüyor artık.
- **Aşınmanın tamamını `isEngineRunning()` içine koymak.** İtilen arabanın
  lastikleri aşınmıyordu. Dönen her şey döndüğü için aşınıyor artık; yalnızca
  motor bölümü motorun çalışmasına bağlı.

### Ayarlar

| Yer | Sabit | Etkisi |
|-----|-------|--------|
| `CarPart` | `wearPerTick` | Parçanın tam gazdaki aşınma hızı |
| `CarPart` | `count` | Bir takımın kaç eşya ettiği |
| `CarPart` | `parentKey` | Üstünde hangi parçanın durduğu |
| `CarPart` | `essential` | Yokken araba gidiyor mu |
| `CarPart` | `WORN_OUT` | Aşınmanın durduğu taban |
| `CarPart.Quality` | `costFactor` | Sınıfın malzeme çarpanı |
| `CarPart.Quality` | `wearFactor` | Sınıfın aşınma çarpanı |
| `CarPart.Quality` | `DEFAULT` | Sınıfı yazılmamış parçanın sayıldığı sınıf |
| `CarEntity` | `WORN_ENGINE_SPEED` | Bitmiş motorda kalan azami hız |
| `CarEntity` | `WORN_PLUGS_THROTTLE` | Bitmiş bujide kalan gaz tepkisi |
| `CarParts` | `MISFIRE_CHANCE` | Bitmiş bujide tik başına tekleme olasılığı |
| `CarParts` | `WORN_OIL_WEAR` | Kirli yağın aşınma çarpanı |
| `CarEntity` | `WORN_RADIATOR_COOLING` | Bitmiş radyatörde kalan soğutma |
| `CarEntity` | `OVERHEAT_AT` | Kaynama eşiği |
| `CarEntity` | `OVERHEATING_POWER` | Kaynarken kalan güç |
| `CarParts` | `BATTERY_DRAIN` | Şarj gelmezken akünün boşalma hızı |
| `CarEntity` | `FLAT_BATTERY` | Akünün "bitik" sayıldığı eşik |
| `CarParts` | `PADS_EAT_DISCS` | Bitmiş balatanın diski yeme katsayısı |
| `CarEntity` | `MISSING_PUMP_COOLING` | Devirdaim pompası yokken kalan soğutma |
| `CarEntity` | `OPEN_THERMOSTAT_TEMP`, `SHUT_THERMOSTAT_HEAT` | Açık takılı termostatın sıcaklık çarpanı, kapalı takılının eklediği ısı |
| `CarEntity` | `OPEN_THERMOSTAT_THIRST`, `WORN_INJECTOR_THIRST` | Soğuk motorun ve takılan enjektörün fazla yakıtı |
| `CarEntity` | `WORN_PUMP_SPEED`, `CALIPER_DRAG_SPEED` | Yorgun yakıt pompasında kalan son hız, sıkışan kaliperin aldığı |
| `CarEntity` | `MISSING_CALIPER_BRAKE`, `MISSING_JOINTS_STEER` | Kaliper yokken fren, rotil yokken direksiyon |
| `CarParts` | `WORN_PUMP_FEED` | Bitmiş yakıt pompasının yetiştirdiği gaz |
| `CarParts` | `WANDER` | Bitmiş rotilin aracı gezdirme payı (derece) |
| `Upkeep` | `PUMP_WEEP_LOSS` | Salmastrası giden devirdaimin antifriz kaybı çarpanı |
| `CarEntity` | `WORN_TYRE_GRIP` | Kel lastikte kalan tutuş |
| `BodyDamage` | `WORN_SPRING_HARSHNESS` | Bitmiş süspansiyonun hasar çarpanı |
| `BodyDamage` | `SUSPENSION_WEAR_PER_DAMAGE` | Yönsüz hasarda (düşme) dört köşenin süspansiyon aşınması |
| `CarEntity` | `LOW_FUEL_FRACTION`, `STARVING_FRACTION` | Çanın çaldığı ve motorun öksürmeye başladığı yakıt oranı |
| `CarEntity` | `COAST_MARGIN`, `CLIMB_LOAD`, `TOWING_THIRST` | Ayak gazdan çekildi sayılan yavaşlama, yokuş yükü, römork çarpanı |
| `CarEntity`, `BodyDamage` | `LEAK_PER_TICK`, `PUNCTURE_MIN_DAMAGE`, `PUNCTURE_SPREAD` | Delik deponun sızıntısı ve delinme olasılığı |
| `JerryCans` | `CAPACITY`, `POUR`, `LITRES_PER_UNIT` | Bidonun birimi, bir dökümü, birimin litresi |
| `CarEntity` | `CAN_FLOW`, `NOZZLE_FLOW`, `FILLER_RADIUS` | Bidonun ve tabancanın tik başına akışı, kapağa nişan toleransı |
| `FuelPumpBlockEntity` | `HOSE_LENGTH` | Hortumun pompadan ele uzanabildiği mesafe |

## Motorlar, yakıtlar, lastikler ve modifiye

Bir arabanın *ne tür* bir araba olduğu artık parçalarından gelir. Üç parça
türlere ayrılır (motor, lastik, hava filtresi), bir de motora cıvatalanan turbo
vardır. Hepsi `CarSetup` içinde tek bir sayıya paketlenir; parçanın türü eşyada
`overthought_vehicles:part_variant`, araç eşyasında `overthought_vehicles:setup` bileşeninde taşınır. Türsüz
bir parça düz olandır — eski kayıtlardaki her araba benzinli sıralı 4, asfalt
lastiği, kâğıt filtredir.

### Motorlar

| Motor | Azami hız | Çekiş | Tüketim | Isı | Tezgâhta metal |
|---|---|---|---|---|---|
| Sıralı 4 | ×1.00 | ×1.00 | ×1.00 | ×1.00 | ×1 |
| Sıralı 6 | ×1.12 | ×1.10 | ×1.25 | ×1.08 | ×2 |
| V6 | ×1.15 | ×1.18 | ×1.35 | ×1.12 | ×2 |
| V8 | ×1.30 | ×1.35 | ×1.70 | ×1.25 | ×3 |

Her biri **benzinli** ya da **dizel** yapılır (sekiz motor). Dizel: hız ×0.92,
çekiş ×1.15, tüketim ×0.72 ve **buji istemez** — bujisiz çalışır, tekleme
yapmaz, buji aşındırmaz. Tarifte kızıltaş bloğu yerine kömür bloğu ve 2 demir
fazlası gider.

### Yakıt

Üç yakıt var: **98 Kurşunsuz Benzin**, **Dizel** ve **Biyoyakıt**. Benzin ve
dizel petrolden gelir ve arıtıcıdan geçer (yukarıdaki üretim hattı); biyoyakıt
organik maddeden, doğrudan rafineriden çıkar. Bidon içindekini hatırlar
(dizel bidonu sarı, biyoyakıt bidonu yeşil; ipucunda yazar).

- **Biyoyakıt her motorda yanar** — benzinli de dizel de — ama **%40 daha çok**
  yakılır: aynı depo daha kısa sürer. Hız ve çekiş biraz düşer (%3 / %4).
  Petrol bulunmayan bir dünyada araba yine yürür, sadece daha sık durur.

- Depo da tek yakıt tutar: boş depoya her şey girer, doluya yalnızca aynısı.
- Depodaki yakıt motorun yaktığı değilse araba **çalışmaz** ve sürücüye söyler.
  **Boş bir bidonla** arabaya tıklamak yanlış yakıtı bidon bidon geri çeker.
- İstasyon altyapısı (boru, tank, pompa) **yalnızca benzin** taşır; dizel
  arıtıcıdan, biyoyakıt rafineriden bidonla çıkar. Dizel bidonu istasyonda geri çevrilir. Tanker
  ise dizeli de taşır: dizel bidonu varile boşalır.

### Turbo ve açık hava filtresi

- **Turbo** ayrı bir eşyadır, yuva değil: liftteki arabaya, motor takılıyken
  sağ tıklanır. Hız ×1.12, çekiş ×1.25, tüketim ×1.20, ısı ×1.20, motor
  aşınması ×1.30. Motor sökülünce turbo da onunla birlikte ele gelir.
- **Açık hava filtresi** hava filtresinin bir türüdür: hız ×1.04, çekiş ×1.06,
  tüketim ×1.05; kendisi iki kat hızlı tıkanır, motoru ×1.15 yıpratır.

Farklı türde bir parça, sağlam olanın üstüne de takılır (aynı tür ve aynı
kalite sağlam parçanın üstüne takılmaz — yanlış tık motor yakmasın diye).

### Lastikler ve zemin

Arabanın altındaki blok zemini belirler: kar/buz → **kar**; toprak, kum, çakıl,
kil, tarla, patika → **toprak**; gerisi **asfalt**. Yola serilmiş kar katmanı
da kardır.

| Lastik | Asfalt | Toprak | Kar | Aşınma |
|---|---|---|---|---|
| Asfalt | 1.00 | 0.75 | 0.55 | ×1.0 |
| Toprak | 0.88 | 1.00 | 0.75 | ×1.1 |
| Kar | 0.85 | 0.85 | 1.00 | ×1.2 |
| Spor | 1.15 | 0.60 | 0.40 | ×1.5 |

Tutuş frenleri ve direksiyonu doğrudan çarpar. Çekişi en çok 1'e kadar çarpar
(yapışkan lastik güç eklemez), azami hızı da `0.7 + 0.3 × tutuş` ile: patinaj
yapan teker motorun verebileceği hıza çıkamaz.

### Yolcular

Arabada iki koltuk var: ilk binen sürer, ikinci oyuncu sağ tıklayıp yanına
oturur. **Kamyonet** kasasında iki kişi daha taşır (dört kişi). Sürücüden
sonraki her yolcu çekişi ×0.95 düşürür.

## Hasar ve tamir

Arabanın 20 puanlık bir durumu var ve bu durum eşyaya da yazılıyor — hırpalanmış
bir arabayı toplayıp başka yere kurduğunda hırpalanmış hâlde kuruluyor. Eşyanın
ipucu balonunda `Durum: %74` gibi bir satır çıkıyor, %35'in altında kırmızı.

| Olay | Hasar |
|------|-------|
| Çarpışma | `(engelin yuttuğu yol − 0.15) × 18` |
| Düşme | 3 bloktan sonrası için blok başına 1.5 |
| Patlama, yangın, öfkeli yaratıklar | vanilla hasar değeri kadar |
| Oyuncunun vurması | hasar değil — arabayı toplar |

Tamir bir [araç lifti](#araç-lifti) istiyor: demir külçe yolda işe yaramıyor.

| Çarpma | Hasar |
|--------|-------|
| Tam gazla kafa kafaya | ~8.5 puan |
| Yarım gazla kafa kafaya | ~2.9 puan |
| Tam gazla 45° sıyırma | ~0.5 puan |
| Tam gazla 30° sıyırma | yok |
| 10 bloktan düşme | 10.5 puan |

Yani tam gazla üç kere duvara girmek arabayı pert ediyor. Çarpmada araba yerinde
duruyor, bir de yarım saniye (10 tik) hasar muafiyeti var — aksi hâlde gaza
basılı tutan bir oyuncu aynı duvardan her tikte fatura yerdi.

**Çarpışma, arabayı o an simüle eden tarafta yakalanıyor.** Biri sürerken fizik
o oyuncunun istemcisinde işliyor ve sunucuya yalnızca sonuçtaki konum geliyor;
yani çarpmayı yalnızca o istemci görüyor. Dolayısıyla çarpışmayı istemci
yakalayıp `overthought_vehicles:crash` paketiyle durumu tutan sunucuya bildiriyor. Kimse
sürmüyorsa (yamaçtan kendi kendine yuvarlanan araba) simüle eden taraf sunucunun
kendisi oluyor ve hasarı doğrudan uyguluyor. Şiddet değeri istemciden geldiği
için sunucu onu `MAX_HEALTH` ile sınırlıyor ve yalnızca arabanın kendi
sürücüsünden kabul ediyor — en kötü hâlde bir oyuncu bindiği arabayı pert eder,
ki duvara girerek de yapabileceği bir şey.

Şiddeti `horizontalCollision` ile birlikte **engelin yuttuğu yol** veriyor:
`move()`'dan istenen yatay mesafeyle gerçekten katedilen mesafe arasındaki fark.
Bu, çarpmayı kendiliğinden derecelendiriyor — kafa kafaya çarpışma her şeyi
yutuyor, duvar boyunca sıyırma neredeyse hiçbir şey.

> **Not — çalışmayan yaklaşım.** İlk hâli sunucuda bir tikte kaybolan hızdan
> çarpışma çıkarıyordu. Bu çalışmıyor: araç konum paketleri sunucu tikiyle
> birebir hizalı gelmiyor, bir tike hiç paket düşmediğinde ölçüm sıfır çıkıyor
> ve dümdüz boş yolda giden araba pert oluyordu. Çarpışma bayrağı gerçek
> sinyal; konum farkı değil.

Hırpalanan araba:

- **Yavaşlıyor.** Üst hız durumla birlikte düşüyor, boş durumda `MAX_SPEED`'in
  yarısına kadar — ama oraya varmadan dağılıyor. %35'te ~8 blok/sn.
- **Tütüyor.** %35'in altında en çok ezilen tarafın üstünden duman çıkıyor
  (kafa kafaya sonrası kaputtan, geri geri vurunca bagajdan), %15'in altında
  duman kalınlaşıyor.
- **Uyarı veriyor.** Hızölçerdeki anahtar ikonu kırmızı yanıyor.

Durum sıfıra inince araba **dağılıyor**: örs kırılma sesi, bir bulut duman ve
yerde 2 demir külçe. Araba eşyası geri gelmiyor — yani arabayı pert etmek bir
bedele mâl oluyor. Elle toplamak ise arabayı ezikleriyle birlikte sapasağlam
geri veriyor.

**Tamir:** elinde demir külçeyle arabaya sağ tıkla, külçe başına 5 puan. Boş
durumdan tama dört külçe gidiyor. Araba sapasağlamsa tıklama normal biniş
davranışına düşüyor, külçe boşa harcanmıyor.

### Nereden çarptığın önemli

Gövde tek bir sayı değil, dört taraf: **ön, arka, sol, sağ**
([`BodyZone`](https://github.com/Trossty/overthought-vehicles/blob/main/src/main/java/me/trossty/car/entity/BodyZone.java)). Her çarpma
tek bir tarafa iniyor ve o tarafın arkasındaki parçaları yoruyor:

| Taraf | Arkasında yorulan |
|-------|-------------------|
| Ön | **radyatör**, ön amortisörler; direksiyon ayarı kayar. Depo hiç delinmez (arada motor var). |
| Arka | **egzoz**, arka amortisörler; depo delinebilir. Arka tekerler dönmediği için ayar bozulmaz. |
| Sol / Sağ | o taraftaki **lastikler** ve amortisörler; araba vurulan tarafa çeker. Depoya yarı olasılıkla ulaşır. |

- **Tarafı ne belirliyor?** Sürerken çarptığın yön. Vurulunca vuruşun geldiği
  yer: yumrukta oyuncu, okta ok, patlamada patlamanın merkezi. Bir nokta ön tekerin yanındaysa ön değil yan
  sayılıyor: araba eninin iki katı uzunluğunda kabul ediliyor
  (`LENGTH_TO_WIDTH`). Düşme gibi yönü olmayan hasar dört tarafa birden iniyor,
  yani pert olma süresi eskisiyle aynı.
- **Pert olmak için bir tarafın bitmesi yetiyor.** Önü 3'e düşmüş arabaya
  arkadan 4 vurmak bir şey yapmaz; önden 4 vurmak dağıtır. Servis etiketi ve
  Jade satırı en kötü tarafı adıyla yazıyor ("Gövde · %15 (ön)").
- **Çekiç durduğun tarafa iniyor.** Külçeyle tıklayınca önce yanında
  durduğun taraf, o sağlamsa en kötü taraf düzeltiliyor; aksiyon çubuğu hangi
  tarafın kaç olduğunu söylüyor.
- **OBD tarafı söylüyor.** %35'in altındaki her taraf ayrı kod: B1001 ön,
  B1002 arka, B1003 sol yan, B1004 sağ yan.
- Eski kayıtlardaki tek `Health` değeri yüklenirken dört tarafa birden
  yazılıyor; yeni kayıt `Body` dizisi.

### Ayarlar

| Yer | Sabit | Etkisi |
|-----|-------|--------|
| `CarEntity` | `MAX_HEALTH` | Durum puanı |
| `BodyDamage` | `MIN_CRASH_SPEED` | Çarpışma sayılması için engelin yutması gereken yol |
| `BodyDamage` | `CRASH_COOLDOWN` | Çarpma sonrası hasar muafiyeti (tik) |
| `BodyDamage` | `CRASH_DAMAGE_PER_SPEED` | Çarpışmanın sertliği |
| `CarEntity` | `SAFE_FALL_BLOCKS` | Hasarsız düşme yüksekliği |
| `CarEntity` | `WRECKED_SPEED_FACTOR` | Boş durumdaki üst hız çarpanı |
| `BodyDamage` | `REPAIR_PER_INGOT` | Bir külçenin tamir ettiği puan |
| `BodyZone` | `LENGTH_TO_WIDTH` | Bir noktanın uca mı yana mı sayılacağını belirleyen boy/en oranı |
| `BodyDamage` | `STRUCK_SPRING_WEAR` | Vurulan taraftaki amortisörlerin hasar başına aşınması |
| `BodyDamage` | `RADIATOR_PER_DAMAGE` | Önden çarpmada radyatörün hasar başına aşınması |
| `BodyDamage` | `EXHAUST_PER_DAMAGE` | Arkadan çarpmada egzozun hasar başına aşınması |
| `BodyDamage` | `KERBED_TYRE_WEAR` | Yandan çarpmada o taraftaki lastiklerin aşınması |
| `BodyDamage` | `SIDE_TANK_EXPOSURE` | Yandan çarpmanın depoya ulaşma payı (arkadan 1, önden 0) |
| `BodyDamage` | `WRECK_SCRAP` | Dağılan arabadan düşen hurda |
