# Progressor · BLE a validace

**Ověřeno v dokumentaci 18. 12. 2026.** [Projekt](README.md) · [Stav](../PROJECT_STATE.md) · [Produkce](../PRODUCTION_STATUS.md). Žádný fyzický test v architektonickém běhu.

## 12. Co skutečně uvádí výrobce

[Progressor API](https://tindeq.com/progressor_api/) popisuje Bluetooth 5, vlastní BLE službu a Nordic DFU pro podepsaný firmware. DFU vynechat. [Srovnání modelů](https://tindeq.com/progressor-200-vs-500/) výslovně potvrzuje otevřené API u 200 i 500. Oba mají 80 Hz, specifikovanou přesnost 0,25 % plného rozsahu, tedy orientačně 0,5 a 1,25 kg na stupnici výrobce. Není to chyba v procentech aktuální síly ani přesnost času. Starší 150/300 jsou v [FAQ](https://tindeq.com/faq/). Parita GATT a firmware těchto modelů zůstává k ověření.

| [GATT](https://tindeq.com/wp-content/uploads/API-Figure1.png) | UUID | Vlastnost |
|---|---|---|
| Progressor | `7e4e1701-1ea6-40c9-9dcc-13d34ffead57` | Primary service |
| Data Point | `7e4e1702-1ea6-40c9-9dcc-13d34ffead57` | Notify |
| Control Point | `7e4e1703-1ea6-40c9-9dcc-13d34ffead57` | Write / Write without response |

**[Příkazy](https://tindeq.com/wp-content/uploads/API-Table1.png) a [rámování](https://tindeq.com/wp-content/uploads/API-Figure2.png).** Je-li vstup, po jednobajtovém opcode následuje délka a hodnota. U všech pěti uvedených příkazů vstup chybí, posílat samotný bajt. Preferovat potvrzovaný zápis. Potvrzení GATT neprokazuje ustálení nuly.

| Hex | Význam | Použití |
|---|---|---|
| 64 | Tare | Bez zatížení, poté změřit stabilitu nuly |
| 65 | Start | Souvislé měření 80 Hz |
| 66 | Stop | Zastavit před čtením baterie |
| 6E | Vypnutí | Dokumentováno, v M0 neodesílat |
| 6F | Baterie | Napětí v mV mimo měření |

**[Odpovědi](https://tindeq.com/wp-content/uploads/API-Table2.png) a [formát](https://tindeq.com/wp-content/uploads/API-Figure3.png).** Nejprve zapnout notifikace. Kód 1 B, délka 1 B, payload n B, číselné hodnoty little-endian. `00` vrací uint32 v mV, žádná doložená převodní křivka na %. `01` nese weight float32 a následně uint32 µs od začátku měření. `04` hlásí vybití před vypnutím. Uchovat částečný záznam.

**Co API nedokládá.** Tabulka uvádí weight bez výslovné fyzikální jednotky. [Neoficiální implementace](https://github.com/ForceBTEwithYou/DynamometerHolocron/blob/main/tindeq.py) podporuje hypotézu kgf. Nezaměnit se ZIP štítkem SI. Do ověření značit RAW. [Podmínky prodeje](https://tindeq.com/terms-of-sale/) ani stránka API neposkytly výslovnou licenci k redistribuci ukázkového kódu. Odkaz na Python ZIP existuje, obsah nebyl dostupný k ověření. Implementovat podle protokolu, před komerční distribucí potvrdit podmínky, značku a licenci knihoven.

## 13. Transport a čas

**Na telefonu.** Probudit tlačítkem, připojit uvnitř aplikace bez párování v systémovém nastavení. Při nabíjení nepoužívat. Krátký scan podle služby, není-li v reklamě, omezený scan a následná kontrola GATT. Při více kandidátech ruční volba a fyzické potvrzení, nikdy jen podle RSSI. Zelená LED značí probuzení, modrá spojení. Odpojené zařízení se dle API po 10 min nečinnosti vypíná. Nepředpokládat samovolné obnovení.

**Navržený stavový automat.** idle → scanning → connecting → discovering → subscribing → ready → taring → zeroCheck → armed → recording → stopping → finalized. ZeroCheck je krátké zkušební měření 65/66 mimo pokus. Jeden odběr na spojení, serializované příkazy, timeouty, generace spojení i pokusu, zrušení listenerů. Před novým startem ověřit klid po předchozím Stop. Opožděný rámec nesmí vstoupit do dalšího pokusu.

- Při ztrátě spojení, vybití, usnutí nebo opuštění foreground zastavit podněty, podle možností poslat Stop, uzavřít lokální prefix jako interrupted. Po pádu obnovit poslední potvrzené bloky. Nabídnout nové připojení, discovery, odběr, nulování a nový pokus. Nikdy automaticky nespojit dvě časové osy.
- [Android](https://developer.android.com/develop/connectivity/bluetooth/bt-permissions) 12+ vyžaduje runtime SCAN a CONNECT, bez ADVERTISE. Pro starší podporované OS řešit location při scan. Ověřit dopad neverForLocation. [iOS](https://developer.apple.com/library/archive/documentation/NetworkingInternetWeb/Conceptual/CoreBluetooth_concepts/CoreBluetoothBackgroundProcessingForIOSApps/PerformingTasksWhileYourAppIsInTheBackground.html) vyžaduje účel užití Bluetooth, ověřit fyzicky CoreBluetooth a návrat po suspend. M0 bez background režimu. [BLE knihovna](https://github.com/dotintent/react-native-ble-plx) je kandidát, nikoli důkaz kompatibility.
- Rámec musí odpovídat délce. Počítat se vzorky o 8 B. Násobky 8 B v jednom payloadu testovat jako hypotézu podle skutečného zachycení, neodhodit tiše další data. Neznámé rámce, nečíselné hodnoty a reset času označit. Bezpečné limity délek, paměti a doby. Záporný šum kolem nuly neodřezávat v raw.
- `Δt` nominálně 12 500 µs. Efektivní Hz = (n−1) × 10⁶ / (poslední−první µs). Ukládat Δt medián, p95, max, počet mezer nad 1,5 periody, nekladné kroky a odhad chybějících vzorků Σ max(0, round(Δt / perioda)−1). Bez sekvenčního čísla nejde dokázat přesnou ztrátu BLE paketů ani chybějící konec. Uvádět odhad, porovnat s délkou na telefonu.
- uint32 se při pokračujícím čítání přetočí po 4294,967296 s. Toto je aritmetická hranice, chování firmware neznámé. M0 omezit na 60 min s viditelným ukončením, přetečení simulovat. Zdrojový čas pro analýzu, monotónní hodiny telefonu pro podněty a příjem, UTC pro historii. Rozlišení µs neznamená přesnost µs.

## 14. Akceptace M0

**Následující prahy jsou návrh interních testů.** Výrobce negarantuje latenci, drift ani bezztrátovost. Výsledky zapisovat včetně chyb, modelu, známého FW, telefonu, verze OS, SHA, hashe APK, délky, počtu vzorků a důvodu ukončení. M0 přijmout jen po fyzické zkoušce a schválení.

| ID | Zkouška a navržené kritérium |
|---|---|
| A1 | Interně podepsané APK s vlastním ID se nainstaluje vedle Knee. Studený start a měření bez internetu, Metro a originální aplikace. Nulový síťový přenos, žádná identita, analytická služba, heslo nebo produkční konfigurace. |
| A2 | Automaticky ověřit TLV a známé hodnoty, chybné délky, NaN, duplicitní a opožděné vzorky, dávku, mezeru, reset, přetečení, low battery a stavový automat. Replay 30 min × 80 Hz → přesně 144 000 vzorků a shodný hash po otevření. |
| A3 | Na primárním Androidu a jednom identifikovaném senzoru 10/10 cyklů scan, připojit, tare, start, stop, odpojit bez pádu či dvojího odběru. Vyzkoušet zákaz oprávnění, vypnuté Bluetooth a obsazený senzor. Druhý telefon před širším pilotem. |
| A4 | Ověřit nulování a jednotku na bezpečné zkušební sestavě. Nula a dvě známé nenulové ustálené zátěže v rozsahu, každá 3×. Porovnat průměr stabilních 3 s s referencí i sekvenčně s původní aplikací po novém tare. Návrh tolerance vůči referenci ±0,25 % rozsahu plus nejistota reference, mezi dvěma měřeními ±0,5 % rozsahu plus nejistota změny sestavy. Zapsat odchylku, před testem potvrdit toleranci. Bez potvrzení žádné kgf/N ani M1. |
| A5 | 3 × 60 s a 1 × 30 min v popředí se zapnutým grafem. Každý běh 78–82 Hz, odhad chybějících ≤0,1 %, žádná neoznačená mezera, žádná mezera >100 ms v referenčním běhu, nulové ztráty mezi validním dekódováním a uložením. Překročení vyšetřit před přijetím. |
| A6 | Číslo i graf čitelné, zachovat špičky při decimaci. p95 od vstupu do callbacku po snímek ≤100 ms v release sestavení. Zvlášť při alespoň 20 změnách změřit externím videem se synchronní referencí odezvu síla → displej, pracovní p95 ≤200 ms. Bez reference je celková latence neověřená. |
| A7 | Odpojit během tahu, vypnout BT, přejít na pozadí, zabít proces, vyčerpat místo v simulaci. Po restartu zachován potvrzený prefix, žádné falešné complete. Při pádu za normálního zápisu ztráta nejvýš 1 s. Stop dvakrát bezpečný. Ověřit 5 obnovení s novým ID a detekci stale dat do 1 s. |
| A8 | Záznam po restartu vrátí stejný počet, pořadí, trvání, kvalitu a hash. Lze jej lokálně odstranit. Diagnostika bez osobních údajů. Ke schválení dodat APK, hash, postup, tabulku PASS/FAIL/NEOVĚŘENO a omezení. |

## 15. Co lze vyvodit ze signálu

**Latence a ztráty.** Protokol nepopisuje obnovu ztracených vzorků ani absolutní synchronizaci. Rozdíl nesynchronizovaných hodin nepoužívat jako latenci. Pro A6 snímat současně indikaci referenčního měřidla a telefon, definovat stejnou hranici náběhu, uvést frekvenci videa a zpoždění reference. Příjem, vykreslení a zápis měřit zvlášť. RSSI je orientační. Při překročení limitu zablokovat klinickou interpretaci dotčeného okna.

**Více zařízení.** Ověřit odděleně telefon se dvěma senzory a jeden senzor se dvěma centrálami. Pro druhý případ chybí záruka, proto originální aplikaci při vlastním měření odpojit. Dva senzory vyžadují vlastní fronty, explicitní označení L/P, společný mechanický podnět na začátku i konci, odhad offsetu a driftu a pokusy s výpadkem jednoho kanálu. Předem určit toleranci podle metriky. Pokud je nejistota větší než relevantní změna, povolit pouze oddělené výsledky.

### Validita M4

- **Časná RFD zůstane vypnutá.** Při 80 Hz má 50 ms jen čtyři intervaly, 100 ms osm. Interpolace nevrátí chybějící informace. [Maffiuletti et al., 2016](https://pmc.ncbi.nlm.nih.gov/articles/PMC4875063/) doporučují pro přesnou RFD alespoň 1 kHz. Čas k 95 % cíle a sklon křivky po 100ms vyhlazení v1 nejsou časná RFD.
- **Experimentální delší okna** např. 0–200 ms označit přesným názvem průměrného sklonu. Před klinickým použitím standardizovat klid, předpětí, polohu, fixaci, instrukci a náběh. Předem zamknout onset, filtr, okno, minimální počet pokusů, vyloučení protipohybu a mezer. Porovnat se synchronní referencí ≥1 kHz na stejném tahu. Posoudit bias, meze shody, test-retest, SEM, CV, ICC s intervaly a citlivost na posun o jeden vzorek. Kritéria vztáhnout k předem stanovené nejmenší užitečné změně. Samotná korelace nestačí.
- **Výdrž a izometrie** testovat po metrikách. Definovat čas v pásmu, povolenou dobu pod cílem, sklon únavy, integrál síly podle skutečných Δt a pravidlo ukončení. Mezeru v rozhodném okně nepočítat jako odpočinek. Zvlášť ověřit stabilitu nuly, teplotní drift a shodu při delším zatížení. [Studie síly v lezení](https://www.frontiersin.org/journals/sports-and-active-living/articles/10.3389/fspor.2022.838358/full) sama nepotvrzuje RFD ani validitu nového transportu.
- **Referenční aplikace** je komparátor pro jednotky, plateau a workflow. Dvě samostatné lidské kontrakce nejsou totožný vstup. Identitu algoritmů ověřovat stejnou digitální řadou, mechanickou přesnost nezávislou referencí.
