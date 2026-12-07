# Rosišče jekla

Preprosta aplikacija za Android v slovenščini. Izračuna temperaturo rosišča iz temperature zraka in relativne vlažnosti, nato pa jo primerja s temperaturo jekla.

## Prenos aplikacije

[Prenesi APK](https://github.com/TomazLei/dew-point-calculator/releases/latest/download/rosisce-jekla.apk)

## Uporaba

1. Vnesi temperaturo zraka v °C.
2. Vnesi relativno vlažnost v odstotkih.
3. Vnesi temperaturo jekla v °C.
4. Po vnosu vseh treh meritev se rosišče izračuna samodejno. Za takojšen ponovni izračun pritisni **Izračun rosišča**.

Vrednost rosišča je izračunana z Magnusovo enačbo. Če je površina jekla pri rosišču ali hladnejša, aplikacija opozori na možnost kondenzacije. Vnosi temperature sprejemajo decimalno vejico ali piko.

## Odpiranje projekta

Odpri to mapo v Android Studiu in počakaj, da se projekt sinhronizira z Gradlom. Za prevajanje je potreben nameščen Android SDK za API 36.

V Windows PowerShellu lahko po namestitvi SDK-ja ustvariš APK z ukazom `.\gradlew.bat assembleDebug`. Datoteka APK bo v mapi `app/build/outputs/apk/debug/`.
