# Araçlar

> Geliştirici notları (Türkçe). Oyuncu rehberi: [Home](Home) · Tüm notlar: [Developer Notes](Developer-Notes)

## Veri paketiyle araç eklemek

Yeni bir araç Java değil, **bir JSON dosyası**. `data/<ad_alanı>/overthought_vehicles/vehicle/<isim>.json`
koyan her veri paketi (ya da mod) bir araç eklemiş olur; model dosyası, doku
dosyası, kayıt kodu gerekmiyor. Gövde dosyadaki kutulardan oyun açılırken
kuruluyor, boyası araç boyandıkça yeniden üretiliyor.

```json
{
  "chassis": "car",
  "width": 1.9, "height": 1.8,
  "color": "white",
  "performance": { "speed": 1.05, "acceleration": 1.0, "fuel_use": 0.85,
                   "braking": 1.05, "steering": 1.05, "offroad": 0.0 },
  "factory": { "engine": "inline4", "fuel": "petrol", "tyres": "road",
               "cylinders": 4, "idle_rpm": 750, "redline_rpm": 6500, "turbo": false },
  "seats":  [ [-6.4, 4.4, 3], [6.4, 4.4, 3] ],
  "wheels": [ { "at": [-13, 5.5, 24], "radius": 5.5, "width": 4, "steers": true } ],
  "shape":  [ { "from": [-15, 4, 30.5], "to": [15, 13, 38.5], "color": "paint" },
              { "from": [-13, 14, 12], "to": [13, 28, 13.3], "color": "paint", "tilt": 43 } ]
}
```

- Ölçüler bloğun on altıda biri; **x** enine, **y** yukarı, **z** öne.
- `chassis`: `car`, `pickup` (sandıklı kasa) ya da `tanker`; aracın altındaki
  makine ve eşyası bu.
- `width` / `height`: çarpışma kutusu, blok cinsinden.
- `performance`: altındaki makinenin değerlerine **çarpan**. `offroad` 0–1
  arası; toprakta, kumda, karda lastiğin kaybettiği tutuşun ne kadarını geri
  verdiği.
- `factory`: fabrikadan hangi motor, yakıt, lastik ve turboyla çıktığı.
  `cylinders`, `idle_rpm` ve `redline_rpm` o motorun silindir sayısı, rölanti
  ve kırmızı çizgi devri; motor sesi, devir saati ve vites noktaları bunlarla
  çalışır. Yazılmazsa ya da araca başka motor takılırsa motor ailesinin düz
  değerleri geçer (dördün 4 silindiri, 850 rölanti, benzinde 7000, dizelde
  4500, V8'de 500 eksik). Kırmızı çizgi rölantinin en az iki katı olmalı.
- `seats`: binenin **kalçasının** yeri; ilk koltuk sürücü. En çok 16 koltuk.
- `wheels`: yuvarlak (16 kenarlı) teker ve jant kendiliğinden çiziliyor;
  `steers` olanlar direksiyonla dönüyor.
- `steering_wheel_rise` (isteğe bağlı): direksiyonun ortası kalçadan kaç
  piksel yukarıda. Yazılmazsa torpidoya göre kendisi bulur (en az 9). Çim
  biçme traktöründe 6: orada direksiyon karın hizasında.
- `steering_wheel_rake` (isteğe bağlı): direksiyonun dikten kaç derece
  geriye yattığı; kolonu da aynı açıyla öne iner. Yazılmazsa arabanınki
  gibi 28. Go-kartta 55: simit iyice yatık, kolon şasinin önüne dalıyor.
- `shape`: gövde kutuları (en çok 512). `color` ya `paint` / `paint_dark` /
  `paint_light` (aracın boyasını izler), sabit `#RRGGBB` ya da yarı saydam
  `#AARRGGBB` (cam böyle yapılıyor: içerisi arkasından görünür). `tilt` kutuyu
  kendi ortası etrafında yatırır — ön cam, kaput, arka cam böyle eğiliyor.
- İsim: `vehicle.<ad_alanı>.<isim>` çeviri anahtarı; yoksa dosya adından türer.

Araç tanımları dinamik kayıt olduğu için `/reload` yetmez, **dünyayı yeniden
açmak** gerekir; çok oyunculuda sunucudan istemciye kendiliğinden gider.

### Mod'la gelen araçlar

Görünüş oyuncak araba tarzında: kalın lastikli tekerler. Teker katman
katman kutulardan yapılıyor, o yüzden derinliği var: lastik yüzü, dışarı şişkin
lastik yanağı, sırt ve ortada yanaktan biraz dışarı çıkan, tekerin yarısından
büyük, düz gri bir jant; kenarında 24 küçük, ince diş var. Doku sade (16×16 piksel düzeyinde); tekerler büyüdüğü kadar gövde de
tekerin tepesiyle birlikte inip kalkıyor, kemerler tekeri hep sarıyor. Tampon, çamurluk
kaşları ve Wrangler'ın tavanı açık krem renkte; camlar açık mavi ve yarı saydam.
Üretici aracı (`tools/GenVehicles.java`) bunu her araca aynı biçimde uyguluyor:
`grow` tekerin yazılan boyuna oranı, `widen` genişliğine oranı (1.1). Tekerler
gerçek ölçüden biraz iri, yarıçapları 6.25 ile 7.5 piksel arasında: Corolla
1.18, Şahin 1.25, Hilux 1.08, Wrangler 1.04, Mustang 1.08, Atego 1.0. (Eskiden tekerin boyu
model her karede sıfırlandığı için hiç uygulanmıyordu, bütün tekerler aynı iri
boyda çiziliyordu; artık `setAngles` her karede yeniden uyguluyor.)
Gövde boyuna esnetilerek çiziliyor: her teker kemerinin çevresi yazıldığı gibi
kalıyor, aks arası `between` ve aks dışındaki çıkıntılar `overhang` oranında
uzatılıp kısaltılıyor, böylece kemerler tekerleri sarmaya devam ediyor. Eskiden
araçlar oyuncak gibi kısaltılıyordu (0.78 ve 0.55; Atego 0.88 ve 0.75), ama
tıknaz hâlleriyle hepsi yüksekte duran birer hatchback gibi görünüyordu. Artık
otomobillerin ve kamyonun hepsi aynı oranla uzatılıyor (`LONG_BETWEEN` 1.08,
`LONG_OVERHANG` 1.12). Yükseklik ve tekerler aynı kaldığı için yerden yükseklik
değişmedi. Römork ve iki tekerliler eski ölçüsünde.

| Araç | Önce (blok) | Şimdi (blok) | Aks arası |
|---|---|---|---|
| Şahin | 3.9 | 4.9 | 3.0 |
| Corolla | 4.1 | 5.2 | 3.1 |
| Mustang | 4.2 | 5.3 | 3.2 |
| Wrangler | 4.3 | 5.4 | 3.2 |
| Hilux | 4.8 | 6.3 | 3.7 |
| Atego | 5.8 | 6.8 | 4.1 |

Çeki demiri (`hitchPoint`) ve depo kapağı gövdenin arka ucundan ve arka akstan
hesaplandığı için kendiliğinden yeni yerlerine geçiyor.

Hepsi yukarıdaki yoldan, sıradan veri olarak geliyor (`tools/GenVehicles.java`
çizip JSON'u yazıyor) ve gerçek ölçü oranlarına göre çizildi. Direksiyon solda.
İlk eklenen deneme arabası yok: her iskeletin varsayılanı gerçek bir araç.

| Araç | Altındaki | Varsayılan mı | Fabrika çıkışı |
|------|-----------|----------------|----------------|
| Sedan | araba | araba eşyasının varsayılanı | sıralı 4, benzin, yol lastiği |
| Klasik Sedan | araba | | sıralı 4, benzin |
| Arazi Aracı | araba | | V6, benzin, arazi lastiği |
| Spor Araba | araba | | V8, benzin, spor lastik |
| Kamyonet | kamyonet | kamyonetin varsayılanı | sıralı 4 turbo dizel |
| Tanker Kamyon | tanker | tankerin varsayılanı | dizel kamyon |
| Spor Motosiklet | motosiklet | motosikletin varsayılanı | sıralı 4, benzin, spor lastik |
| Skuter | motosiklet | | sıralı 4 (küçük), benzin, yol lastiği |
| Kasalı römork | römork | römorkun varsayılanı | motoru yok |

Yaratıcı sekmede hepsi ayrı duruyor; hayatta kalmada hepsi
Araç İstasyonu'nda yapılıyor.

Mustang, 1967 fastback çizgisinde: uzun kaput, tavandan kuyruğa tek çizgide
inen arka cam, kalkık kuyruk, her yanda üç stop lambası ve kaputtan kuyruğa iki
beyaz şerit. Yarış arabası: en hızlısı ve en çok yakanı.

Tekerlekler takılı lastiğe göre değişiyor (yol: gümüş jant, arazi ve kış:
tırtıklı kara lastik, spor: ince kollu jant) ve Minecraft piksel dokulu.

## Araç İstasyonu

Bitmiş aracı **burada** yapıyorsun. Eskiden her araç için ayrı şekilsiz tarif
vardı; artık hepsi tek bir blokta, MrCrayfish'in iş istasyonu gibi:

```
P M P      P = kâğıt, M = mavi boya
I C I      I = demir külçe, C = çalışma tezgâhı
K D K      K = kırmızı boya, D = demir blok
```

Pencerede solda araç listesi (fare tekerleğiyle kayar), sağda seçili aracın
yavaşça dönen 3B önizlemesi, altında renk paleti (ilk kutu fabrika rengi, sonra
16 boya) ve en altta malzemeler. Eksik malzemenin sayısı kırmızı. Motor ve
lastik sarı yazılıyorsa isteğe bağlı demek: yoksa araç onlarsız çıkar, liftte
sonradan takarsın. Renk seçersen bir boya da harcanıyor.

Malzeme = iskeletin parçaları (gövde, motor, şanzıman, süspansiyon, lastik;
kamyonete kasa, tankere varil) + aracın tanımındaki `materials` listesi.
Kullandığın parçaların sınıfı (ekonomik/standart/performans) ve motor tipi
araca geçiyor, tıpkı liftte olduğu gibi.

| Araç | İskelet parçalarına ek |
|------|------------------------|
| Klasik Sedan | 2 demir külçe, 1 demir parmaklık |
| Arazi Aracı | 2 demir blok, 2 demir parmaklık, 2 deri |
| Spor Araba | 1 demir blok, 2 demir külçe, 1 kızıltaş bloğu |
| Vespa | motor, şanzıman, 2 süspansiyon, 2 lastik + 2 demir külçe, 1 deri |
| Honda CBR | motor, şanzıman, 2 süspansiyon, 2 lastik + 3 demir külçe, 2 kızıltaş, 1 deri |
| Kasalı römork | 2 süspansiyon + 1 sandık, 3 demir külçe, 3 meşe basamak |

Araç Tezgâhı parçaları yapıyor ve yeniliyor; lift yalnızca kaldırıyor ve tamirin yapıldığı yer.

## Anahtar

`Araba Anahtarı` (siyah boya + kızıltaş + demir parça) boş çıkar. Boş anahtarla
araca sağ tıkla: araç daha anahtarlı değilse o araca kesilir; anahtarlıysa ve
sende onun anahtarı varsa kopyası çıkar. Anahtarı üstünde olmayan sürücünün
aracı çalışmaz (yaratıcı mod hariç). Anahtarla eğilip tıklamak kilitler/açar;
kilitli araca binilmez, parçasına dokunulmaz.

## Sprey boya

Sprey kutusu (`N/I/I`: demir parça + 2 demir külçe) 10 sıkımlık. Kutuyu boyalarla
çalışma tezgâhına koy: deri zırh boyamasıyla aynı karışım, yani 16 boyanın her
karışımı. Dolu kutuyla araca sağ tıkla, araç tam o rengi alır; boyadan farklı
olarak ara tonlar da çıkar. Sprey rengi araç eşyasında saklanıyor, ikon da o
renkte.

## Sürüş: drift

- **Drift**: hızlıyken `Space` + direksiyon. Arka kayar, araç daha keskin döner,
  arka tekerlerden duman ve lastik sesi çıkar.
- Hız pedi ve rampa kaldırıldı: arcade parçalarıydı, bir tamirci/sürüş moduna
  uymuyorlardı.

## Römork

Kasalı römorku aracın arkasına koy ve boş elle tıkla: en yakın aracın arka
tamponuna bağlanır. Tekrar tıklayınca çözülür. Eğilip tıklayınca 27 slotluk yük
açılır. Fizikle değil, gerçek tek akslı römork gibi çekiliyor: kaplin her tik
aracın çeki topuna konuyor ve römork ona dönüyor, virajda geniş döner, düzlükte
arkaya hizalanır. Hem sunucu hem istemci hesaplıyor, sürücü römorkun bir tik
geriden geldiğini görmüyor. Boş römork çekenin azami hızını %92'ye, dolu olan
%78'e düşürür. Araç kaybolursa veya römork 6 bloktan fazla geride kalırsa
bağlantı kopar. Kayıt/yüklemede bağlantı korunuyor.

## İki tekerliler

Motosiklet iskeleti arabanın aynısı: motor, yakıt, parçalar, anahtar, boya.
Farkı dar gövde, sürücü + arkada yolcu ve virajda yatması (hızla ve direksiyonla
artıyor, en fazla ~30°). Motor sesi daha tiz.

- **Skuter**: küçük tekerli, bacak kalkanlı, iki kişilik selesi olan
  İtalyan scooter. Yavaş ama çok az yakar, çok çevik döner.
- **Spor Motosiklet**: tam kaportalı spor motor. Arabalardan hızlı, en çabuk
  hızlanan araç.

Denizde/havada giden araçlar daha sonra.

## Kamyonet

Tanker "yakıtı dünyanın öbür ucuna nasıl taşırım"ın cevabıydı. Kamyonet aynı
sorunun diğer yarısı: **geri kalan her şeyi**.

Kabin arabanın kabini — aynı koltuklar, aynı direksiyon, aynı oturma
matematiği. Arkası yeni: tabanı, dört duvarı ve mandalı olan açık bir kasa, onu
taşıyan şasi kızağı ve kasanın altına kaymış arka aks.

### Kasa bir sandıktır

Çömelerek sağ tıkla **27 gözlü** sandık ekranı açılıyor — vanilla'nın kendi
ekranı, çünkü yirmi yedi göz için kendi ızgarasını uyduran mod hiçbir şey
uydurmamış olur. Düz sağ tık hâlâ araç: biniyorsun, bidon döküyorsun,
boyuyorsun, tamir ediyorsun.

### Üstünden geçtiğini kendi topluyor

Kamyonetin değdiği yerdeki eşyalar kasaya giriyor. Madenden dönerken onu
sürmenin bütün sebebi bu: durmuyorsun, bir şey açmıyorsun, düşenler arkada
birikiyor.

Hiçbir şey kaybolmuyor: sığmayan yerde kalıyor, dolu bir kamyonet kendi
ganimetinin üstünden geçip gidiyor.

### Yük hızı düşürüyor

| Kasa | Azami hız |
|------|-----------|
| Boş | arabanın **%94**'ü |
| Dolu | arabanın **%74**'ü |

Arası düz bir çizgi, yani yükü bir yerde sayı okumadan hissediyorsun.

Ceplendiğinde ya da pert olduğunda kasa olduğu yere boşalıyor — kırılan bir
sandık gibi. Yük kasada duruyor, eşyada değil.

Tarif (araç liftinde): 1 gövde, 1 motor, 1 şanzıman, 1 süspansiyon, 4 lastik ve
tezgâhta yapılan 1 kasa (6 meşe kalası + 3 demir külçe).

### Model Blockbench'te çizildi

Bu araç [web.blockbench.net](https://web.blockbench.net/) üzerinde **Modded
Entity** formatında, 256×256 dokuyla kuruldu; proje dosyası
[`tools/pickup.bbmodel`](https://github.com/Trossty/overthought-vehicles/blob/main/tools/pickup.bbmodel) olarak duruyor, açıp
kurcalayabilirsin.

Blockbench ile buradaki Java arasındaki tek çeviri Y ekseni:
`addBox(x, jy, z, sx, sy, sz)` ile Blockbench kutusu arasında
`from.y = -(jy + sy)`, `to.y = -jy`; x ve z aynen geçiyor. Bu, arabanın hâlihazırda
doğru olan gövdesi Blockbench'e taşınıp geri dışa aktarılarak doğrulandı —
aynı sayılar geri geldi.

**Çalışmayan yaklaşım:** kasanın altındaki kızak önce tankerinki gibi
şasinin hizasına (y −10…−6) kondu. Kasa tabanı −12'de bittiği için arada iki
birimlik boşluk kaldı ve oyunda araç, aynı yere park etmiş *iki* araç gibi
göründü. Hiçbir test bunu yakalayamazdı; ekran görüntüsü yakaladı. Kızak
tabana dayandı (y −12…−8) ve gövde rengine boyandı.

## MrCrayfish seti

MrCrayfish'in araç modundaki kasa, helikopter, tarım araçları ve küçük
araçlar. Minibüs bilerek eklenmedi.

### Araç Kasası

Araç İstasyonu'nda üretilen araç artık eşya olarak değil, içinde o araç
olan bir **Araç Kasası** olarak çıkar. Kasanın ipucu içindekini söyler
("ATV (Kasada)"). Yere koyulan kasa ancak **İngiliz
anahtarıyla** açılır (atölyenin rot ayarı ve motor sehpası için kullandığı
aynı anahtar; dört demir külçeden, çalışma masasında yapılır).
Kasa gerçek bir ihracat sandığı gibi: üç kızaklı, forklift oyuklu bir palet;
çıtalarla çerçevelenmiş, çapraz destekli, köşeleri çivili çelik plakalı dört
yan; üstünde iki çıtalı tahta kapak. Açmak için:

- her sağ tık kapağı biraz daha kaldırır, dördüncüsünde kapak gider;
- yanlar bir buçuk saniyede yere yatar ve araç, kasanın yerinde durur;
- aracın çıkacağı yer doluysa kasa daha ilk tıkta "yer yok" der, açılmaz.

Kasayı kırınca içindeki araçla birlikte düşer, araç kaybolmaz.

### Helikopter

Helikopter'ün kendi biçimi var: burundan tavana tek eğimde çıkan, ortadaki
dikmede sivri birleşen iki parça ön camlı balon kabin, kabinin arkasında
rotor direğinin yuvarlak kaportası ve oradan daralıp ince bir kuyruk
konisine inen gövde. Kuyruk rotoru solda. Kabin, oturan oyuncunun kafası
tavana değmeyecek kadar yüksek.

Kızakları üstünde durur, yerde gitmez. **Zıplama** kolektifi
çeker ve dikine kalkar; havada **ileri/geri** rotoru eğer, o yöne uçar,
**sağ/sol** kuyruk rotoruyla olduğu yerde döner. Bırakınca yavaşça alçalır,
altındaki neyse üstüne konacak kadar yumuşak. Hızlanınca burnu düşer,
dönüşe yatar; bunu her taraf aynı görsün diye sürat ve dönüşten hesaplar.

Motor havada durursa rotor alttan gelen rüzgârla döner: daha hızlı ama
kontrollü iner, düz yere otorotasyon sadece kızakları biraz büker. Çok sert
ya da hızlı inmek her araçtaki gibi kazadır.

### Tarım

Tarım aracının ne yaptığı tanımındaki `implement` alanından gelir
(`seeder`, `fertilizer`, `mower`). Araç her yeni bloğa geçtiğinde o bloğun
sırasında, aracın genişliği kadar blok boyunca iş yapar:

| Araç | Ne yapar | Şartı |
|---|---|---|
| Ekim makinesi | Yükündeki ilk uygun tohumu (buğday, havuç, patates, pancar, kabak/karpuz çekirdeği...) boş sürülmüş toprağa eker | Bir traktöre takılı olmalı |
| Gübre serpme makinesi | Yükündeki kemik tozunu büyüyen ekinlere serper; kendinden bir blok geniş serper | Bir traktöre takılı olmalı |
| Çim biçme traktörü | Ot, eğrelti, çiçek, kuru çalı ve iki bloklu bitkileri biçer, düşeni çektiği römorkun yüküne koyar (yer yoksa yere bırakır) | Motoru çalışıyor olmalı |

Ekim makinesi ve gübre serpme makinesi römork gibi takılır: traktörün
arkasına koy ve boş elle tıkla. Yüklerini doldurmak için eğilip tıkla.

### Gidonlu araçlar

ATV ve jet ski tanımlarında `handlebars: true` var. Bunlarda kendiliğinden
direksiyon çizilmez, sürücü motorsikletteki gibi elleri gidonda, dizleri
içeride oturur, gidon da ön tekerlerin ortası (jet skide kendi ortası)
etrafında döner.

### Oturanlar araca bakar

Bir araçta oturanın gövdesi artık hep aracın baktığı yöne bakar, kafası
iki yana 105°'ye kadar döner (vanilya teknesindeki gibi). Önceden gövde,
binerken nereye bakıyorsan orada kalıyordu; dar araçlarda (çim biçme
traktörü, go-kart) bacak kaportanın yanından dışarı çıkıyordu.
