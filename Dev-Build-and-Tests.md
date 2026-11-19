# Derleme, testler ve sıradakiler

> Geliştirici notları (Türkçe). Oyuncu rehberi: [Home](Home) · Tüm notlar: [Developer Notes](Developer-Notes)

## Derleme

ModDevGradle 2.0 ve NeoForge 21.1; derleme hedefi Java 21. Bu makinede:

```bash
JAVA_HOME=/Library/Java/JavaVirtualMachines/zulu-26.jdk/Contents/Home ./gradlew build
```

Dev istemcisini çalıştırmak:

```bash
JAVA_HOME=/Library/Java/JavaVirtualMachines/zulu-26.jdk/Contents/Home ./gradlew runClient
```

## Testler

İki tür test var:

- **Sunucu gametest'leri** — [`CarMachineTests`](https://github.com/Trossty/overthought-vehicles/blob/main/src/gametest/java/me/trossty/car/test/CarMachineTests.java),
  39 gerçek iddia: pompa kulesi petrol çeker, rafineri 1:1 kırar ve katran
  bırakır, arıtıcı her birimi temizler, kablo enerji taşır ve parlar, akü
  yalnız önünden verir, şarj direği elektrikli aracı doldurur, OBD en kötüyü
  öne koyar, asfalt kar gibi katmanlanır, boya çizer/döndürür/siler, tablet
  eşleşir ve menzil dışında sinyali keser, ham yakıt hacimce karışır…
  Hepsi modun boş şablonu `overthought_vehicles:empty` üzerinde koşuyor.

  ```bash
  ./gradlew runGameTestServer
  ```

- **Fotoğraf testi** (`CarPhotoTest`) gerçek istemciyi açar, düz bir yaratıcı
  dünyada sahneleri kurar, her birinin fotoğrafını
  `build/run/photo/screenshots/` altına çeker ve kapanır. NeoForge'da Fabric'in
  istemci test API'si olmadığından sahneleri `PhotoHarness` sürüyor. Daha önce
  bakılmış sahneler atlanır; hepsi ya da yalnız seçilenler:

  ```bash
  ./gradlew runPhotoClient -Pcar.photo.all=true
  ./gradlew runPhotoClient -Pcar.photo.scenes=pumpAndLift,blockGallery
  ```

## Sırada ne var

Henüz yapılmadı, MrCrayfish'te olan katmanlar:

- **Daha fazla araç tipi** — yarış arabası (Mustang)
  eklendi; yeni bir araç artık `tools/GenVehicles.java`'da bir yöntem ve bir
  tarif dosyası demek
- **MrCrayfish'ten kalanlar** — hız rampaları (boost pad); minibüs bilerek
  yok
- **Ertelenenler** ([GELISTIRME.md](https://github.com/Trossty/overthought-vehicles/blob/main/GELISTIRME.md)'de nedenleriyle):
  arıtıcının 2×2 yapılması, iki istemcili çok oyunculu test, EMI/REI tarif
  gösterimi, WTHIT ve Create uyumunun oyun içinde denenmesi
