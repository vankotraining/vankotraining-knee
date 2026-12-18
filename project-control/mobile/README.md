# Vanko Training Mobile

**Návrh k rozhodnutí · 18. 12. 2026** · [Stav](../PROJECT_STATE.md) · [Produkce](../PRODUCTION_STATUS.md) · [Specifikace](../PROJECT_SPEC.md) · [BLE a akceptace A1–A8](BLE.md) · [Zadání M0](CODEX-M0.md)

## Jediný další krok

Rozhodnout o M0 pro Android, jeden Progressor a neosobní mechanickou zátěž. Bez sítě, klientů a klinických výstupů. Zatím žádné mobilní APK, žádný důkaz z hardware, žádné schválení implementace. Odhad 5–8 vývojářských dnů po zpřístupnění prostředí. Produkční Knee a jeho Android příjem ZIP zůstávají samostatné.

## Doporučení k posouzení

React Native, Expo s nativním sestavením, TypeScript, adaptér BLE a SQLite. Samostatný privátní repozitář až po schválení. Před grafem ověřit sestavení a replay. Měřicí data přijímat nezávisle na rychlosti displeje. Při ztrátě spojení ukončit pokus jako neúplný, nový pokus vyžaduje novou kontrolu nuly.

```mermaid
flowchart TD
  B["Progressor"] --> M["Mobile · lokální záznam"]
  M --> Q["Kontrola kvality"]
  Q -->|M1 a dále| C["Společná analytika"]
  Z["Web · ZIP adaptér"] --> C
  C --> R["Výsledek a kontrola klienta"]
  R -->|Mobil až v M2| S["Ověřený zápis a read-back"]
  S --> K["Knee · historie"]
```

## Hranice a pořadí

| Krok | Vstup a výstup | Podmínka pokračování |
|---|---|---|
| M0 | [API výrobce](https://tindeq.com/progressor_api/) → offline Android APK | [A1–A8](BLE.md) včetně fyzické zkoušky a schválení |
| M1 | Fmax, poloha, P/L, opakované pokusy a místní historie | Metodika špičky předem schválená, parita se [stávajícími výpočty](../../src/lib/knee-metrics.ts) |
| M2 | Přihlášení, explicitní klient, dev synchronizace párového testu | Shoda historie s Knee, kontrola práv a archivu, retry bez duplicity |
| M3 | Repeaters, práce a pauzy, série, % MVC nebo absolutní cíl, obraz a zvuk | Shoda jednotek, příznaků, reportů a metrik mezi replay a ZIP |
| M4 | Výdrž, časová validita, senzory a restart fronty | Samostatně doložená validita každé metriky a časové osy |
| M5 | Historie, Training, CLIENTS, Clinical Map a klientský přístup | Začít pouze oprávněným čtením přes explicitní identitu |

Při nesplnění podmínky zastavit přechod do další fáze. Každý následný krok vyžaduje úzké zadání, povolené soubory a důkaz. Produkt a metodiku schvaluje vlastník. Mobile vlastní transport a záznam, Knee společné výpočty a reporty. Nevytvářet druhý registr osob, kopii klinické historie ani druhou implementaci metrik.

## Kontrakt sdílení

- Oddělit [parser ZIP](../../src/lib/tindeq-browser.ts) od čistých funkcí po zachycení referenčních výstupů. Porovnat [syntetické fixtures](../../src/lib/tindeq-test-fixture.ts) na webu a telefonu včetně kg, N, lb, SI, jednostranného a neúplného záznamu. Zachovat historii, verze a pravidla [reportu](../../src/lib/tindeq-report.ts).
- BLE nepředstírá ZIP. Uchovat odděleně identitu měření, čas senzoru, vstupní jednotku, verze, účel a kvalitu. Bez explicitního přiřazení a potvrzení se nic neodesílá. [ADR 0001](../decisions/0001-foundational-architecture-and-data.md) nadále vylučuje cloudové ukládání původního signálu.
- Pro budoucí UI držet pořadí připojení, klient, typ, protokol, měření, kontrola, historie a nastavení. M0 používá jen připojení, anonymní záznam a lokální kontrolu.

## Evidence a vydání

Jeden implementační úkol současně. Každý krok samostatnou větví a malým PR. Evidovat nezávisle návrh, implementaci, automatické testy na SHA, distribuci konkrétního buildu, fyzické měření a uživatelskou akceptaci. Release pouze po schválení. Při regresi zastavit distribuci a obnovit předchozí funkční kód v kompatibilním sestavení bez ztráty lokální fronty.

Při pokračování načíst tento stav a rozdíl od posledního ověřeného SHA. Vývojovou infrastrukturu před zápisem ověřit podle [operations](../operations.md). Do veřejných podkladů nepatří údaje klientů, interní odkazy, klíče, technické logy s identifikátory ani detailní rozbor oprávnění.
