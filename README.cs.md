# TabWallDock

[English](README.md) · [Historie verzí](CHANGELOG.md)

**Druhý život staršího tabletu Blackview Tab 7 Pro jako nástěnného panelu pro Home Assistant.**

## Proč to vzniklo?

Doma jsem měl starší tablet a chtěl jsem ho využít jako ovládací panel pro Home Assistant u dveří. Kupovat nový chytrý panel, když už mám funkční tablet, mi moc nedávalo smysl.

Původně to měl být jednoduchý držák, přivést k němu napájení a hotovo. O několik verzí později mám vlastní krabici do zdi, magnetickou servisní krytku, odnímatelné horní lišty a dokonce variantu s radarem. Takže klasický projekt na jedno odpoledne. :D

Tablet se zasouvá shora. Po jeho vyndání můžu sundat magnetickou krytku a dostat se k elektronice, aniž bych musel odšroubovat celý držák. Těch šest šroubů drží wallmount na krabici, ne krytku.

## Proč je krabice hluboká 90 mm?

Chci k tabletu přivést jen jeden UTP kabel a napájet ho pomocí PoE to USB-C splitteru (5 V, až 3 A). V krabici bude splitter, Seeed XIAO ESP32-C3, konektory a kabeláž. Potřebuju tam taky trochu prostoru na manipulaci, abych při každé úpravě nemusel lovit kabely pinzetou.

Do volitelné horní lišty přijde 24GHz mmWave radar HLK-LD2410, anténou směrem do místnosti. Pomocí detekce přítomnosti v Home Assistantu bych chtěl probouzet displej, když někdo přijde k tabletu. Přidal jsem i vzduchové kanálky, honeycomb krytku a možnost osazení 40mm ventilátoru. Zatím chci zkusit pasivní chlazení a uvidím, jestli bude ventilátor vůbec potřeba.

## Kompatibilita

- **Tablet: Blackview Tab 7 Pro (10,1"), 241,3 × 160 × 8,9 mm.** Ne Tab 60 Pro ani univerzální držák na všechny desetipalcové tablety.
- Rám: nominální šířka 251,3 mm, navržený s ohledem na Bambu Lab X1C. Ověř dostupnou plochu a podpory ve sliceru.
- Krabice: 80 × 149 × 90 mm, včetně žeber 83 × 152 × 90 mm.
- Aktuální revize: **V0.10 Alpha**.

## Kterou sadu mám vytisknout?

Vyber si **jednu z 12 kompletních sad**. Každá obsahuje krabici, rám nastojato, horní lištu a pasivní honeycomb krytku. U lišty na magnety jsou navíc dva samostatné kolíky. Už žádné pátrání, co k čemu patří. :D

| Krabice / uchycení | Spoj horní lišty | Horní lišta | Složka sady |
| --- | --- | --- | --- |
| M3 mosazné vložky | Čepy | Standard | `01_M3_Brass_Inserts/Tenons/Standard` |
| M3 mosazné vložky | Čepy | Radar | `01_M3_Brass_Inserts/Tenons/Radar` |
| M3 mosazné vložky | Magnety + kolíky | Standard | `01_M3_Brass_Inserts/Magnets/Standard` |
| M3 mosazné vložky | Magnety + kolíky | Radar | `01_M3_Brass_Inserts/Magnets/Radar` |
| M3 závit v plastu | Čepy | Standard | `02_M3_Plastic_Thread/Tenons/Standard` |
| M3 závit v plastu | Čepy | Radar | `02_M3_Plastic_Thread/Tenons/Radar` |
| M3 závit v plastu | Magnety + kolíky | Standard | `02_M3_Plastic_Thread/Magnets/Standard` |
| M3 závit v plastu | Magnety + kolíky | Radar | `02_M3_Plastic_Thread/Magnets/Radar` |
| Vruty | Čepy | Standard | `03_Self_Tapping_Screws/Tenons/Standard` |
| Vruty | Čepy | Radar | `03_Self_Tapping_Screws/Tenons/Radar` |
| Vruty | Magnety + kolíky | Standard | `03_Self_Tapping_Screws/Magnets/Standard` |
| Vruty | Magnety + kolíky | Radar | `03_Self_Tapping_Screws/Magnets/Radar` |

**Příklad:** Pro mosazné vložky, čepy a radar stačí složka `01_M3_Brass_Inserts/Tenons/Radar`. Importuj STL jako samostatné objekty a rozlož je na potřebný počet podložek. Sada není předem připravená tisková podložka.

### Volitelné díly a testy

- `04_Optional_Parts/Flat_Frame_Alternatives`: odpovídající rám naležato místo rámu nastojato, netiskni oba.
- `04_Optional_Parts/Active_Fan_Cover` nebo `Solid_Cover`: náhrada pasivní krytky. Plná krytka je pro test usazení, ne větrání.
- `04_Optional_Parts/Accessories`: montážní šablona, držák XIAO a držák teplotního čidla.
- `05_Test_Prints`: testy magnetů, polodrážky, šroubů, průchodek, horní lišty a vůlí tabletu.

Servisní krytka je na magnety ve všech sadách. Volba Tenons/Magnets se týká pouze horní lišty. M3 závit v plastu a vruty sdílejí geometrii krabice, ale mají jiné zahloubení hlav v rámu. Opakování STL je záměrné. Geometrie V0.10 zůstala beze změny.

## Rozměry a tisk

| Součást | Nominální rozměr |
| --- | --- |
| Uchycení rámu | 6× M3 × 8 mm s nízkou válcovou hlavou DIN 7984, nebo vhodné zápustné vruty Ø3 mm |
| Otvory krabice | Ø4,2 × 7 mm pro vložky, Ø2,5 × 12 mm pro závit M3 × 0,5 nebo vruty |
| Magnety servisní krytky | 8× Ø6 × 1,96 mm (čtyři páry), kapsy Ø6,2 × 2,1 mm |
| Magnety horní lišty | 4× Ø2,5 × 1 mm a dva kolíky Ø2,5 × 10 mm |
| Čepy horní lišty | 2× 10 × 2,6 mm, nominální vůle 0,2 mm na stranu |
| Vůle krytky | 0,25 mm na stranu; otočení o 180° při správné polaritě magnetů |
| Větrání | Honeycomb 12 mm, přepážky 1,2 mm, 2× 35 × 3 mm přívod a 2× 30 × 3 mm odvod; bez filtru |
| Ventilátor | 40 × 40 mm, rozteč otvorů 32 × 32 mm |

### Doporučený materiál krabice

Na prototyp a kontrolu rozměrů stačí PLA. Pro krabici, ve které bude napájecí elektronika, bych ale doporučil samozhášivý (flame-retardant, FR) filament, ideálně s doloženou klasifikací UL 94 V-0 při odpovídající tloušťce a podmínkách tisku. Obyčejné PLA bych pro tento účel nepoužíval. Samotná klasifikace materiálu ovšem neznamená, že je vytištěná krabice certifikovaná nebo vhodná pro trvalou instalaci ve zdi.

Nejdřív vytiskni testy magnetů, polodrážky a uložení tabletu. Pro prototyp bych zkusil trysku 0,4 mm, vrstvu 0,2 mm a pět perimetrů. Ve sliceru zkontroluj podpory a stabilitu. STL jsou jednotlivé tiskové díly, ne sestava ve společných souřadnicích.

Rám a servisní krytku používej společně z V0.10. Krabice je geometricky shodná s V0.8/V0.9. Starší revize jsou popsané v [historii změn](CHANGELOG.md), aby se ti nemotaly mezi aktuálními STL. Zdrojové CAD soubory ani STEP zatím nezveřejňuju.

## Stav projektu

Starší verzi rámu jsem už vytiskl a vyzkoušel s tabletem. Ve V0.10 jsem upravil výlisky v rozích, ostré hrany a konturu polodrážky. Celou poslední sestavu, skutečné tolerance, držení magnetů, pevnost, chlazení a podpory ještě musím ověřit v praxi. Pokud to někdo zkusí, budu rád za fotky a připomínky.

**Stav nahrávání:** Balíček 12 kompletních sad je připravený. STL a náhled zatím nejsou v repozitáři; výše uvedené cesty odpovídají připravenému ZIPu.

**Bezpečnost:** Tištěná krabice je experimentální prototyp pro nízké napětí, nikoliv certifikovaná elektroinstalační krabice. Nepoužívej ji pro síťové napětí, trvalou instalaci ve zdi ani uzavřené Li-ion články. Před servisem odpoj napájení.

## Licence

TabWallDock by Tomket / Iron-panda666, 2026. Zveřejněné STL a vlastní dokumentace jsou pod licencí [CC BY-NC 4.0](LICENSE). Při sdílení uveď autora, odkaz na licenci a případné změny. Komerční využití vyžaduje samostatný souhlas autora. Názvy výrobců uvádím pouze kvůli kompatibilitě.
