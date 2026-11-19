# Elektrik, teşhis ve yol

> Geliştirici notları (Türkçe). Oyuncu rehberi: [Home](Home) · Tüm notlar: [Developer Notes](Developer-Notes)

## Elektrik, teşhis ve yol

[GELISTIRME.md](https://github.com/Trossty/overthought-vehicles/blob/main/GELISTIRME.md)'deki listenin uygulanan kısmı. Her madde bir
gametest ile korunuyor (`./gradlew runGameTestServer`, şu an 39 test).

### Akü bankası ve şarj direği

- **Akü bankası** 200 000 E tutar, tick başına 500 alır/verir. Yalnızca
  **önünden** verir, diğer beş yüzünden yalnızca alır: arkasına jeneratör
  hattı, önüne tüketici hattı bağlanır, enerji geri sızmaz. Önündeki dört
  çubuk dolulukla yanar; kırınca şarjı eşyada kalır (ipucunda yazar),
  komparatör doluluğu okur.
- **Şarj direği** kablodan beslenir ve 3,5 blok içindeki en yakın elektrikli
  aracı tick başına 200 E ile doldurur; şarj ederken ekranı ve lambası yanar.
  Benzinli araca dokunmaz.

### Elektrikli araç

Motor tezgâhında / serviste motorun dokuzuncu türü **elektrik motoru**. Takılınca
depo aküye döner (yakıt kapağı yok, bidon "dolum ağzı yok" der), buji, hava
filtresi, yağ filtresi ve egzoz teşhiste aranmaz, ses elektrik vınlamasına
geçer. Devir sınırı 4500.

### Kilometre, aşınma ve OBD tableti

- Araç sürüldükçe **sayaç** blok blok artar **kiloblok** cinsinden (1 kb = 1000 blok,
  iki ondalıklı: 57 blok `0.06 kb`), kayıtta saklanır. Yalnızca tekerlekler yerdeyken sayar. 50 000 bloğa kadar her parça %50'ye varan oranda daha hızlı aşınır;
  yarı ömrünü bitirmiş bir parça kendi başına %25 daha hızlı gider. Servisi
  ertelemek servisin kendisinden pahalıya gelir.
- **OBD tableti** gerçek bir atölye tableti gibi **3B**: kalın gövde, turuncu
  kauçuk köşe tamponları, arkasında kamera, tutma bandı ve teşhis kablosunun girişi. Envanterde,
  yerde ve çerçevede katı bir model; üçüncü şahısta ekranı oyuncuya dönük
  tutulur.
- Tablet sohbete yazmaz: elde **harita gibi** tutulur (öbür el boşsa
  iki elle, aşağı bakınca kalkar). Ekranı aracı canlı okur: model adı,
  kilometre, yakıt, yakıt/şarj, kaporta ve motor ısısı çubukları, altında
  arıza kodları en kötüsü önde — kritik kırmızı, uyarı turuncu, tavsiye sarı;
  sığmayanlar "…ve N tane daha".
- Tablet bir araca tutulunca o araçla **eşleşir** ve 32 blok içinde onu okur;
  araca binince her zaman bindiğin aracı okur. Eşleşme yoksa ya da araç
  uzaktaysa ekranda "Eşleşmiş araç yok" / "Sinyal yok" yazar. Ekran
  karanlıkta da parlar.
- Kodlar gerçekçi: P0420 egzoz, C0040 fren balatası, P0217 hararet, P0172
  kirli yakıt, P2181 radyatör, P2600 devirdaim, P0128 termostat, P0087 yakıt
  pompası, P0201–P0208 enjektör, P0351–P0358 bobin, C0070 kaliper, C0545
  rotil, B1001–B1004 kaporta (ön, arka, sol, sağ)… Okuyucu yüzde söylemez; bir sensörün sınır
  dışına çıktığını bilir, kaç milim balata kaldığını değil.

#### Köşe ve silindir başına aşınma

Lastik, kaliper, balata, disk, amortisör ve rotil her tekerlekte; buji, bobin
ve enjektör her silindirde ayrı aşınır (`PartPositions`). Servis ekranı ve işaret takımı setin ortalamasını
gösterir, nişan ipucu tek tek köşeleri (`SÖ 82  SğÖ 80 …`, bujide `1 90  2 88`).

- Önden frenleme işin çoğunu yapar: ön balatalar ~1.4, arkalar ~0.6 payla
  aşınır. Her kaliper biraz farklı tutar (araca özgü ±%12).
- Kotu bozuk aracın ön lastikleri, inik lastik kendisi, conta yanığının iki
  silindirindeki bujiler daha hızlı gider.
- Bir köşesi zayıf fren, frenlerken aracı **güçlü tarafa çeker**; yorgun bir
  amortisör düz yolda kendi tarafına.
- Lastik takarken yeni lastik **kendi köşesine** gider, diğerleriyle ortalanmaz.
- V6/sıralı altı 6, V8 8 buji ister.

#### Birden çok olası sebep

Bazı kodlar parçayı değil belirtiyi gösterir; tablet altına "Olası: …" yazar:

| Kod | Anlamı | Olası |
|-----|--------|-------|
| P0301–P0308 | O silindirde tekleme | Buji, bobin, enjektör, motor (kompresyon); dizelde enjektör, motor |
| P0300 | 3+ silindirde rastgele tekleme | Buji, bobin, enjektör, motor |
| P0730 | Vites oranı hatalı (kaçırma) | Şanzıman, debriyaj |
| C0045 | Fren titremesi (köşe) | Disk, balata |

C0040/C0750/C0690 en kötü köşeyi adıyla söyler. Ayırmak oyuncunun işi:
bobin ve enjektör kendi devre kodunu da (P035N, P020N) yanına düşürür;
bujileri sökünce kompresyon ölçer contanın iki silindirini, eğik supaplı ya da
segmanı bitmiş silindiri gösterir; kompresyonu tamam ama teklerse bujidir.

#### Sökmeden görünmeyen aşınma

Bir parçanın üstüne başka parça takılıysa aşınması **görünmez**: servis
ekranında `?`, işaret plakasında `?`, ipucunda "Görünmüyor: önce X sökülmeli".
Debriyaj şanzıman ve şaft çıkmadan, motor bujiler çıkmadan görülmez. Balata
ve disk için bir tekerleği sökmek yeter (disk balatanın arkasından görünür).

### Yakıt kalitesi

Rafineri, ürün deposunda ham benzin ya da ham dizel varken yuvasındaki bidonu
da doldurur; bidon **ham** diye işaretlenir (ipucunda kırmızı). Araç ham
yakıtla çalışır ama depo karışımı hacimce izler: tamamen ham bir depoda motor
3 kat, bujiler 4 kat hızlı aşınır. Pompa ham bidonu kabul etmez; hidrojenle
arıtıcıya tutulan ham bidon onun giriş deposuna boşalır. Depo boşalınca
kirlilik de sıfırlanır.

### Asfalt ve yol boyası

Rafineri ham petrolü her kırışında **katran** bırakır (ekranında bidonun
altındaki yuva; huniyla çekilebilir). Tarif: ortada katran, köşelerde çakıl,
kenarlarda kum → 16 asfalt.

- **Kar gibi serilir.** Her asfalt 1/8 blok yüksekliğinde bir katman;
  asfaltın üstüne tekrar koyunca kalınlaşır, 8 katman tam blok olur. Böylece
  yokuş, aracın tırmanabileceği basamaklarla yapılır. Kırınca kaç katmansa o
  kadar asfalt düşer.
- **Yol boyası** dört renkte gelir: beyaz, sarı, kırmızı, mavi (demir külçesi
  + 2 boya). Asfalta sağ tıklayınca seçili işareti, baktığın yöne doğru çizer.
  Aynı işarete tekrar tıklamak onu 90° döndürür (virajlar ve oklar için).
  **Havaya sağ tıklamak** (ya da eğilip herhangi bir yere) **işaret menüsünü**
  açar: her işaret, kutunun renginde boyanmış küçük bir asfalt karesi olarak
  görünür. Tıkla, ya da 1–9 tuşları / oklar + Enter ile seç; seçili olan
  kutunun renginde çerçevelenir, altında kalan boya yazar.
- İşaretler: kesik çizgi, düz çizgi, çift çizgi, kenar çizgisi, viraj, dur
  çizgisi, yaya geçidi, ileri ok, sola ve sağa dönüş okları, park (P),
  tarama. İlk seçenek **"Sil"**: işareti kazır ve boya harcamaz.
- Bir kutu 128 işaret çizer; döndürmek ve silmek boya harcamaz. Boyalı bir
  bloğa katman eklenince işaret yeni yüzeye çıkar.
- Asfalt üstünde lastik ve direksiyon kutusu %40 daha yavaş aşınır.

### Ayar dosyası

`config/overthought_vehicles.json` ilk açılışta yazılır:

| Anahtar | Varsayılan | Ne yapar |
|---|---|---|
| `partWear` | 1.0 | Bütün parça aşınmasının çarpanı |
| `fuelUse` | 1.0 | Yakıt tüketimi çarpanı |
| `generatorOutput` | 1.0 | Jeneratör çıkışı çarpanı |
| `cableRate` | 250 | Kablonun tick başına taşıdığı E |

### Uyumluluk

- **Jade** kuruluysa araca bakınca yakıt/şarj, kaporta, en kötü parça ve
  kilometre görünür. Bağımlılık yalnızca derleme için (`compileOnly`);
  Jade yoksa eklenti hiç yüklenmez.
- Yakıtlar `c:` ortak etiketlerinde (`c:crude_oil`, `c:diesel`,
  `c:gasoline`, `c:fuels/…`): başka modların boruları tanır.
- EMI/REI: rafineri/arıtıcı tarif değil
  makine olduğu için şimdilik eklenmedi.

### Kablo ışığı ve lambalar

Kablo, tick başına 50 E'den fazla taşırken bakır çekirdeğinde ince bir
çizgi parlar, durunca söner (10 tick'te bir bakılır, komşular önbellekte).
Jeneratör, arıtıcı, pompa kulesi ve şarj direğinin lambaları çalışırken
karanlıkta da yanar.
