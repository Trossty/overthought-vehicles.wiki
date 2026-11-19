# Yakıt ve üretim hattı

> Geliştirici notları (Türkçe). Oyuncu rehberi: [Home](Home) · Tüm notlar: [Developer Notes](Developer-Notes)

## Yakıt

Araç dolu depoyla doğuyor (montajdan çıkan araç dolu geliyor). Her aracın
deposu kendi tanımında, gerçeğindeki gibi litre olarak yazıyor (`"tank": 50`);
yazmayan araç 50 L alıyor. İçeride 1 birim = 0,5 L, yani 50 L'lik aile
arabasının deposu eskisi gibi 100 birim, bir kova benzin, bir dolu bidon.

| Araç | Depo | Menzil (dolu depo, azami hızın %60'ı) |
|------|------|--------------------------------------|
| Sedan | 50 L | 6.3 kb |
| Klasik Sedan | 50 L | 5.6 kb |
| Arazi Aracı | 66 L | 4.1 kb |
| Spor Araba | 61 L | 2.9 kb |
| Kamyonet | 80 L | 9.4 kb |
| Tanker Kamyon | 200 L | 10.0 kb |
| Skuter | 8 L | 2.0 kb |
| Spor Motosiklet | 18 L | 2.8 kb |

Tüketim oranları (`fuel_use`) gerçek araçların 100 km'de yaktığına göre
ayarlı: Vespa ~2.8, Corolla ~6, Mustang ~16, Atego ~15 L/100 km karşılığı.
Menzil eşyanın ipucunda da yazıyor ("Depo 50 L · menzil yaklaşık 6.3 km").

Corolla'nın dayanma süreleri:

| Durum | Dayanma süresi |
|-------|----------------|
| Tam gaz | ~9 dakika |
| Rölantide (motor açık, duruyor) | ~65 dakika |
| Park hâlinde (kimse yok) | sonsuz — boş araba yakmaz |

### Ne kadar yaktığı

Gaz pedalı yalnızca sürücünün istemcisinde var, depo ise sunucuda; sunucu ne
istendiğini aracın kendisinden okuyor:

- **Hız** — eskisi gibi: ne kadar hızlıysa o kadar.
- **Ayak gazdan çekilince** — yavaşlayan araç (fren, boşta kayma) yalnızca
  rölanti yakıyor. Test: gazdayken 0.0089, bırakınca 0.0013 birim/tick.
- **Yokuş** — tırmanış yükü artırıyor (yumuşatılmış; bir basamak bir anlık
  sıçrama sayılmıyor). 1/4 eğimde tam hız ~1.5 kat.
- **Yük** — römork takılıysa ×1.3; kamyonetin kasası dolduğunca ×1.3'e kadar;
  tankerin varili dolduğunca ×1.3'e kadar.

### Gösterge, uyarı, öksürme

- Yakıt saatinin göbeğinin altında **menzil** yazıyor ("6.4 km", "680 m").
  Durunca azami hızın %60'ıyla gidiyormuş gibi hesaplıyor, yani "burada ne
  kadar oturabilirim" değil "nereye kadar giderim" sorusunun cevabı. Gaz
  dalgalanmasında yumuşak kayıyor, depo dolunca ya da delinince anında
  değişiyor.
- Yakıt %10'un altına inince bir kere **çan** çalıyor ve aksiyon çubuğunda
  "Yakıt azaldı — yaklaşık 690 m menzil kaldı" çıkıyor; pompa ikonu ve
  menzil turuncuya dönüyor. %15'in üstüne dolunca uyarı yeniden kuruluyor.
- %4'ün altında pompa hava emiyor: motor arada bir **öksürüyor** — araç
  bir anlık hız kaybediyor (×0.75), egzozdan siyah duman çıkıyor, söner gibi
  bir ses geliyor.

Yakıt bitince gaz yanıt vermiyor ama araç yuvarlanmaya ve direksiyona uymaya
devam ediyor, yani yol kenarına çekebiliyorsun. Motor sesi de susuyor.

### Delinen depo

Sert bir çarpışma (en az 4 hasar) depoyu delebiliyor: 4'te ~%10, 9'da %60
(tavan). Bu arkadan çarpmanın olasılığı; yandan yarısı, önden hiç (arada motor
var). Delik depo sürücü olsun olmasın **sızdırıyor**: tick başına 0.03 birim,
dolu bir Corolla deposu ~3 dakikada boşalıyor. Sol marşpiyelden, arka tekerin
önünden damla damla yakıt akıyor ve yerde ıslaklık bırakıyor; göstergede
menzilin yerine yanıp sönen kırmızı **SIZINTI** yazıyor, servis etiketinde
"Depo sızdırıyor" çıkıyor, sürücüye aksiyon çubuğunda söyleniyor.

Yaması Minecraft'ça: delik depoya **balçık topu** ya da **bal peteği** ile sağ
tıkla, biri harcanır, delik kapanır. Durum kayıtta korunuyor (`Leaking`).

### Benzin bidonu

Bidonun dayanıklılığı yakıt ölçeri, tersten ve artık **birim** cinsinden:
hasar 0 dolu (100 birim = 50 L), hasar 100 boş. İpucunda "98 Kurşunsuz · 37.5 /
50 L" yazıyor.

- **Doldurma (MrCrayfish usulü):** bidonu aracın **depo kapağına** tut ve sağ
  tıkı **basılı tut**. Tik başına 1 birim (saniyede 10 L) akıyor; bırakınca,
  başka yere bakınca, depo dolunca ya da bidon bitince duruyor. Artanı bidonda
  kalıyor. Arabanın başka bir yerine bidonla tıklamak artık bir şey dökmüyor,
  normal tık (binmek) oluyor.
- **Çekme:** **boş** bidonla kapağa basılı tutunca akış ters dönüyor, depodaki
  bidona çekiliyor. Yön tuşa basıldığı an belirleniyor; döküp boşalttığın bidon
  geri çekmeye başlamıyor. Yanlış yakıtı geri almanın ve yolda kalan bir araca
  yakıt taşımanın yolu bu. Bidon çektiği yakıtın türünü hatırlıyor.
- Pompa, yakıt deposu ve tanker bidonu bir seferde **sığdığı kadar** dolduruyor;
  dolu bidonu da sığdığı kadar alıyor (eskiden tamamını alıp fazlasını
  yutuyordu). Rafineri hâlâ döküm döküm dolduruyor, son dökümde bidona
  sığan kadarını veriyor. Jeneratör bir döküm yakıyor; son kalıntıyı kendi
  payı kadar süre yakıyor.

Bidon **tükenmiyor**: döküm `damage()` değil `setDamage()` çağırıyor, çünkü boş
bidon çöp değil, rafineriye geri götürülecek bir şey.

> Eski dünyalardaki bidonlar 0–4 hasarla kayıtlı; yeni ölçekte bunlar 96–100
> birim okunuyor, yani eski boş bidon neredeyse dolu görünür.

### Yakıt varili

MrCrayfish'in varili gibi tam blok boyunda, 14 piksel çapında sekizgen çelik
varil (`overthought_vehicles:fuel_drum`): iki yuvarlanmış çember, kenarın yarım piksel içine
gömülü kapak, üstünde dolum tıpası ve havalandırma, önünde sarı tehlike
etiketi. Konulduğu yöne döner, etiketi sana bakar.

- **Rengi içindeki sıvının rengi**: boşken çıplak çelik grisi, benzinle
  kehribar, dizelle koyu sarı, suyla mavi, lavla turuncu, sütle beyaz, ham
  petrolle siyah. Başka modların sıvıları da kendi dokularının rengini alır.
  Kapak, tıpa ve etiket boyanmaz. Elde/envanterdeki dolu varil de aynı renkte
  görünür.
- **8 kova** tek bir sıvı tutar: benzin, dizel, ham yakıt, su, lav, başka
  modların sıvıları. Tank hücreleri gibi komşularıyla birleşmez.
- **Bidon, kova, şişe** ile sağ tıklayıp dökersin ya da çekersin; tank ile
  aynı kod (`LiquidStores`). Başka sıvı dolu varile yakıt dökülmez. Boş el
  içindekini okur, karşılaştırıcı doluluğu okur.
- **Kırınca içindekiyle düşer**: sıvı eşyada `overthought_vehicles:stored_fluid` bileşeninde
  taşınır, geri koyunca varilde yine aynı sıvı vardır (shulker kutusu gibi).
- Transfer API'ye açık: borular ve başka modların boruları benzini çeker ya
  da doldurur.
- Tarif: üstte demir–kırmızı boya–demir, ortada demir–boş–demir, altta üç
  demir.

### Depo kapağı

MrCrayfish'teki gibi dolum tüm arabaya değil **kapağa** yapılıyor. Kapağın yeri
her araç dosyasına tek tek yazılmadı, gövdeden hesaplanıyor
(`CarEntity.fillerOffset`):

- **Araba, pikap:** sol arka çamurluk, arka tekerin hemen üstü ve arkası.
  Yükseklik tekerin üstünden 0.2 blok yukarıda; yan yüzey o noktadaki gövde
  kutularının en dışı. Corolla'da yerel (0.96, 1.01, −1.53).
- **Kamyon (tanker):** arka tekerlerin önündeki yan depo, aks hizasında.
- **Motosiklet:** depo üstü, sürücünün önünde.
- **Römork:** deposu olmadığı için kapağı da yok.

Nişan, AABB'ye değil kapağın kendisine bakıyor: bakış ışını kapaktan **0.5
blok** yakınından geçiyorsa ve erişim mesafesindeyse kapak "görülüyor". Araba
dönük olsa da kutusu eksene hizalı kaldığı için hit noktasına güvenmek yerine
böyle yapıldı. Elinde bidon ya da tabanca varken yakındaki araçların kapağında
küçük bir çerçeve çıkıyor, nişan aldığında turuncu yanıyor.

Dolum sırasında kapaktan ince bir amber damla akışı iniyor, birkaç tikte bir
"lık lık" sesi (çekerken dolma sesi) çıkıyor, aksiyon çubuğu depoyu gösteriyor.
Depo dolunca küçük bir zil ve "Depo doldu: 50 / 50 L".

Basılı tutma, eşyanın kendi kullanımıyla yapılıyor (`Item.use` +
`usageTick`, 72000 tik). Araca tıklama kapağa bakıyorsa `PASS` dönüyor ki tık
eşyaya geçsin. Gösterge her tik değiştiği için el sallanmasın diye
`allowComponentsUpdateAnimation` kapalı.

### Tanker kendi yükünden

Tanker deposu 20 birimin altına inince varildeki yükten kendini dolduruyor,
ama yalnızca yük motorunun yaktığı yakıtsa: dizel Atego dizel taşırken kendi
yükünü içer, benzin, süt ya da lav taşırken herkes gibi pompada doldurur.
Varilden yalnızca deposunun aldığı kadar düşüyor.

### Üretim hattı

Yakıt artık tek bloktan çıkmıyor; iki yolu var ve ikisi de **elektrik** istiyor.

```
fosil:  petrol yatağı → pumpjack → ham petrol → rafineri → ham benzin / ham dizel → arıtıcı → benzin / dizel
bio:    organik madde → rafineri (kazan) → biyokütle → rafineri (kolon) → biyoyakıt
```

#### Petrol yatakları

Overworld'ün her yerinde, kabaca 14 chunk'ta bir, yerin altında (en derin
katmanla y=48 arası) **petrol yatağı** taşından bir mercek var: birkaç blok
genişliğinde, iki üç blok kalınlığında. Hemen üstünde, yüzeyde siyah, ara ara
tüten bir **petrol sızıntısı** onu ele veriyor. Yatak bloğu kazılınca kendini
düşürüyor ama asıl işi pumpjack'in altında durmak.

#### Pumpjack (petrol pompası)

Kuyu başı, ortada Samson direği ve üstünde sallanan kol (at başıyla), arkada
motor ve karşı ağırlıklı krank: 1 × 3 × 3 blokluk bir makine. Kuyu başı
konduğun blok; sızıntının üstüne doğrudan konabiliyor. Çalışırken kol iner
kalkar, krank döner (blok varlık çizicisi), motor hafif tüter.

- Kuyu başının altına, iki blok yana kadar bakıp en sığ yatak bloğunu buluyor.
- Her yatak bloğu **1000 mB** ham petrol veriyor, sonra eski taşına (y<0'da
  derin kayağa) dönüyor: yatak biter, pumpjack taşınır.
- **8 E/tick** ile **10 mB/tick** çekiyor; 8000 mB'lık kendi tankı var.
- Ham petrolü **dokunduğu her şeye** kendisi itiyor — yanına konan rafineriye,
  başka modun borusuna — ve tankerin hortumu da ondan dolduruyor.
- Boş elle sağ tık: tank, aşağıda kalan tahmini rezerv, enerji.

```
I I I      I = demir külçe,  P = piston,  C = bakır külçe
  P C      S = düz taş,      B = demir blok
S B S
```

#### Rafineri

Artık tek blok değil, **4 × 4 blokluk, 6 blok yüksekliğinde** bir tesis; hepsi
tek beton kaidenin üstünde:

- önde solda iki bölmeli **kazan dairesi**, sağda pencereli ve kapısı lambalı
  **kontrol odası**;
- arkalarında bantlı, beyaz **ham petrol tankı**;
- arkada **6 blok boyunda damıtma kolonu**: altında ateş kapısı yanan reboiler,
  iki çalışma platformu ve kazan dairesinin çatısından çıkan merdiven;
- yanında boru rafına yaslanmış daha ince **sıyırma kolonu**;
- arka köşede incelerek yükselen, bantlı **tuğla baca**;
- hepsini birbirine ve bacaya bağlayan bakır hatlar.

Çalışırken baca kamp ateşi dumanı gibi tüter, kolonun tepesi buhar salar,
kazan dairesinin önü, reboilerin ve bacanın ateş kapıları, kontrol odası
lambası yanar. Herhangi bir parçasına tıklamak pencereyi açar; herhangi bir
parçası kırılırsa bütün tesis yıkılır ve tek eşya geri düşer. Koymak için
önünde ve sağında **4 × 6 × 4** boş yer lazım (koyduğun blok sol ön köşe olur).

Pencerede başlık satırının sağında bir durum lambası var: yeşil "Çalışıyor" ya
da kırmızı "Duruyor". Depoların sağ kenarında çeyrek işaretleri, doluluğu bir
bakışta okutuyor.

Tek tesiste iki aşama var:

| Aşama | Girdi | Güç | Çıktı | Süre |
|-------|-------|-----|-------|------|
| Kazan | 1 organik madde (`#overthought_vehicles:refinery_organic`) | 8 E/tick | 100 biyokütle | 120 tick |
| Kolon | 200 besleme + 1 katalizör | 16 E/tick, kolon ≥ 300° | 200 ürün | 100 tick |
| Doldurma | 250 biyoyakıt | — | bidonda 1 döküm | anında |

Besleme tankı ya **biyokütle** ya **ham petrol** tutar, ikisi birden değil.
Ürünü besleme ve katalizör belirler:

| Besleme | Katalizör | Ürün |
|---------|-----------|------|
| Biyokütle | herhangi biri | **Biyoyakıt** — hazır, doğrudan bidona |
| Ham petrol | kızıltaş / blaze tozu / ışıltaş tozu | **Ham benzin** — arıtıcıya gider |
| Ham petrol | kömür / odun kömürü | **Ham dizel** — arıtıcıya gider |

Ham yakıtı hiçbir motor almıyor. Son yuvadaki bidon yalnızca biyoyakıtla
dolar; ham yakıt ürün kapısından çıkar: yanındaki arıtıcıya, tanker hortumuna,
başka modun borusuna.

- `#overthought_vehicles:refinery_organic`: deniz yosunu, şeker kamışı, bambu, kaktüs, buğday,
  karpuz dilimi, çürük et, mantarlar, tatlı meyve, pancar
- `#overthought_vehicles:refinery_catalyst`: kızıltaş, blaze tozu, ışıltaş tozu
- `#overthought_vehicles:refinery_diesel_catalyst`: kömür, odun kömürü

#### Hidrojenle arıtıcı

Fosil yolun son adımı: iki blok boyunda reaktör, yanında hidrojen tüpü,
önünde çalışırken yanan lamba ve tepesinde buhar salan emniyet valfi. Ham
benzini **benzine**, ham dizeli **dizele** çeviriyor.

- Değdiği rafineriden ham yakıtı **kendisi** çekiyor (10 mB/tick); boruyla ya
  da tankerle de beslenebiliyor.
- **12 E/tick** ile **4 mB/tick** temizliyor; giriş ve çıkış tankı 4000'er.
- Temiz yakıt çıkışı: elde bidonla sağ tık (benzin ya da dizel), istasyonun
  **pompası, borusu, deposu ve valfi** (yalnızca benzin), tanker, başka modun
  borusu. Boş elle sağ tık tankları ve enerjiyi söyler.

```
I C I      G = cam,  B = kazan
G B G      R = kızıltaş
I R I
```

#### Elektrik ve kolon sıcaklığı

Rafinerinin 10 000 E'lik bir tamponu var (pencerenin sağındaki ölçek), tick
başına en çok 200 E alıyor. Enerji arayüzü NeoForge'un ortak **Forge Energy** kapısı
(`Capabilities.EnergyStorage.BLOCK`) — Mekanism, Powah, Create eklentileri gibi
modların kullandığı — olduğu
için o modların kablosu tesisin **herhangi bir parçasına** doğrudan bağlanıyor;
pumpjack ve arıtıcı için de aynısı.

Kolonun bir sıcaklığı var (ortadaki termometre, 0–1000°):

- çalışırken tick başına 2° ısınıyor, boştayken 1° soğuyor;
- **300°'nin altında** kolon çalışmıyor, makine önce 12 E/tick harcayıp ısınıyor;
- **800°'nin üstünde** kraking iki kat hızlı gidiyor.

#### Jeneratörler

Başka bir teknoloji modu yoksa elektrik buradan geliyor. Üçü de şantiye tipi
taşınabilir jeneratör: yuvarlatılmış boru şasi ve lastik ayaklar, üstte yakıt
deposu, önde turuncu çerçeveli siyah kontrol paneli (mavi prizler, voltmetre,
şalter, çalışma lambası), solda ipli marşıyla motor ve uçta susturucu. Tek
blok, 3B; 20 000 E saklıyor, dokunduğu her komşu
makineye tick başına 200 E'ye kadar itiyor ve deposu doluyken yakıt
tutuşturmuyor. Çalışırken susturucunun çıkışından tütüyor.

| Jeneratör | Görünüş | Yakıt | Güç | Verim |
|-----------|---------|-------|-----|-------|
| Kömür | kırmızı; depo yerine açık kömür haznesi, marş yerine yanan ateş kapısı | fırın yakıtları (kömür, odun, lav kovası…) | 20 E/tick | kömür başına 32 000 E |
| Biyoyakıt | yeşil; depo kapağı ve yakıt göstergesi | biyoyakıt | 30 E/tick | mB başına 90 E |
| Dizel | sarı; hava soğutmalı, kanatçıklı silindir kapağı, büyük depo kapağı | dizel | 40 E/tick | mB başına 160 E |

Kömürlü olan yakıtla sağ tıkla beslenir, eğilip boş elle yakıt geri alınır.
Sıvılı olanlar 2000 mB'lık tanka **doğru bidonla** sağ tıkla, boruyla ya da
tanker hortumuyla dolar; yanlış yakıt bidonu geri çevrilir. Boş elle sağ tık
enerjiyi ve yakıtı söyler.

```
Kömür:      I C I    Biyoyakıt:  I C I    Dizel:  I C I
            C R C                G R G            Y R Y
            I F I                I B I            I P I
```
(R = kızıltaş bloğu, F = fırın, G = yeşil boya, B = kova, Y = sarı boya, P = piston)

#### Enerji kablosu

Jeneratörü makineye bitiştirmek zorunda değilsin: aradaki yolu **enerji
kablosu** ile döşe. İnce, kauçuk kaplı bir hat; döndüğü, dallandığı ve bittiği
yerde bakır bir bağlantı kutusu var. Bir makineye değdiği yüzde de cıvatalı,
düz bir **bağlantı plakası** ve bakır rakorla bitiyor; kablo makineye takılı
görünüyor. Kendi kablosuna ve o yüzünde enerji kapısı
olan her şeye uzanıyor — jeneratörler, rafinerinin herhangi bir parçası,
pumpjack, arıtıcı, başka modların kabloları, bataryaları ve makineleri.

- Boru gibi **ağ yok**: her parça 1000 E'lik küçük bir tampon. Her tick önce
  değdiği ve güç alan makinelere veriyor, sonra yanındaki kablolarla seviyesini
  eşitliyor. Tüketen uç seviyeyi düşürüyor, enerji ona doğru akıyor; dallanma,
  döngü ve ortadan sökülen parça kendiliğinden hallediliyor.
- Parça başına tick'te en çok **250 E** geçiyor (bir jeneratörün 200'ünden
  fazla).
- Jeneratör kablodan geri enerji **almıyor**, yani hat ters akmıyor.
- Boş elle sağ tık o parçadaki enerjiyi söylüyor; kıyaslayıcı da okuyor.
- Tarif: `K C K` (kurutulmuş yosun, bakır külçe, kurutulmuş yosun) → 6 kablo.

#### Başka modların petrolü

`#overthought_vehicles:crude_oil` sıvı etiketindeki her sıvı (artık mod'un kendi ham petrolü de
dahil) rafinerinin besleme tankına **1 mB = 1 birim** giriyor: boruyla, ya da
kovasını pencerenin ham petrol yuvasına koyarak. Etiket isteğe bağlı olarak
`#c:oil`, `#c:crude_oil`, Tech Reborn, Modern Industrialization, Ad Astra,
Create Diesel Generators, Immersive Engineering, PneumaticCraft ve Thermal'in
ham petrolünü sayıyor.

### Yakıt Pompası

İki blok yüksekliğinde — tek blok olsa otomat gibi görünürdü.

```
I L I      I = demir külçe,  L = kol
I C I      C = benzin bidonu
I B I      B = demir bloğu
```

**Penceresi yok.** Yaptığı her şey bir sağ tık, hangisi olduğunu elindeki
belirliyor:

| Elinde | Ne oluyor |
|--------|-----------|
| Dolu bidon | Bidon pompaya boşalıyor |
| Boş(ça) bidon | Pompadan sığdığı kadar alıyor |
| Boş el | **Tabancayı** askısından alıyor |
| Tabanca | Askısına geri asıyor |

Hepsi tankın durumunu eylem çubuğunda yazıyor; pompanın tüm arayüzü bu ve
fazlasına gerek yok. Komparatör çıkışı da tank doluluğuyla orantılı.

Pompa **kendisine değen her arıtıcıdan** (hidrojenle arıtıcı) otomatik benzin çekiyor (tick başına 4
birim, altı yönden). Yani arıtıcıyı pompanın yanına koyduğunda ortaya elle
taşıma gerektirmeyen bir benzinlik çıkıyor — bidon artık istasyondan uzağa yakıt
taşımak için, yakıtı taşımanın tek yolu değil.

#### Tabanca ve hortum (MrCrayfish usulü)

Pompa artık yanındaki arabayı kendiliğinden doldurmuyor. Boş elle pompaya sağ
tıkla, **Yakıt Tabancası** eline geçiyor, pompanın modelinden tabanca ve hortum
kıvrımı kayboluyor (`nozzle=false` blok durumu), pompadan eline siyah bir
**hortum** sarkıyor. Tabancayı aracın depo kapağına tutup sağ tıkı basılı tut:
tik başına 2 birim (saniyede 20 L), benzin pompanın kendi tankından düşüyor.
Test: 41 birimdeki Corolla 30 tikte doldu, pompa 2000 → 1410.

Tabanca pompaya ait, taşınmıyor. Yerine dönüyor:
- pompaya tabancayla tekrar sağ tıklayınca (askıya asma sesi),
- **6 bloktan** uzaklaşınca (hortum kopma sesi),
- elinden çıkınca: başka slota geçince, yere atınca, ölünce.

Bunu pompa her tik kontrol ediyor (`watchNozzle`). Tabancayı kimin aldığı
kaydedilmiyor: yeniden yüklenen dünyada kimse bir şey tutmuyor, envanterde kalan
öksüz tabanca kendini siliyor (`inventoryTick`), tabanca da pompaya dönüyor.
Aynı anda bir pompanın tek tabancası var; başkası tutarken "Bu pompanın
tabancası başkasında" çıkıyor. Kapak hortumun ulaşabileceğinden uzaktaysa
"Hortum oraya yetişmiyor" diyor. Dizel dolu depoya pompa benzin koymuyor.

Hortum dünya çiziminde çiziliyor (`FuelHoseRenderer`). Pompanın önündeki
çıkıştan ele sarkan bir eğri; ortası boyuyla orantılı sarkıyor, zemine
gömülmüyor, kalınlığı uzaklığa göre ayarlanıyor. Diğer oyuncuların elindeki
tabancaların hortumları da çiziliyor.

Tank 2000 birim ve kur mod genelinde tek: **10 benzin = arabanın deposunda 1
birim**, çünkü rafinerinin bir dökümü 250 benzin ve bir döküm 25 birim depo.

Pompanın iki yarısı birbirine bağlı: biri gidince diğeri komşu güncellemesinde
peşinden geliyor — kapıların yaptığının aynısı, ve aynı sebeple: blok dünyadan
yalnızca kazılarak çıkmıyor. Ganimet tablosu sadece `half=lower` için düştüğü
için hangi ucundan vurursan vur tam bir pompa düşüyor.

> **Not — çalışmayan yaklaşım:** Önce `onBreak` içinde diğer yarıyı siliyordum.
> Testte üst yarı kırılınca alt yarı ayakta kaldı; komşu güncellemesi hem daha
> az kod hem de her yolu yakalıyor.

Tüketim sunucu tarafında, arabanın gerçekten katettiği mesafeden hesaplanıyor —
sürüş sırasında gaz yalnızca sürücünün istemcisinde var, o yüzden sunucu hıza
bakarak yakıyor.

### Yakıt Borusu

Pompanın rafineriye değmesi şart değil artık: aradaki mesafeyi boru çekiyor.

```
C I C      C = bakır külçe,  I = demir külçe      → 4 boru
```

Boruda **ağ yok**. Ne grafik, ne kaynak–hedef listesi, ne biri ortadan
kazıldığında yeniden kurulacak bir yapı: her boru minik bir tank ve her tick
sadece altı komşusuna bakıp üç şey yapıyor.

1. Değdiği arıtıcıdan içiyor,
2. Değdiği pompaya boşalıyor,
3. Yanındaki boruyla seviyesini eşitliyor.

Yakıtı yürüten üçüncü kural. Boşalan pompa yanındaki boruyu düşürüyor, o boru
kendi komşusunu düşürüyor, çukur hat boyunca arıtıcıya kadar geri gidiyor —
yakıt kendisini kullanan şeye doğru yokuş aşağı akıyor. Hattın uçlarının nerede
olduğunu kimsenin bilmesi gerekmiyor, dallanma ve döngü bedava, ortadan bir boru
çekilince eğim orada bitiyor.

Bedeli iki şey. Hat **priming** için birkaç tick istiyor (bir eklemden tick
başına en çok 8 benzin, hem de gördüğü farkın yarısı kadarı) ve her boru **son
bir damlayı** tutuyor: bir birimlik farkın yarısı sıfır, damlanın tamamını
göndermek de onu bir sonraki tick geri savururdu. 1 benzin = arabanın deposunun
onda biri, yani hat tam kuru kalmak yerine içinde bir film tutuyor — gerçeğinin
yaptığı gibi.

Boru; boruya, rafineriye, pompanın **iki yarısına da** ve başka modların sıvı
tutan bloklarına kol uzatıyor, taşa uzatmıyor: duvarın içinden geçen boru duvara yapışmış gibi değil, borunun
duvardan geçtiği gibi görünsün diye. Penceresi yok; sağ tıklayınca o parçanın
içinde ne kadar benzin durduğunu eylem çubuğunda yazıyor, komparatör çıkışı da
aynı bilgiyi veriyor.

Görünüş: düz hat **tek, kesintisiz bir tüp** (kollar bloğun ortasında
buluşuyor, gölgelendirme borunun boyunca aynı). Çelik **rakor** yalnızca bir şey
olan yerde var — dönüş, T, uç, makineye giriş (`fitting` blok durumu). Eskiden
her bloğun ortasında bir göbek ve dokunun boruya ters oturması hattı boğum boğum
gösteriyordu.

> **Not — çalışmayan yaklaşım:** Kolların yönünü üreten blockstate'te `x` dönüşünü
> ters yazmıştım; dikey borular yere doğru bakıyordu. Doğrusu: kuzeye bakan bir
> kolu **`x:270` yukarı**, **`x:90` aşağı** çeviriyor. Hiçbir test bunu
> yakalamadı, istemci test ekran görüntüsü yakaladı.

### Sıvı Tankı

Eskiden sadece benzin tutan "yakıt deposu" artık düz bir **tank**: çelik çerçeve,
cam duvarlar ve içinde **her türlü sıvı** — benzin, mazot, ham petrol, süt, bal,
su, lav ya da başka bir modun sıvısı. Kayıt adı hâlâ `fuel_tank`, eski
dünyalardaki benzin kaybolmuyor (`Petrol` NBT'si okunup benzine çevriliyor).

```
I C I      I = demir külçe,  C = bakır külçe
I   I
I I I
```

**Birleşiyor.** Yüz yüze değen tank hücreleri tek bir tank: üç kat kule de olur,
dört-dörtlük taban da. Her hücre 16 kova; tank toplamı hücre sayısı × 16.

- Sıvı **alttan yukarı** doluyor: önce en alt kat, katın içinde eşit pay. Her
  hücre kendi içindeki payı saklıyor ve çiziyor, yani kırılan hücre sadece kendi
  içindekini götürüyor.
- Her hücrenin her yüzü **bütün tankın** kapısı (NeoForge sıvı kapısı): Create
  borusu nereye bağlanırsa bağlansın aynı sıvıyı görüyor.
- Bir tankta tek sıvı olur. İki farklı sıvıyı birleştirecek yere hücre
  konulamıyor; suyla dolu tanka lav girmiyor.
- Model multipart: her yüzde "öbür tarafta tank var mı" özelliği var. Çerçeve
  ve cam sadece dış yüzlerde çiziliyor, aradaki duvarlar kayboluyor; birleşik
  tank tek bir kap gibi görünüyor. Sıvıyı `FuelTankRenderer` camın arkasına
  çiziyor (sıvının kendi dokusu ve rengiyle; lav parlıyor).

| Komşusu | Ne oluyor |
|---------|-----------|
| Rafineri | Tank boşsa ya da benzin tutuyorsa tick başına 8 benzin çekiyor |
| Pompa | Tank benzin tutuyorsa tick başına 16 benzin veriyor |
| Boru / valf | Benzini kendi kuralıyla taşıyor (aşağıya bak) |
| Başka modun borusu | Her sıvıyı her yüzden alıp veriyor |

Borunun kuralı şu: bir boru deponun yanında **yarı dolu** oturuyor. Altındaysa
depodan içiyor, üstündeyse fazlasını depoya geri döküyor.

Penceresi yok: **kova, şişe, süt kovası, bal şişesi** ya da sıvı taşıyan başka
her eşya sağ tıkla döküyor/çekiyor; **bidon** benzin, mazot, biyoyakıt ve ham
yakıtı alıp veriyor; boş elle tıklayınca eylem çubuğunda "sıvı · miktar /
kapasite · hücre sayısı" yazıyor. Komparatör bütün tankın doluluğunu okuyor.

Testler: `tanksMergeAndFillFromTheBottom` (üç hücreye 40 kova su: alt kat 16+16,
üst 8; lav reddediliyor) ve `brokenTankCellSplitsTheTank`.

### Tanker

Boru sıvıyı bir yarddan öbür ucuna taşıyor. Tanker dünyanın öbür ucuna taşıyor,
ve artık yalnızca yakıt değil **herhangi bir sıvıyı**: benzin, dizel, su, lav,
süt, bal ya da başka bir modun boruladığı her şey. Varil aynı anda **tek bir
sıvı** tutuyor; boşken her şey girer, doluyken yalnızca aynısı.

Arabadan **%22 daha yavaş**, **8000 mB** (sekiz kova; sekiz dolu araba deposu)
taşıyor ve modelde arabanın her şeyini aynen kullanıyor — kabin, koltuklar,
direksiyon, oturma matematiği. Bir `CarEntity` alt sınıfı, ayrı bir araç değil.

**"Herhangi bir sıvı" bir liste değil.** Varil, NeoForge'da bir
sıvı deposu (`IFluidHandler`). Yani bu kapının
taşıyabildiği her şeyi alıyor: kova, şişe, kazan, başka bir modun tankı ya da
kabı. Minecraft'ta sıvı olarak bulunmayan süt ve bal için mod kendi sıvılarını
kaydediyor (`overthought_vehicles:milk`, `overthought_vehicles:honey`, yanında `overthought_vehicles:diesel`); süt kovası ve bal
şişesi bu sıvıların kapları oluyor (bal şişesi çeyrek kova, çünkü dört şişe bir
bal bloğu).

**Varilin kendisi yuvarlak.** Merdiven basamağı gibi görünen kare kesit
yerine 15°'den 75°'e beş kutu, 14 yarıçaplı bir dairenin etrafında
(`w = 14·cos`, `h = 14·sin`); her katta tank / cam / tank / yük sırası ve
beş yerde biraz taşan bantlar. Uçlar yuvarlak kapak gibi görünüyor.

**Camlı bölüm.** Varilin orta bantları arası camdan, ve içindeki yük kendi
renginde, kendi seviyesinde görünüyor: su mavi, lav parlıyor (karanlıkta da),
bal altın, benzin kehribar, süt beyaz. Doku ve renk sıvının kendisinden geliyor
(`FluidVariantRendering`), yani başka bir modun sıvısı o modun çizdiği gibi
görünüyor. Yükün nerede çizileceği araç tanımında: rengi `"cargo"` olan şekil
kutuları varilin içi; gövde onları çizmiyor, tanker onları yükle dolduruyor.
Seviye bütün kutularda ortak, sıvıda olacağı gibi. Gövde hızlanırken öne
eğildiğinde sıvı da onunla eğiliyor, camdan dışarı taşmıyor.

**Hortum.** Sürücü yokken tanker 3 blok çevresinde sıvı tutan en yakın şeye
bakıyor ve hortumun ayarına göre davranıyor. Ayar, çömelip **boş elle**
tıklayarak değişiyor (otomatik → doldur → boşalt → kapalı):

| Ayar | Ne oluyor |
|------|-----------|
| Otomatik | Pompa, pumpjack, rafineri ya da arıtıcıdan **doldurur**; yakıt deposuna ya da başka her şeye **boşaltır** |
| Doldur | En yakın şeyden çeker (kazan, tank, başka modun deposu) |
| Boşalt | En yakın şeye boşaltır |
| Kapalı | Hiçbir şey |

En yakın olan kazanıyor, yani iki tankın arasına park etmiş bir tanker sıvıyı
daire çizdirmiyor. Otomatik ayar yabancı bir şeyden hiç çekmiyor, bu yüzden az
önce boşalttığı şeyden geri dolamaz. Yalnızca tam kovayla çalışan şeyler
(kazan gibi) için hortum küçük partiler yerine bir kerede bir kova taşıyor.
Yardın boruları ve valfleri hedef sayılmıyor: onlar sıvıyı yalnızca geçiriyor.

**Çömelmek yükü yönetiyor.** Düz sağ tık araç. Çömelerek sağ tık yük:

| Elde | Ne oluyor |
|------|-----------|
| Dolu kova / şişe / kap | Varile boşalır |
| Boş kova / şişe / kap | Varilden dolar |
| Bidon | Varildeki kendi yakıtından dolar ya da varile boşalır |
| Boş el | Hortum ayarı değişir |

Varilde başka bir sıvı varsa (sütün suya girmesi gibi) geri çevriliyor ve ne
taşıdığını söylüyor. Her tıklamada gösterge eylem çubuğunda: sıvı, miktar,
hortum.

Cepleyince yük de geliyor: miktar `cargo`, sıvı `liquid` bileşeni olarak. Sıvısı
yazmayan eski bir tanker eşyası benzin taşıyor sayılıyor.

### Yakıt Valfi

Boru eğime bakıyor, yani bir çatal iki pompayı yaklaşık eşit besliyor. Çoğu
zaman doğru olan bu; "önce şunu doldur" demek istediğinde değil.

Valf bunu bir ağ kurmadan çözüyor. Borunun yapamadığı iki şeyi yapıyor:

- **Pompalıyor.** Arkasındakinden çekip önündekine **32 birim** basıyor,
  seviyelere hiç bakmadan. Borunun bir ekten geçirdiği miktarın **4 katı** —
  yani çatalda valfli kol önce doyuyor, öbür kol artanı alıyor.
- **Tek yönlü.** Valfi geçen yakıt geri sızamıyor. Dolmuş bir pompa, yardın
  geri kalanı kurusa bile dolu kalıyor.

| Sabit | Değer | Ne demek |
|-------|-------|----------|
| `FuelValveBlockEntity.PUMP_RATE` | 32 | Tik başına ittiği miktar |
| `FuelPipeBlockEntity.TRANSFER_RATE` | 8 | Borunun eğimle taşıdığı miktar |
| `FuelValveBlockEntity.CAPACITY` | 100 | İçinde tuttuğu — valf depo değil |

**Kızıltaş kapatıyor:** `powered` olan valf durur. Bir depoya takılan
komparatörle bu tam bir yönlendirme kuralı oluyor — "bu depo dokuzu görene
kadar burayı doldur, sonra gerisini öbür tarafa yolla" — ayar ekranı değil,
blokla kurulmuş bir kural.

**Nişan alması hunininki gibi:** hangi bloğa tıklayarak koyduysan ona bakıyor.
Yanlış tutturduysan boş sağ tık altı yöne sırayla çeviriyor (K→D→G→B→yukarı→
aşağı), kolu çekiyormuş gibi ses veriyor ve eylem çubuğunda hangi yöne baktığını
— kızıltaş kapatmışsa onu da — yazıyor.

Tarif: bakır külçe + yakıt borusu + kızıltaş, yan yana (`CPR`).

Arkasından ve önünden anladığı şeyler aynı listede: boru, başka bir valf, depo,
pompa, rafineri. Yani valfi hattın herhangi bir yerine, hatta doğrudan
rafineriyle pompanın arasına koyabiliyorsun.

### Ayarlar

| Yer | Sabit | Etkisi |
|-----|-------|--------|
| `CarEntity` | `MAX_FUEL` | Depo hacmi |
| `CarEntity` | `FUEL_BURN_IDLE` | Rölanti tüketimi |
| `CarEntity` | `FUEL_BURN_DRIVING` | Tam gazdaki ek tüketim |
| `CarEntity` | `JERRY_CAN_UNITS` | Bir dökümün verdiği yakıt |
| `ModItems` | `JERRY_CAN_POURS` | Bidondaki döküm sayısı |
| `FuelRefineryBlockEntity` | `DISTILL_TIME` | Bir organik maddenin pişme süresi |
| `FuelRefineryBlockEntity` | `BIOMASS_PER_ITEM` | Organik madde başına biyokütle |
| `FuelRefineryBlockEntity` | `BIOMASS_PER_REFINE` / `PETROL_PER_REFINE` | Rafine oranı |
| `FuelRefineryBlockEntity` | `PETROL_PER_POUR` | Bir dökümün maliyeti |
| `PumpjackBlockEntity` | `RATE` / `ENERGY_PER_TICK` | Çekme hızı ve gücü |
| `PumpjackBlockEntity` | `CRUDE_PER_DEPOSIT` / `REACH` | Yatak bloğunun değeri, yana bakış |
| `HydrotreaterBlockEntity` | `RATE` / `ENERGY_PER_TICK` | Arıtma hızı ve gücü |
| `GeneratorBlockEntity.Kind` | `output` / `ticksPerUnit` | Jeneratör türlerinin gücü ve tüketimi |
| `EnergyCableBlockEntity` | `CAPACITY` / `RATE` | Kablo parçasının tamponu ve geçirme hızı |
| `CarSetup.Fuel.BIOFUEL` | `thirst` | Biyoyakıtın fazla tüketimi (1.40) |
| `data/overthought_vehicles/worldgen/placed_feature/oil_deposit.json` | `chance` | Yatakların seyrekliği |
| `FuelPumpBlockEntity` | `CAPACITY` | Pompa tankı |
| `FuelPumpBlockEntity` | `PETROL_PER_FUEL_UNIT` | Benzin → depo kuru |
| `FuelPumpBlock` | `HOSE_REACH` | Pompanın arabaya uzanma mesafesi |
| `FuelPipeBlockEntity` | `CAPACITY` | Bir boru parçasının tankı |
| `FuelPipeBlockEntity` | `TRANSFER_RATE` | Bir eklemden tick başına geçen benzin |
| `FuelTankBlockEntity` | `CAPACITY` | Depo hacmi |
| `FuelTankBlock` | `MAX_LEVEL` | Seviye camındaki kademe sayısı |
| `TankerEntity` | `CARGO_CAPACITY` | Tankerin varili (mB) |
| `TankerEntity` | `HOSE_REACH` | Hortumun uzandığı mesafe |
| `TankerEntity` | `TOP_SPEED_FACTOR` | Tankerin hız cezası |
| `TankerEntity` | `SELF_REFUEL_BELOW` | Kendi deposunu doldurma eşiği |
