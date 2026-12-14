# TabWallDock

[English](README.md) · [Historie verzí](CHANGELOG.md)

**Druhý život staršího tabletu Blackview Tab 7 Pro jako nástěnného panelu pro Home Assistant.**

![Rám V0.10, servisní otvor a výřezy reproduktorů](images/V10_frame.png)

*Náhled STL verze V0.10. Rám i krabici do zdi jsem už vytiskl. Na ostré hrany jsem přišel právě díky výtisku.*

## Proč to vzniklo?

Doma jsem měl starší tablet a chtěl jsem ho využít jako ovládací panel pro Home Assistant u dveří. Kupovat nový chytrý panel, když už mám funkční tablet, mi moc nedávalo smysl.

Původně to měl být jednoduchý držák, přivést k němu napájení a hotovo. O několik verzí později mám vlastní krabici do zdi, magnetickou servisní krytku, odnímatelné horní lišty a dokonce variantu s radarem. Takže klasický projekt na jedno odpoledne. :D

Tablet se zasouvá shora. Po jeho vyndání můžu sundat magnetickou krytku a dostat se k elektronice, aniž bych musel odšroubovat celý držák. Těch šest šroubů drží wallmount na krabici, ne krytku.

## Proč je krabice hluboká 90 mm?

Chci k tabletu přivést jen jeden UTP kabel a napájet ho pomocí PoE to USB-C splitteru (5 V, až 3 A). V krabici bude splitter, Seeed XIAO ESP32-C3, konektory a kabeláž. Potřebuju tam taky trochu prostoru na manipulaci, abych při každé úpravě nemusel lovit kabely pinzetou.

Do volitelné horní lišty přijde 24GHz mmWave radar HLK-LD2410, anténou směrem do místnosti. Pomocí detekce přítomnosti v Home Assistantu bych chtěl probouzet displej, když někdo přijde k tabletu. Přidal jsem i vzduchové kanálky, honeycomb krytku a možnost osazení 40mm ventilátoru. Zatím chci zkusit pasivní chlazení a uvidím, jestli bude ventilátor vůbec potřeba.

## Kompatibilita

- **Tablet: Blackview Tab 7 Pro (10,1"), 241,3 × 160 × 8,9 mm.** Ne Tab 60 Pro ani univerzální držák na všechny desetipalcové tablety.
- Rám má nominální šířku 251,3 mm. Navrhoval jsem ho s ohledem na Bambu Lab X1C.
- Krabice: 80 × 149 × 90 mm, včetně žeber 83 × 152 × 90 mm.
- Aktuální revize: **V0.10 Alpha**.

## Kterou sadu mám vytisknout?

Vyber si jednu z 12 sestav. Každá složka obsahuje odpovídající rám naležato, krabici, horní lištu a pasivní honeycomb krytku (u magnetické lišty navíc dva kolíky). Odkaz pod obrázkem otevře složku příslušné sestavy. STL importuj jako samostatné objekty a rozlož je na potřebný počet podložek. Náhledy jsou ze skutečných STL, nikoliv ze sliceru Bambu Studio.

**Rám bych teď tiskl naležato s podporami.** Ve všech 12 sadách už je takhle otočený. Podpory zapni ve sliceru a po vychladnutí výtisku je opatrně vyloupni. Když se jim nechce ven, vezmi je po menších kouscích.

Já jsem rám tiskl na výšku s podporami. Tisk rámu naležato je zatím moje doporučení pro další pokus. U ostatních dílů jsem s tiskem naležato počítal už při návrhu.

### 01. M3 mosazné vložky / Čepy / Standard

![01. M3 mosazné vložky / Čepy / Standard](images/kit_01.jpg)

[Otevřít sadu 01](01_M3_Brass_Inserts/Tenons/Standard/)

### 02. M3 mosazné vložky / Čepy / Radar

![02. M3 mosazné vložky / Čepy / Radar](images/kit_02.jpg)

[Otevřít sadu 02](01_M3_Brass_Inserts/Tenons/Radar/)

### 03. M3 mosazné vložky / Magnety + kolíky / Standard

![03. M3 mosazné vložky / Magnety + kolíky / Standard](images/kit_03.jpg)

[Otevřít sadu 03](01_M3_Brass_Inserts/Magnets/Standard/)

### 04. M3 mosazné vložky / Magnety + kolíky / Radar

![04. M3 mosazné vložky / Magnety + kolíky / Radar](images/kit_04.jpg)

[Otevřít sadu 04](01_M3_Brass_Inserts/Magnets/Radar/)

### 05. M3 závit v plastu / Čepy / Standard

![05. M3 závit v plastu / Čepy / Standard](images/kit_05.jpg)

[Otevřít sadu 05](02_M3_Plastic_Thread/Tenons/Standard/)

### 06. M3 závit v plastu / Čepy / Radar

![06. M3 závit v plastu / Čepy / Radar](images/kit_06.jpg)

[Otevřít sadu 06](02_M3_Plastic_Thread/Tenons/Radar/)

### 07. M3 závit v plastu / Magnety + kolíky / Standard

![07. M3 závit v plastu / Magnety + kolíky / Standard](images/kit_07.jpg)

[Otevřít sadu 07](02_M3_Plastic_Thread/Magnets/Standard/)

### 08. M3 závit v plastu / Magnety + kolíky / Radar

![08. M3 závit v plastu / Magnety + kolíky / Radar](images/kit_08.jpg)

[Otevřít sadu 08](02_M3_Plastic_Thread/Magnets/Radar/)

### 09. Vruty / Čepy / Standard

![09. Vruty / Čepy / Standard](images/kit_09.jpg)

[Otevřít sadu 09](03_Self_Tapping_Screws/Tenons/Standard/)

### 10. Vruty / Čepy / Radar

![10. Vruty / Čepy / Radar](images/kit_10.jpg)

[Otevřít sadu 10](03_Self_Tapping_Screws/Tenons/Radar/)

### 11. Vruty / Magnety + kolíky / Standard

![11. Vruty / Magnety + kolíky / Standard](images/kit_11.jpg)

[Otevřít sadu 11](03_Self_Tapping_Screws/Magnets/Standard/)

### 12. Vruty / Magnety + kolíky / Radar

![12. Vruty / Magnety + kolíky / Radar](images/kit_12.jpg)

[Otevřít sadu 12](03_Self_Tapping_Screws/Magnets/Radar/)

### Volitelné díly a testy

- [Rámy na výšku](04_Optional_Parts/Upright_Frame_Alternatives) – pokud chceš tisknout jako já, vyměň rám ze sady za variantu se stejným uchycením a spojem horní lišty. Stačí vytisknout jeden rám.
- [Aktivní krytka s ventilátorem 40 mm](04_Optional_Parts/Active_Fan_Cover) nebo [plná krytka](04_Optional_Parts/Solid_Cover): nahrazuje pasivní krytku ze sady. Plná je pro test usazení, ne větrání.
- [Příslušenství](04_Optional_Parts/Accessories): montážní šablona, držák XIAO a držák teplotního čidla. Vyber podle toho, jakou elektroniku použiješ.
- [Testovací výtisky](05_Test_Prints): před tiskem celé sady si ověř magnety, polodrážku, šrouby, průchodky, horní lištu a vůle tabletu.

Servisní krytka je na magnety **ve všech sadách**. Volba Tenons/Magnets se týká pouze horní lišty. M3 závit v plastu a vruty používají stejnou geometrii krabice s pilotními otvory, ale rozdílné zahloubení hlav šroubů v rámu. Opakování STL je záměrné, aby každá sada byla kompletní. Geometrie V0.10 zůstala beze změny.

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

Na zkoušku rozměrů stačí PLA. Pro krabici s napájecí elektronikou doporučuju samozhášivý filament s doloženou klasifikací UL 94 V-0 při odpovídající tloušťce a podmínkách tisku. Tato klasifikace neznamená certifikaci vytištěné krabice ani vhodnost pro trvalou instalaci ve zdi.

Nejdřív vytiskni testy magnetů, polodrážky a uložení tabletu. Pro prototyp bych zkusil trysku 0,4 mm, vrstvu 0,2 mm a pět perimetrů. STL jsou jednotlivé tiskové díly, ne sestava ve společných souřadnicích.

Rám a servisní krytku používej společně z V0.10. Krabice je geometricky shodná s V0.8/V0.9. Starší revize jsou popsané v [historii změn](CHANGELOG.md), aby se ti nemotaly mezi aktuálními STL. Zdrojové CAD soubory ani STEP zatím nezveřejňuju.

## Stav projektu

Starší verzi rámu jsem vyzkoušel s tabletem. Ve V0.10 jsem zaoblil ostré hrany, upravil rohy a změnil tvar polodrážky. Celou poslední sestavu, skutečné tolerance, držení magnetů, pevnost, chlazení a podpory ještě musím ověřit v praxi. Pokud to někdo zkusí, budu rád za fotky a připomínky.

**Bezpečnost:** Tištěná krabice je experimentální prototyp pro nízké napětí, nikoliv certifikovaná elektroinstalační krabice. Nepoužívej ji pro síťové napětí, trvalou instalaci ve zdi ani uzavřené Li-ion články. Před servisem odpoj napájení.

## Licence

Zveřejněné STL a vlastní dokumentace jsou pod licencí [CC BY-NC 4.0](LICENSE). Při sdílení uveď autora, odkaz na licenci a případné změny. Komerční využití vyžaduje samostatný souhlas autora. Názvy výrobců uvádím pouze kvůli kompatibilitě.

---

Vytvořil **[Iron-panda666](https://github.com/Iron-panda666) aka Tomket aka Jiří Veselý** · 2026
