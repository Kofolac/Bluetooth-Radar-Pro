# Bluetooth Radar Pro

Nativní Android aplikace v Kotlinu + Jetpack Compose pro skenování Bluetooth Low Energy (BLE).

## Funkce
- BLE scan přes Android `BluetoothLeScanner`
- Živý seznam zařízení, RSSI, adresa a čas posledního zachycení
- Orientační odhad vzdálenosti z RSSI / TX Power
- Kruhový radar, kruhy dosahu a kompas telefonu (rotation vector)
- Spuštění/zastavení skenování a vymazání seznamu

## Důležité omezení přesnosti
BLE RSSI neposkytuje skutečný směr zařízení. Radar proto umisťuje body deterministicky pro vizuální přehled; jejich úhlová poloha není skutečný bearing. Vzdálenost je hrubý odhad a výrazně ji ovlivňují stěny, tělo, anténa a rušení. Přesné směrové zaměření vyžaduje hardware a technologii podporující direction finding / AoA/AoD, případně UWB.

## Sestavení
1. Otevři projekt v Android Studio (JDK 17).
2. Nech Gradle synchronizovat závislosti.
3. Připoj Android telefon s BLE a povol Bluetooth.
4. Spusť `app`.

Příkazové sestavení:
```bash
./gradlew assembleDebug
```
APK bude v `app/build/outputs/apk/debug/app-debug.apk`.

## Požadavky
- Android 8.0+ (minSdk 26)
- Android Studio / Android Gradle Plugin 8.7.3
- JDK 17

## Oprávnění
Android 12+ vyžaduje BLUETOOTH_SCAN a BLUETOOTH_CONNECT. Android 11 a starší vyžaduje pro BLE scan polohové oprávnění; podle verze Androidu může být nutné zapnout i systémovou polohu.

## Soukromí
Aplikace nepřenáší nalezená zařízení na server. Skenování probíhá lokálně v telefonu.
