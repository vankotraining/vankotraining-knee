# Codex · M0 · Vanko Training Mobile

Pracuj pouze po schválení M0 v samostatném privátním repozitáři `vankotraining/vankotraining-mobile`. Založ větev `feat/m0-android-progressor` z jeho aktuálního výchozího commitu. Pokud repo není připravené nebo bys musel měnit Knee, zastav zápis a uveď blokaci. Respektuj lokální AGENTS.md. Žádné automatické sloučení, publikace či placené služby.

## Zadání

Dodej offline instalovatelný Android proof of concept pro jeden Tindeq Progressor, bez údajů lidí. Výhradně prostředí Mobile. Výchozí technologie React Native, TypeScript strict, Expo s nativním buildem, react-native-ble-plx a expo-sqlite. Zkontroluj aktuální podporované verze a licence, zapiš je do lockfile. Expo Go nestačí. iOS zachovej jako schopnost výměny adaptéru, nic pro iOS nevydávej.

**Vstupy.** V `vankotraining/vankotraining-knee` čti pouze `project-control/mobile/README.md` a `BLE.md` z větve `docs/vanko-training-mobile-20261218` nebo z jejich schváleného nástupce. Zaznamenej SHA. [Stav](../PROJECT_STATE.md) a [produkce](../PRODUCTION_STATUS.md) jsou pouze kontext. [API](https://tindeq.com/progressor_api/) včetně Figure 1–3 a Table 1–2, [Android](https://developer.android.com/develop/connectivity/bluetooth/bt-permissions), [BLE](https://github.com/dotintent/react-native-ble-plx). Při rozporu v UUID, formátu nebo povoleném rozsahu zastav dotčený krok, nepředpokládej nedokumentované příkazy.

## Proveď postupně, WIP 1

1. **M0a · sestavení a replay.** App ID `cz.vankotraining.mobile.m0`. Povolený rozsah je základ projektu, BLE port, čistý dekodér, fake transport, záznam, SQLite, 3 jednoduché obrazovky, testy, návod a lokální build konfigurace. Nejdřív dolož kompatibilní nativní sestavení a automatické testy A2. Pokud chybí SDK, doplň ověřitelné offline testy a postup buildu, sestavení označ neověřené.
2. **M0b · transport.** Runtime oprávnění dle OS, BT off/deny a timeout. Scan → explicitní volba → connect → discovery → notify → ready. UUID `7e4e1701-1ea6-40c9-9dcc-13d34ffead57`, stejná přípona pro Data `7e4e1702` a Control `7e4e1703`. Serializuj jedno-bajtové 0x64 tare, 0x65 start, 0x66 stop a mimo měření 0x6F baterie. Tare bez zátěže, oddělená kontrola nuly. Bez 0x6E a DFU. Resp. kód, délka, little-endian. 0x00 uint32 mV, 0x01 float32 + uint32 µs, 0x04 vybití. Testuj `01 08 00 00 20 41 D4 30 00 00` → 10,0 RAW při 12 500 µs. `00 04 74 0E 00 00` → 3700 mV. Do doložení jednotky zobraz RAW. Zastav klinické převody při nejistotě.
3. **M0c · capture.** UUID před startem, neměnné bloky, potvrzovat průběžně nejpozději každých 500 ms při normálním zápisu. Ukládej všechny vzorky mimo React state. Monotónní příjem, čas senzoru pro osu, UTC pro začátek. Odděl graf 15–30 fps s min/max po pixelech od ukládání. Ukaž hodnotu, čas, pozorované Hz, mezery, stav baterie a výrazný Stop. Před startem kontroluj místo. Zruš odběry a ignoruj staré callbacky. Ztráta spojení, nesoulad rámce, přetížení fronty, pozadí nebo chyba zápisu nesmí vytvořit zdánlivě platné měření. Zajisti obnovu po pádu a lokální smazání. Limit 60 min. Propojení znovu jen s novým pokusem.
4. **M0d · důkaz.** Offline release APK s vloženým JS bundlem a odděleným interním podpisem, žádná tajemství ve zdrojích. Zkontroluj manifest, žádná síťová funkce ani telemetrie. Vrať cestu k artefaktu, SHA-256, verze, přesné příkazy buildu, instalace vedle Knee a testů. Připrav tabulku A1–A8 s konkrétními výsledky. Pokud chybí reálný hardware, předej APK a protokol, fyzické body označ NEOVĚŘENO.

## Akceptace a zastavení

Závazný návrh testů je [BLE.md, A1–A8](BLE.md). Zahrň replay 144 000 vzorků beze změny hashe, 10 cyklů, 5 reconnectů, známé zátěže, test grafu 3 × 60 s a 30 min, odezvu, offline restart, dvojí Stop a ztrátu napájení. Podmínky přijetí platí i při zeleném CI. Nesmí dojít ke skryté ztrátě dat. Odděl simulaci, fyzické důkazy a schválení.

**Stop rozsahu.** Žádné klientské údaje ani lidská měření, Supabase, Auth, síťová synchronizace, ZIP import, klinické metriky, Fmax, Repeaters, RFD, background capture, druhý senzor, změny Knee/Training/CLIENTS, migrace, release do obchodu nebo M1. Při riziku ztráty dat, neověřené jednotce, nekonzistentním formátu či potřebě změnit stack vrať minimální reprodukci a návrh rozhodnutí. Dokonči bezpečné nezávislé testy. Závěr obsahuje přesný SHA, diff, testy a chyby, artefakty, chybějící důkazy a jediný další krok.
