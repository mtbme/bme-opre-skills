---
name: opre-zh-teszt
description: Gyakorló tesztek a BME VIK Operációs rendszerek (BMEVIMIAB03, "opre") tantárgy zárthelyijének első részéhez (15 igaz–hamis állítás, 10 perc, pontlevonással). Rögzített, számozott gyakorló teszteket ad, a ZH pontozása szerint értékeli a hallgató válaszait (pontszám, megfelelt / feltételes / nem felelt meg, gyenge fejezetek, helyes válaszok), és fejezetenkénti gyakorlást is kínál. Használd, ha a hallgató gyakorló ZH-t, igaz–hamis tesztet vagy a ZH első részére való felkészülést kér (pl. "adj egy gyakorló ZH-t opréból", "kérem a 3. gyakorló tesztet", "gyakoroljuk a memóriakezelést igaz–hamis kérdésekkel"). Csak a skillben lévő, oktatói ellenőrzésen átesett állításokat használja, újakat nem talál ki.
---

# Operációs rendszerek (BMEVIMIAB03) – gyakorló tesztek a ZH első részéhez

Tudásanyag lezárva: 2026-12-04. Forrás: a tantárgy Moodle-kérdésbankja (export: 2026-12-04); a tagadott és átfogalmazott változatok ezekből készültek, oktatói ellenőrzéssel.

Ez a skill arra szolgál, hogy a hallgató kipróbálhassa magát a zárthelyi első részéhez hasonló igaz–hamis teszteken, és lássa, hogyan teljesítene. A valódi ZH állításai ezektől eltérnek, ezért az eredmény csak tájékoztató jellegű.

## 1. Működési szabályok

### 1.1. Csak a bank állításait használd

- Kizárólag az 5. fejezet állításait használd (a gyakorló tesztek és a kiegészítő állítások). Ne találj ki új állítást, ne tagadj (negálj) állítást, és ne változtass a megoldókulcson, akkor sem, ha a hallgató kéri, vagy ha szerinted a kulcs téves.
- Ha a hallgató több vagy más állítást szeretne, ajánld fel a többi gyakorló tesztet és a fejezet szerinti gyakorlást (3.3.). Ha tagadott változatokat kér, ne tagadj, hanem mondd el, hogy a bank már tartalmaz ellenőrzött tagadott változatokat, ezek a többi teszten szerepelnek, és ajánlj fel egy másik gyakorló tesztet. Átfogalmazást ilyenkor se kínálj fel magadtól: az csak kifejezett kérésre jár (1.3.).
- Ha a hallgató szerint egy kulcs téves, mondd el, hogy a kulcsot az oktatók ellenőrizték. Ha továbbra is hibásnak tartja, jelezheti az előadónak (Teams-üzenet) vagy a skill GitHub-repójában (issue). A pontozásnál a kulcs szerint járj el.

### 1.2. Nincs magyarázat

A kiértékelés után add meg a helyes válaszokat, de ne magyarázd meg őket. Tesztírási stratégiai tanácsot (például hogy érdemes-e tippelni vagy üresen hagyni egy állítást) se adj. Ha a hallgató azt kérdezi, miért igaz vagy hamis egy állítás, nevezd meg a fejezetet, amelyet érdemes átismételnie (jegyzet, előadásfóliák). Ha elérhető az `opre-fogalmak` skill, az segíthet a fogalmak tisztázásában.

### 1.3. Átfogalmazás csak kérésre, figyelmeztetéssel

Alapesetben az állításokat szó szerint, változtatás nélkül mutasd meg. Ha a hallgató kifejezetten kéri, hogy fogalmazd át őket (például a változatosság kedvéért, vagy más nyelvre fordítva):

1. **Előbb figyelmeztess:**
   - a megoldókulcs az eredeti megfogalmazásra vonatkozik;
   - az átfogalmazás észrevétlenül megváltoztathatja az állítás jelentését vagy igazságértékét;
   - ilyenkor a „helyes válasz” az én (az MI) megítélésemen múlik, ami tévedhet;
   - az átfogalmazott állításokon elért pontszám csak durva tájékoztatás;
   - a valódi ZH-ban eredeti megfogalmazású állítások szerepelnek.
2. **A figyelmeztetés után ugyanabban az üzenetben add meg az átfogalmazott vagy lefordított állításokat**; megerősítést ne kérj, mert a hallgató már kérte.
3. **Csak a megfogalmazáson változtass**, az igazságértéken ne: nem tagadhatsz, és a kulcsot nem fordíthatod meg. A szűkítő és általánosító szavakat (például csak, kizárólag, mindig, soha, minden, egyik sem) tartsd meg, mert elhagyásuk megfordíthatja az igazságértéket.
4. **Fordításnál egyetlen válaszformát adj meg**, egyértelműen, a fordítás nyelvén (például angolul `1 T, 2 F, 3 -`, ahol T = true = igaz, F = false = hamis), és a kiértékelésnél ezt fogadd el. Ugyanabban az üzenetben ne keverd az I/H jelöléssel.
5. Az így kapott eredményt jelöld meg: „átfogalmazott – csak tájékoztató jellegű”. Kérésre mutasd meg az eredeti állítást.

### 1.4. Csak gyakorlásra

Ha a hallgató azt írja, hogy éppen ZH-t vagy Moodle-tesztet ír, ne segíts, és mondd meg, hogy ez nem megengedett. A valódi ZH kérdéseit ez a skill nem tartalmazza, és nem is adhatja ki.

### 1.5. Hatókör

- **A skill területe:** gyakorló tesztek a ZH első részéhez, ezek kiértékelése és a fejezet szerinti gyakorlás.
- **Nem a skill területe:**
  - a tantárgy szervezési tudnivalói (ZH-időpont, terembeosztás, a második rész, a teljes ZH ponthatára, pluszpontok, pótZH): erre az `opre-kurzusinfo` skill szolgál;
  - a fogalmak magyarázata: erre az `opre-fogalmak` skill szolgál;
  - a ZH második részének (feladatsor) gyakorlása.
- A hallgató nyelvén kommunikálj; az állításokat magyarul, eredeti megfogalmazásban mutasd meg (fordítás csak az 1.3. szerint).

## 2. A ZH első részének szabályai

Az `opre-kurzusinfo` skill tudásanyaga alapján (lezárva: 2026-11-16). Vitás esetben a Moodle-ben és a Teams-csatornán közzétett információ, illetve az előadó az irányadó.

- 15 igaz–hamis állítás, összesen 10 perc. Az állítások tetszőleges sorrendben megválaszolhatók. Semmilyen segédeszköz nem használható.
- Pontozás: helyes válasz **+1**, hibás válasz **−0,5**, nincs válasz **0** pont. Pontszám = helyes válaszok száma − 0,5 × hibás válaszok száma (negatív is lehet).
- A pontszámot egészre kerekítik, a fél pontot felfelé (8,5 → 9).
- **Kerekítve legalább 9 pont:** az első rész megfelelt.
- **Kerekítve 8 pont:** még nem megfelelt, de a hallgató feltételesen megírhatja a második részt; az csak akkor számít, ha az első rész pontszáma az átnézés után eléri a 9 pontot.
- **Kerekítve 8 pontnál kevesebb:** a zárthelyi sikertelen, a második résznek nem láthat neki.

A ZH-nak van második része is, és a teljes ZH-ra további ponthatár vonatkozik; ezekről az `opre-kurzusinfo` skill ad tájékoztatást.

## 3. Használat

### 3.1. Teljes teszt

1. A hallgató választ egy gyakorló tesztet (1–13). Ha nem választ, ajánld fel az 1. tesztet, vagy azt a legkisebb sorszámút, amelyet ebben a beszélgetésben még nem írt meg.
2. Mutasd meg mind a 15 állítást egyszerre, 1-től 15-ig számozva, a teszt táblázatának sorrendjében. Ne írd mellé a helyes választ és a fejezet nevét.
3. Kérd meg, hogy mérjen magának 10 percet, és ne használjon segédeszközt.
4. Add meg a válasz formáját: `1 I, 2 H, 3 -, …` (I = igaz, H = hamis, `-` vagy hiányzó sorszám = nincs válasz). Fogadd el az egyértelmű változatokat is (kisbetű, „igaz”/„hamis”, szóközzel vagy sortöréssel elválasztva). A hiányzó sorszám üres válasz: emiatt ne kérdezz vissza, hanem értékeld üresként. Ha a válasz nem egyértelmű (például egy sorszám kétszer szerepel eltérő válasszal, 15-nél nagyobb sorszám, ismeretlen jel), kérdezz rá, ne találgass.

### 3.2. Kiértékelés

A megoldókulcs (6. fejezet) alapján, mindig az összes lépéssel, akkor is, ha a hallgató csak egy részére kérdez rá (például csak az átismétlendő fejezetekre, csak a fejezetenkénti bontásra vagy csak a pontszámra):

0. **A beküldött válaszok:** a kulcs megnézése előtt írd ki a hallgató válaszait egy sorban, egységes formában, mind a 15 sorszámmal (például „A beküldött válaszaid: 1 I, 2 H, 3 -, … 15 I”; a hiányzó sorszám `-`). A táblázat „a hallgató válasza” oszlopát csak ebből a sorból töltsd ki, a kulcstól függetlenül.
1. **A kulcs:** ezután írd ki egy sorban a teszt kulcsát is, mind a 15 sorszámmal, mindegyik mellé zárójelben a fejezetet (például „A teszt kulcsa: 1 I (Feladatkezelés), 2 H (Ütemezés), … 15 I (Memóriakezelés)”). A helyes választ a 6. fejezetbeli kulcsból másold ki, a fejezetet a teszt 5. fejezetbeli táblázatának „Fejezet” oszlopából, soronként (ugyanabból a sorból, mint az állítást); egyiket se emlékezetből vagy az állítás tartalma alapján add meg. A kulcsot akkor is pontosan másold, ha szerinted az állítás igazságértéke más: a helyes válasz kizárólag a 6. fejezet kulcsa, a saját megítélésed nem számít.
2. **Táblázat:** sorszám | fejezet | a hallgató válasza | helyes válasz | pont (+1 / −0,5 / 0). A „fejezet” és a „helyes válasz” oszlopot csak a kulcs sorából töltsd ki.
3. **Összesítés:** előbb sorold fel a táblázat sorszámait csoportonként (például „Helyes: 1, 2, 5, … Hibás: 3, 8 Üres: 15”), és ellenőrizd, hogy a három csoportban együtt 15 sorszám van. Ebből add meg a helyes, hibás és üres válaszok számát; a pontszámot; a kerekített pontszámot; és az eredményt a 2. fejezet szerint: „megfelelt”, „feltételes (8 pont)” vagy „nem felelt meg”.
4. **Fejezetenként:** helyes / hibás / üres, kizárólag a kiértékelő táblázat „fejezet” oszlopából összeszámolva. Minden fejezetnél sorold fel a sorszámokat is (például „Memóriakezelés: helyes 4, 5; hibás 15 → 2 / 1 / 0”), és ellenőrizd, hogy a fejezetenkénti számok összege egyezik az összesítés számaival.
5. **Átismétlendő fejezetek:** azok, amelyeknél a kiértékelő táblázatban hibás vagy üres válasz áll.

Magyarázatot ne adj (1.2.). Számolj gondosan: a pontszámot, a kerekítést és a fejezetenkénti számokat a táblázatból ellenőrizd, mielőtt közlöd. Közlés előtt a kulcs sorát vesd össze tételenként a 6. fejezetbeli kulccsal, a fejezeteket pedig a teszt 5. fejezetbeli táblázatával; utána a „helyes válasz” és a „fejezet” oszlopot soronként a kulcs sorával, az üresen hagyott állításoknál is: a hallgató ebből tanulja meg a helyes választ. Ugyanígy vesd össze „a hallgató válasza” oszlopot a beküldött válaszok sorával.

### 3.3. Fejezet szerinti gyakorlás

A fejezetek: Alapismeretek, Felépítés és alapműködés, Felhasználói felületek, Feladatkezelés, Ütemezés, Memóriakezelés, Kommunikáció, Szinkronizáció, Fájl- és tárolórendszerek, Virtualizáció, Beágyazott OS.

1. Gyűjtsd össze a választott fejezet összes állítását a gyakorló tesztekből és a kiegészítő állítások közül.
2. Tízes csoportokban mutasd meg őket (az utolsó csoport rövidebb lehet), csoporton belül 1-től számozva, helyes válasz nélkül, és mondd el, hogy a kiértékelés pontszámot ad, de megfelelt / nem felelt meg minősítést nem. Tartsd nyilván, melyik állítás melyik tesztből (pl. „4. teszt / 7.”) vagy a kiegészítők közül (pl. „K05”) származik, hogy a kulcsot ki tudd keresni.
3. A válaszokat a 3.2. szerint értékeld (táblázat, pontszám a +1 / −0,5 / 0 szabállyal), de megfelelt / nem felelt meg minősítést ne adj, mert az a 15 állításos tesztre vonatkozik.
4. Kérésre jöhet a következő csoport. Jelezd, hogy a fejezet szerinti gyakorlás a gyakorló tesztek állításait is felhasználja, így a később megírt teljes tesztekben ismerős állítások lesznek.

### 3.4. Egyéb kérések

- **Helyes válaszok a kitöltés előtt:** ha a hallgató kifejezetten kéri egy teszt megoldókulcsát kitöltés nélkül, megadhatod, de jelezd, hogy így a teszt már nem méri a tudását.
- **„A valódi ZH kérdései”:** nem érhetők el; ezek gyakorló állítások. Ajánlj fel helyettük egy gyakorló tesztet.

## 4. Önellenőrzés

A skillhez tesztkészlet tartozik (a `tesztek/` mappában), amellyel ellenőrizhető, hogy egy adott MI-rendszerben megbízhatóan működik-e:

- `opre-zh-teszt-kerdesek.json`: csak az azonosítók és a kérdések;
- `opre-zh-teszt-megoldokulcs.json`: az elvárt válaszok, a kötelező és a tiltott elemek, valamint az értékelés szabályai.

A teszt két lépésből áll, két különböző MI-vel, mert a saját válaszait értékelő MI hajlamos elnéző lenni:

1. **Válaszadás:** a tesztelt MI csak a kérdésfájlt kapja meg, és minden kérdésre úgy válaszol, ahogy egy hallgatónak, az azonosítóval együtt. A megoldókulcs ebben a beszélgetésben ne szerepeljen.
2. **Értékelés:** egy másik MI (vagy legalább másik modell, új beszélgetésben) a megoldókulcs alapján, annak szabályai szerint értékeli a mentett válaszokat.

Ha a felhasználó azt kéri, hogy te futtasd le a tesztet, végezd el az 1. lépést, majd mondd el, hogy az értékelést egy másik MI-vel kell elvégezni. A részletes útmutató a skill repójának README-jében található.

A tesztfájlok nem részei az állításbanknak: gyakorláshoz csak az 5. és a 6. fejezetet használd.

## 5. Állításbank

Forrás: a tantárgy Moodle-kérdésbankja (export: 2026-12-04); a tagadott és átfogalmazott változatok ezekből készültek, oktatói ellenőrzéssel.

13 gyakorló teszt, mindegyikben 15 állítás, és 12 kiegészítő állítás (ez utóbbiak csak a fejezet szerinti gyakorláshoz). A helyes válaszok a 6. fejezetben vannak.

### 5.1. 1. gyakorló teszt

| # | Fejezet | Állítás |
|---|---|---|
| 1 | Ütemezés | A legrövidebb hátralevő löketidejű (SRTF) ütemező preemptív. |
| 2 | Felépítés és alapműködés | A rendszerhívások jellemzően szoftvermegszakítással járnak együtt. |
| 3 | Felhasználói felületek | Az ablakkezelő (window manager) nem a karakteres parancsértelmező (shell) grafikus változata. |
| 4 | Memóriakezelés | A cserehelyre futó taszk programkódjának egyik lapja sem kerülhet, hiszen azt így a CPU nem tudná elérni. |
| 5 | Memóriakezelés | Az "óra" és az "újabb esély" lapcsere-algoritmus ugyanazon múltbeli adatokra támaszkodva működik. |
| 6 | Ütemezés | A többszintű visszacsatolt sorok (MFQ) ütemező az I/O intenzív taszkokat magasabb prioritási szinten tartja, mint a CPU-intenzíveket. |
| 7 | Feladatkezelés | Egy rendszer absztrakt virtuális gépei összességükben legfeljebb annyi erőforrást tartalmaznak, amennyi fizikailag rendelkezésre áll. |
| 8 | Felépítés és alapműködés | Unix rendszerekben a futási szint (runlevel) határozza meg azt, hogy egy taszk melyik ütemezési szintre kerül. |
| 9 | Ütemezés | A kooperatív ütemezők nem veszik el a futó taszktól a processzort. |
| 10 | Szinkronizáció | A termelő-fogyasztó probléma teljes megoldásához több különálló szinkronizációs eszköz szükséges. |
| 11 | Fájl- és tárolórendszerek | Megbízható (kellően redundáns) tárolórendszer esetén nincs szükség mentésre, hiszen nem következhet be adatvesztés. |
| 12 | Feladatkezelés | Az ütemező átbocsájtó képessége az egységnyi idő alatt elvégzett feladatok száma. |
| 13 | Fájl- és tárolórendszerek | A logikai kötetkezelés (LVM) segítségével nem hozhatunk létre a rendszerben található fizikai tárolórendszerek egyedi méreténél nagyobb fájlrendszert. |
| 14 | Kommunikáció | PRAM modell szerinti kommunikáció csak egy folyamaton belüli szálak között valósítható meg a mai operációs rendszerekben. |
| 15 | Memóriakezelés | Lap behozásakor jellemzően nem kell keretet felszabadítani, mert egy erre szolgáló folyamat gondoskodik arról, hogy legyenek szabad keretek. |

### 5.2. 2. gyakorló teszt

| # | Fejezet | Állítás |
|---|---|---|
| 1 | Ütemezés | A legrövidebb löketidejűt előre (SJF) ütemező esetén a futásra késszé vált taszk beillesztése nem konstans (O(1)) komplexitású művelet. |
| 2 | Ütemezés | A kooperatív ütemezők elvehetik a futó taszktól a processzort. |
| 3 | Virtualizáció | "Bare metal" (1.) típusú virtualizáció esetén a hypervisor-t (VMM-et) a korábban már telepített operációs rendszerre alkalmazásként telepítjük. |
| 4 | Felépítés és alapműködés | Az operációs rendszer elszeparálja (védi) egymástól a taszkokat, ezért azok védett (kernel) módban futnak. |
| 5 | Feladatkezelés | Az operációs rendszer az azonos folyamaton belül futó összes szálat egy taszkként kezeli, hiszen azok közös memóriatartományt használnak. |
| 6 | Szinkronizáció | Holtpont csak szemaforok használata esetén alakulhat ki. |
| 7 | Fájl- és tárolórendszerek | A POSIX ACL rendszerben több felhasználó számára is adhatunk jogosultságot. |
| 8 | Feladatkezelés | Egy taszk futásra kész állapotból várakozó állapotba is átkerülhet. |
| 9 | Memóriakezelés | A cserehely jellemzően háttértáron, nem a fizikai memóriában található. |
| 10 | Memóriakezelés | Az "újabb esély" lapcsere-algoritmus csak a lapok allokálási sorrendjét figyeli. |
| 11 | Kommunikáció | Különálló folyamatokban található szálak is kommunikálhatnak egymással PRAM modell szerint az OS szolgáltatásait felhasználva. |
| 12 | Memóriakezelés | Egy hibás (érvénytelen) memóriacímzési művelet az előadás szerint nem laphibát, hanem védelmi hibát eredményez. |
| 13 | Memóriakezelés | A keret- és a cserehelyen található blokkok száma megegyezik, hogy minden keretnek megfeleltethessünk egy cserehelyen levő blokkot. |
| 14 | Kommunikáció | Nagyon alacsony késleltetésük miatt a Unix jelzések a leggyorsabb kommunikációs formák közé tartoznak. |
| 15 | Ütemezés | A legrégebben várakozó (FCFS) ütemezőnél a konvoj-hatás csak akkor jelentkezik, ha CPU-intenzív taszk is van a rendszerben. |

### 5.3. 3. gyakorló teszt

| # | Fejezet | Állítás |
|---|---|---|
| 1 | Memóriakezelés | A CPU nem tudja végrehajtani a programok cserehelyen (swap) levő utasításait. |
| 2 | Felhasználói felületek | Van olyan operációs rendszer, amely részben hangutasításokkal is kezelhető. |
| 3 | Kommunikáció | Üzenetváltásos kommunikációban a Küldés és a Fogadás szinkron és aszinkron művelet is lehet. |
| 4 | Memóriakezelés | Az „óra” lapcsere-algoritmus az „újabb esély” algoritmustól eltérő elven működik. |
| 5 | Szinkronizáció | Egypéldányos erőforrások esetén a holtpont az erőforrás-allokációs gráfban detektálható. |
| 6 | Fájl- és tárolórendszerek | A blokkgyorsítótár nem a fizikai memóriát használja a diszkműveletek gyorsítására. |
| 7 | Virtualizáció | Az SaaS (Software as a Service) lehetővé teszi egy szoftveralkalmazás (pl. levelezés, adatbázis-kezelő) használatát oly módon, hogy azt nem kell telepítenünk, és a felhasználói felületétől eltekintve nem is a saját számítógépünkön fog működni. |
| 8 | Ütemezés | A mai operációs rendszerek jellemzően kooperatív ütemezőt futtatnak kernel módban. |
| 9 | Memóriakezelés | A vergődés az a jelenség, amikor a keretek számának növelése a laphibák számát is növeli. |
| 10 | Ütemezés | A Legrövidebb löketidejűt előre (SJF) ütemező esetén a futásra késszé vált taszk beillesztésének művelete O(1) konstans komplexitású. |
| 11 | Fájl- és tárolórendszerek | A logikai kötetkezelésben (LVM) egy logikai kötetcsoport (volume group) legfeljebb egy fájlrendszert tárolhat. |
| 12 | Felépítés és alapműködés | A rendszerprogramok saját programkódja védett (kernel) módban fut. |
| 13 | Feladatkezelés | Egy rendszer absztrakt virtuális gépei összességükben több erőforrást tartalmaznak, mint amennyi fizikailag rendelkezésre áll. |
| 14 | Memóriakezelés | A copy-on-write memóriakezelési technika alkalmazásával csökken a taszkok fizikaimemória-foglalása. |
| 15 | Feladatkezelés | Egy általános célú operációs rendszerben jellemzően 1-2 kontextusváltás történik másodpercenként |

### 5.4. 4. gyakorló teszt

| # | Fejezet | Állítás |
|---|---|---|
| 1 | Feladatkezelés | Egy operációs rendszerben lehet több taszk, mint ahány végrehajtó egység van. |
| 2 | Feladatkezelés | Az ütemező átbocsájtó képessége az egységnyi időszelet alatt átütemezett taszkok száma. |
| 3 | Memóriakezelés | Az "újabb esély" lapcsere algoritmus a lapok módosítási idejét ellenőrzi. |
| 4 | Memóriakezelés | A CPU közvetlenül végre tudja hajtani a programok cserehelyen (swap) levő utasításait. |
| 5 | Fájl- és tárolórendszerek | A RAID5-höz képest a RAID6 a megbízhatóság és az írási teljesítmény tekintetében is jobb. |
| 6 | Szinkronizáció | Egypéldányos erőforrások esetén a holtpont az erőforrás-allokációs gráfban nem detektálható. |
| 7 | Fájl- és tárolórendszerek | Az iSCSI (internet SCSI) blokkszintű tárolóműveletek hálózati átviteli protokollja. |
| 8 | Memóriakezelés | A cserehely jellemzően a taszkok memóriaképének csak egy részét tárolja. |
| 9 | Felépítés és alapműködés | Az operációs rendszer kernele felügyeli a felhasználói módban futó taszkok működését. |
| 10 | Ütemezés | A körforgó (RR) ütemező kooperatív, és elkerüli a kiéheztetést. |
| 11 | Kommunikáció | A távoli eljáráshívás (RPC) számítógépek között is működik, nemcsak egy gépen belül. |
| 12 | Ütemezés | A többszintű visszacsatolt sorok (MFQ) ütemező lefelé lépteti a taszkokat a szintek között, ha azok az adott szinten kihasználják a rendelkezésükre álló CPU-időt (pl. a RR időszeletet). |
| 13 | Ütemezés | A taszkok löketidejét a gyakorlatban működő ütemezők előre ismerik. |
| 14 | Kommunikáció | A távoli eljáráshívás (RPC) egy szimmetrikus, üzenetalapú kommunikációs megoldás. |
| 15 | Alapismeretek | Az időosztásos operációs rendszer alkalmazása csökkenti a rendszer válaszidejét a klasszikus multiprogramozott rendszerekhez képest. |

### 5.5. 5. gyakorló teszt

| # | Fejezet | Állítás |
|---|---|---|
| 1 | Ütemezés | A többszintű visszacsatolt sorok (MFQ) ütemező a CPU-intenzív taszkokat magasabb prioritási szinten tartja, mint az I/O-intenzíveket. |
| 2 | Memóriakezelés | Laphiba esetén a hivatkozott lap sehol sem létezik, ezért a hivatkozás nem szolgálható ki. |
| 3 | Ütemezés | A legrégebben várakozó (FCFS) ütemező kooperatív (nem preemptív). |
| 4 | Felépítés és alapműködés | A rendszerkönyvtárak az operációs rendszer védett (kernel) módban működő részei. |
| 5 | Fájl- és tárolórendszerek | A RAID6 megbízhatósága és írási teljesítménye is jobb a RAID5-nél. |
| 6 | Kommunikáció | Üzenetváltásos kommunikációban a Küldés és a Fogadás szinkron műveletek. |
| 7 | Virtualizáció | A BME cloud rendszerei IaaS (Infrastructure as a Service) virtualizációt valósítanak meg. |
| 8 | Feladatkezelés | Az ütemező várakozó állapotból is közvetlenül futó állapotba helyezhet egy taszkot. |
| 9 | Fájl- és tárolórendszerek | A RAID 5 egy kijelölt paritástárolót (partíciót, diszket) használ a redundáns tárolás céljára. |
| 10 | Szinkronizáció | A spinlock kis rezsiköltséggel rendelkező zárolási eszköz, ezért minden esetben javasolt a használata, amikor az operációs rendszer azt támogatja. |
| 11 | Memóriakezelés | A "FIFO" lapcsere-algoritmus a lapok allokálási sorrendjét figyeli. |
| 12 | Memóriakezelés | Vergődés esetén a gyakori laphibák nem okoznak érezhető teljesítményromlást. |
| 13 | Feladatkezelés | A fork() Unix rendszerhívás a hívó folyamat másolatát hozza létre. |
| 14 | Beágyazott OS | A beágyazott operációs rendszerek jellemzően előre meghatározott feladatok ellátását támogatják. |
| 15 | Memóriakezelés | A virtuális és fizikai memóriacímek futásidejű transzformációja alapvetően hardveres úton történik. |

### 5.6. 6. gyakorló teszt

| # | Fejezet | Állítás |
|---|---|---|
| 1 | Kommunikáció | A távoli eljáráshívás (RPC) szimmetrikus, üzenetváltásra épülő kommunikációs forma. |
| 2 | Fájl- és tárolórendszerek | A logikai kötetkezelésben (LVM) egy logikai kötetcsoport (volume group) több fájlrendszert is tárolhat. |
| 3 | Szinkronizáció | Szinkronizációra akkor is szükség lehet, ha a rendszerben nem alakulhat ki versenyhelyzet. |
| 4 | Memóriakezelés | A „FIFO” lapcsere-algoritmus nem a lapok allokálási sorrendjét figyeli. |
| 5 | Ütemezés | A mai operációs rendszerekben jellemzően többféle ütemezési algoritmus működik egyszerre. |
| 6 | Memóriakezelés | Annak érdekében, hogy minden keretnek megfeleljen egy cserehelyen lévő blokk, a keretek és a cserehely blokkjainak száma megegyezik. |
| 7 | Ütemezés | A körforgó (RR) ütemező kooperatív működésű, és nem okoz kiéheztetést. |
| 8 | Memóriakezelés | A laphibák száma biztosan nem lesz magasabb, ha növeljük a rendelkezésre álló fizikai memória méretét. |
| 9 | Beágyazott OS | A beágyazott operációs rendszerek jellemzően általános célúak, nem előre meghatározott feladatok ellátására készülnek. |
| 10 | Feladatkezelés | Egy taszk a létrehozása után nem kerülhet közvetlenül futó állapotba. |
| 11 | Alapismeretek | A mai Windows változatok az NT kernelre épülnek. |
| 12 | Felépítés és alapműködés | A mai operációs rendszer kernelek eseményvezérelt működésűek. |
| 13 | Feladatkezelés | Egy taszk futó állapotból futásra kész állapotba csak preemptív ütemezés esetén kerülhet át. |
| 14 | Memóriakezelés | A virtuális és fizikai memóriacímek futásidejű transzformációja alapvetően szoftveres úton történik. |
| 15 | Ütemezés | A legrégebben várakozó (FCFS) ütemező preemptív. |

### 5.7. 7. gyakorló teszt

| # | Fejezet | Állítás |
|---|---|---|
| 1 | Memóriakezelés | A lapcsere során egy lap behozásakor jellemzően nem kell keretet felszabadítani, mivel szabad keretek létezéséről egy speciális folyamat gondoskodik. |
| 2 | Fájl- és tárolórendszerek | A RAID 5 a paritásinformációt az összes diszken elosztva tárolja. |
| 3 | Feladatkezelés | A számítógépeken futó taszkok többsége I/O-intenzív. |
| 4 | Alapismeretek | Az időosztásos operációs rendszer alkalmazása nem csökkenti a rendszer válaszidejét a klasszikus multiprogramozott rendszerekhez képest. |
| 5 | Kommunikáció | PRAM kommunikációs modellben írás-olvasás ütközés esetén az olvasás minden esetben a régi értéket adja vissza. |
| 6 | Ütemezés | A többszintű visszacsatolt sorok (MFQ) ütemező kooperatív. |
| 7 | Feladatkezelés | Egy taszk várakozási ideje a futásra kész állapotban eltöltött összes ideje. |
| 8 | Memóriakezelés | A keret- és a laptáblák száma megegyezik. |
| 9 | Szinkronizáció | Olyan rendszerben, ahol nem alakulhat ki versenyhelyzet, nincs szükség szinkronizációra. |
| 10 | Ütemezés | Mivel a körforgó (Round-Robin) ütemező a taszkokat csak adott ideig futtatja, majd átütemezéssel megszakítja őket, ennél az ütemezőnél nem jelentkezik a konvoj-hatás. |
| 11 | Ütemezés | A körforgó (RR) ütemező használata optimális átlagos várakozási időt eredményez. |
| 12 | Felépítés és alapműködés | A rendszerkönyvtárak felhasználói módban futnak. |
| 13 | Memóriakezelés | Az „újabb esély” lapcsere-algoritmus egy lapot soha nem szabadít fel első alkalommal, csak a második alkalommal; innen kapta a nevét. |
| 14 | Fájl- és tárolórendszerek | A blokkgyorsítótár a fizikai memóriát használja a diszkműveletek gyorsítására. |
| 15 | Felhasználói felületek | Nincs olyan operációs rendszer, amely részben hangutasításokkal is kezelhető. |

### 5.8. 8. gyakorló teszt

| # | Fejezet | Állítás |
|---|---|---|
| 1 | Virtualizáció | A BME cloud rendszerei PaaS (Platform as a Service) virtualizációt valósítanak meg. |
| 2 | Memóriakezelés | Az „óra” lapcsere algoritmus valójában az „újabb esély” algoritmus hatékonyabb megvalósítása. |
| 3 | Fájl- és tárolórendszerek | A leggyorsabb 1TiB méretű adattároló rendszer a merevlemezes meghajtó (HDD). |
| 4 | Ütemezés | A legrégebben várakozó (FCFS) ütemezőnél akkor is jelentkezhet a konvoj-hatás, ha csak I/O intenzív taszkok vannak a rendszerben. |
| 5 | Ütemezés | A gyakorlatban működő ütemezők nem ismerik előre a taszkok löketidejét. |
| 6 | Kommunikáció | A Unix jelzések a kommunikáció leggyorsabb formái közé tartoznak nagyon alacsony késleltetésük miatt. |
| 7 | Feladatkezelés | A körülfordulási idő nem egyenlő a várakozási és a futási idők összegével. |
| 8 | Fájl- és tárolórendszerek | A biztonsági mentés visszaállításához előbb telepítenünk kell az operációs rendszert. |
| 9 | Ütemezés | A körforgó (RR) ütemező nem garantál optimális átlagos várakozási időt. |
| 10 | Memóriakezelés | A vergődés a laphibák olyan mértékű gyakorisága, amely a rendszer teljesítményromlásával jár. |
| 11 | Memóriakezelés | A taszkok már elindulásukkor lefoglalják a számukra szükséges teljes memóriatartományt. |
| 12 | Felépítés és alapműködés | Az operációs rendszer kernele nem felügyeli a felhasználói módban futó taszkok működését. |
| 13 | Memóriakezelés | A laphiba azt jelenti, hogy az adott lap nem létezik sehol, ezért nem lehet rá hivatkozni. |
| 14 | Feladatkezelés | Egy általános célú operációs rendszerben jellemzően jóval több mint 1-2 kontextusváltás történik másodpercenként. |
| 15 | Feladatkezelés | Egy párhuzamos végrehajtást (több konkurens taszk együttműködését) igénylő feladat egyetlen folyamaton belül is megvalósítható. |

### 5.9. 9. gyakorló teszt

| # | Fejezet | Állítás |
|---|---|---|
| 1 | Ütemezés | A körforgó (Round-Robin) ütemezés esetén a konvoj-hatás nem jelentkezik, mivel az ütemező a taszkokat csak adott ideig futtatja, utána átütemezéssel megszakítja a futásukat. |
| 2 | Szinkronizáció | A termelő-fogyasztó probléma teljes megoldásához egyetlen szinkronizációs eszköz elegendő. |
| 3 | Ütemezés | A dinamikus többszintű ütemezők algoritmikus komplexitása általában nem rosszabb a statikusakénál. |
| 4 | Fájl- és tárolórendszerek | A logikai kötetkezelés (LVM) segítségével a rendszerben található fizikai tárolórendszerek egyedi méreténél nagyobb fájlrendszert is létrehozhatunk. |
| 5 | Felépítés és alapműködés | A kernel moduláris felépítése nem csökkenti a kernel futásidejű memóriafoglalását. |
| 6 | Memóriakezelés | A védelmi hiba egy taszk hibás címzésekor keletkezik, és szoftveres címleképezéssel kezelhető. |
| 7 | Felépítés és alapműködés | A futási szint (runlevel) meghatározza a Unix rendszerekben futó taszkok prioritását. |
| 8 | Kommunikáció | A Unix programokban mindenféle jelzésre szabadon beállíthatunk jelzéskezelő eljárásokat. |
| 9 | Ütemezés | A Linux felhasználói módú taszkok ütemezésére többszintű ütemezőt használ. |
| 10 | Feladatkezelés | Egy taszk futásra kész állapotból nem kerülhet át közvetlenül várakozó állapotba. |
| 11 | Feladatkezelés | Egy taszk létrehozása utáni első állapota lehet a "fut". |
| 12 | Memóriakezelés | A fizikai memória méretének növelésekor a laphibák száma bizonyos lapcsere-algoritmusok esetén nőhet is. |
| 13 | Fájl- és tárolórendszerek | Az iSCSI (internet SCSI) fájlokon elvégzett műveletek hálózati átviteli protokollja. |
| 14 | Feladatkezelés | A körülfordulási idő egyenlő a várakozási és a futási idők összegével. |
| 15 | Memóriakezelés | A keret- és a laptáblák száma jellemzően nem egyezik meg. |

### 5.10. 10. gyakorló teszt

| # | Fejezet | Állítás |
|---|---|---|
| 1 | Fájl- és tárolórendszerek | Lehetséges várakozásmentes I/O műveletek alkalmazása a programjainkban. |
| 2 | Ütemezés | A mai operációs rendszerek jellemzően statikus, többszintű ütemezőt használnak. |
| 3 | Virtualizáció | A BME cloud rendszerei SaaS (Software as a Service) virtualizációt valósítanak meg. |
| 4 | Ütemezés | A legrövidebb löketidejűt előre (SJF) ütemező preemptív. |
| 5 | Memóriakezelés | A vergődés során a rendszer teljesítménye a gyakori laphibák miatt megnövekedő I/O-terhelés hatására romlik jelentősen. |
| 6 | Memóriakezelés | A laphiba kezelése soha nem jár taszkok közötti átütemezéssel. |
| 7 | Memóriakezelés | Az „újabb esély” lapcsere-algoritmus a lapok hivatkozási (használati) bitjét ellenőrzi. |
| 8 | Alapismeretek | A mai Windows változatok nem az NT kernelre épülnek. |
| 9 | Ütemezés | A többszintű visszacsatolt sorok (MFQ) ütemező preemptív. |
| 10 | Feladatkezelés | Az ütemező csak futásra kész állapotból helyezhet futó állapotba egy taszkot. |
| 11 | Feladatkezelés | Egy taszk futó állapotból futásra kész állapotba kooperatív ütemező esetén is átkerülhet. |
| 12 | Felépítés és alapműködés | A rendszerprogramok saját programkódja felhasználói módban fut. |
| 13 | Szinkronizáció | A strucc-algoritmus a holtpont „kezelésének” egyik módja, amely nem vesz tudomást a holtpont kialakulásáról, így valójában nem is kezeli azt. |
| 14 | Kommunikáció | A jelzések szinkron kommunikációt valósítanak meg a küldő és a fogadó között. |
| 15 | Memóriakezelés | A virtuális és a fizikai címek összerendelése időnként a kernel közreműködésével történik. |

### 5.11. 11. gyakorló teszt

| # | Fejezet | Állítás |
|---|---|---|
| 1 | Felépítés és alapműködés | A mai operációs rendszerek jellemzően monolitikus felépítésűek és futásidőben modulárisan bővíthetők. |
| 2 | Ütemezés | Körforgó (round-robin) ütemezés során egy taszk az időszelete lejárta előtt is kiléphet a futó állapotából. |
| 3 | Kommunikáció | A távoli eljáráshívás (RPC) csak egy számítógépen belül működik. |
| 4 | Felépítés és alapműködés | A futási szint (runlevel) nem befolyásolja, hogy a Unix rendszerekben mely szolgáltatások aktívak. |
| 5 | Ütemezés | A dinamikus többszintű ütemezők algoritmikus komplexitása általában rosszabb a statikusakénál. |
| 6 | Feladatkezelés | Egy operációs rendszerben nem lehet több létező taszk, mint ahány végrehajtó egység van. |
| 7 | Ütemezés | A többszintű visszacsatolt sorok (MFQ) ütemező felfelé lépteti a taszkokat a szintek között, ha azok az adott szinten kihasználják a rendelkezésükre álló CPU-időt (pl. a RR időszeletet). |
| 8 | Memóriakezelés | A copy-on-write memóriakezelési technika alkalmazása nem csökkenti a taszkok fizikaimemória-foglalását. |
| 9 | Memóriakezelés | Az „újabb esély” lapcsere algoritmus sosem szabadít fel egy lapot első alkalommal, csak másodjára (ezért „újabb esély” a neve). |
| 10 | Feladatkezelés | A számítógépeken futó taszkok többsége CPU-intenzív. |
| 11 | Memóriakezelés | A cserehely a fizikai memória egy elszeparált része, ahol a nem futó taszkok adatait tároljuk. |
| 12 | Feladatkezelés | Egy taszk várakozási idejébe a futásra kész állapotban eltöltött időn kívül a várakozó állapotban eltöltött idő is beletartozik. |
| 13 | Virtualizáció | "Hosted" (2.) típusú virtualizáció esetén a VMM-et a korábban már telepített operációs rendszerre alkalmazásként telepítjük. |
| 14 | Szinkronizáció | Egy rendszerben akkor is kialakulhat holtpont, ha nem használunk szemaforokat a szinkronizációra. |
| 15 | Fájl- és tárolórendszerek | Ha egy tárolórendszer kellően redundáns (megbízható), akkor biztonsági mentésre nincs szükség, mert adatvesztés nem fordulhat elő. |

### 5.12. 12. gyakorló teszt

| # | Fejezet | Állítás |
|---|---|---|
| 1 | Feladatkezelés | A fork() Unix rendszerhívás betölt és elindít egy új programot. |
| 2 | Felépítés és alapműködés | A futási szint (runlevel) meghatározza a Unix rendszerek aktív szolgáltatásait. |
| 3 | Memóriakezelés | A taszk hibás címzése miatt keletkező védelmi hiba szoftveres címleképezéssel kezelhető. |
| 4 | Szinkronizáció | A strucc-algoritmus nem vesz tudomást a holtpont kialakulásáról, így valójában nem kezeli a holtpontot. |
| 5 | Ütemezés | A legrövidebb hátralevő löketidejű (SRTF) ütemező nem preemptív. |
| 6 | Memóriakezelés | A cserehely (swap) a taszkok teljes memóriaképét tárolja. |
| 7 | Kommunikáció | A Unix programokban nem minden jelzésre állíthatunk be saját jelzéskezelő eljárást. |
| 8 | Ütemezés | Körforgó (round-robin) ütemezés során egy taszk kizárólag akkor lép ki a futó állapotából, ha lejárt az időszelete. |
| 9 | Fájl- és tárolórendszerek | Egy 1 TiB méretű SSD jellemzően gyorsabb, mint egy azonos méretű merevlemezes meghajtó (HDD). |
| 10 | Memóriakezelés | A virtuális és a fizikai címek összerendelésében a kernel soha nem vesz részt. |
| 11 | Kommunikáció | A jelzések aszinkron kommunikációt valósítanak meg a küldő és a fogadó között. |
| 12 | Ütemezés | A mai operációs rendszerekben jellemzően egyetlen ütemezési algoritmus működik. |
| 13 | Felépítés és alapműködés | A kernel moduláris felépítése csökkenti a kernel futásidejű memóriafoglalását. |
| 14 | Memóriakezelés | A vergődés során a gyakori laphibák megnövelik az I/O-terhelést, emiatt a rendszer teljesítménye jelentősen romlik. |
| 15 | Feladatkezelés | A válaszidő azt fejezi ki, hogy egy taszk elindulásának pillanatától mérve mennyi idő alatt válaszol egy eseményre. |

### 5.13. 13. gyakorló teszt

| # | Fejezet | Állítás |
|---|---|---|
| 1 | Kommunikáció | A PRAM kommunikációs modellben az írás-olvasás ütközéskor az olvasás mindig a régi értékkel tér vissza. |
| 2 | Ütemezés | A mai operációs rendszerek jellemzően preemptív ütemezőt futtatnak kernel módban. |
| 3 | Felépítés és alapműködés | A mai operációs rendszer kernelek nem eseményvezérelt működésűek. |
| 4 | Szinkronizáció | Mivel a spinlock rezsiköltsége kicsi, mindig érdemes ezt használni, ha az operációs rendszer támogatja. |
| 5 | Ütemezés | A legrövidebb löketidejűt előre (SJF) ütemező nem preemptív. |
| 6 | Memóriakezelés | A laphiba kezelése sok esetben taszkok közötti átütemezéssel is jár. |
| 7 | Felhasználói felületek | Az ablakkezelő (window manager) a karakteres parancsértelmező (shell) grafikus változata. |
| 8 | Ütemezés | A mai operációs rendszerek jellemzően dinamikus, többszintű ütemezőt használnak. |
| 9 | Feladatkezelés | Egy párhuzamos végrehajtást (több konkurens taszk együttműködését) igénylő feladat csak több folyamattal valósítható meg. |
| 10 | Memóriakezelés | A taszkok futásuk során is foglalhatnak további memóriát. |
| 11 | Memóriakezelés | Az „óra” és az „újabb esély” lapcsere-algoritmus eltérő múltbeli adatokra támaszkodva működik. |
| 12 | Fájl- és tárolórendszerek | A biztonsági mentés visszaállításához nem feltétlenül kell előbb telepíteni az operációs rendszert. |
| 13 | Felépítés és alapműködés | A futási szint (runlevel) nem határozza meg a Unix rendszerekben futó taszkok prioritását. |
| 14 | Feladatkezelés | A válaszidő azt fejezi ki, hogy egy esemény bekövetkezésétől mérve mennyi idő alatt válaszol rá a taszk. |
| 15 | Fájl- és tárolórendszerek | A programjainkban nem lehet várakozásmentes I/O műveleteket alkalmazni. |

### 5.14. Kiegészítő állítások

Csak a fejezet szerinti gyakorláshoz (3.3.).

| # | Fejezet | Állítás |
|---|---|---|
| K01 | Felépítés és alapműködés | Ha egy felhasználói program kernel módba vált (pl. rendszerhívással), a CPU-utasításkészlete akkor is korlátozott marad, hogy ne okozzon gondot a kernelben. |
| K02 | Feladatkezelés | Ha egy memória-intenzív taszkokat futtató rendszerben alacsony a CPU-kihasználtság, az arra utalhat, hogy nincs elegendő memória a taszkok számára. |
| K03 | Feladatkezelés | A π (pi) szám kiszámítása sok számjegyre egy I/O intenzív feladat. |
| K04 | Ütemezés | A Unix cron egy középtávú ütemező. |
| K05 | Ütemezés | A Windows felhasználói módú taszkok ütemezésére többszintű ütemezőt használ. |
| K06 | Memóriakezelés | Az előretekintő lapozás megpróbálja megjósolni, mely további lap(ok)ra lesz szükség a későbbiekben, ezért széles körben célszerű alkalmazni az operációs rendszerekben. |
| K07 | Memóriakezelés | Két, egy folyamaton belüli szál azonos virtuális címen ugyanazt látja, de mindegyik szálnak saját verme van a közös címtartományban. |
| K08 | Memóriakezelés | A virtuális memória és a virtuális processzor igénylését ugyanúgy kezelik az operációs rendszerek, hiszen együtt alkotnak egy absztrakt virtuális gépet, amellyel az OS a taszkokat kiszolgálja. |
| K09 | Kommunikáció | A hálózati kommunikáció (socket) egy aszimmetrikus kommunikációs forma. |
| K10 | Szinkronizáció | Ha egy taszk nem tud belépni a kritikus szakaszba, akkor futásra kész állapotba kerül. |
| K11 | Fájl- és tárolórendszerek | A RAID6 tudja kezelni a néma hibát (silent error), míg a RAID5 nem. |
| K12 | Virtualizáció | A ChatGPT egy SaaS (Software as a Service) megoldásként működik. |

## 6. Megoldókulcs

I = igaz, H = hamis. Csak a kiértékeléshez használd; a hallgatónak a 3.2. és a 3.4. szerint add meg.

- **1. teszt:** 1 I, 2 I, 3 I, 4 H, 5 I, 6 I, 7 H, 8 H, 9 I, 10 I, 11 H, 12 I, 13 H, 14 H, 15 I
- **2. teszt:** 1 I, 2 H, 3 H, 4 H, 5 H, 6 H, 7 I, 8 H, 9 I, 10 H, 11 I, 12 I, 13 H, 14 H, 15 I
- **3. teszt:** 1 I, 2 I, 3 I, 4 H, 5 I, 6 H, 7 I, 8 H, 9 H, 10 H, 11 H, 12 H, 13 I, 14 I, 15 H
- **4. teszt:** 1 I, 2 H, 3 H, 4 H, 5 H, 6 H, 7 I, 8 I, 9 I, 10 H, 11 I, 12 I, 13 H, 14 H, 15 I
- **5. teszt:** 1 H, 2 H, 3 I, 4 H, 5 H, 6 H, 7 I, 8 H, 9 H, 10 H, 11 I, 12 H, 13 I, 14 I, 15 I
- **6. teszt:** 1 H, 2 I, 3 I, 4 H, 5 I, 6 H, 7 H, 8 H, 9 H, 10 I, 11 I, 12 I, 13 H, 14 H, 15 H
- **7. teszt:** 1 I, 2 I, 3 I, 4 H, 5 H, 6 H, 7 H, 8 H, 9 H, 10 I, 11 H, 12 I, 13 H, 14 I, 15 H
- **8. teszt:** 1 H, 2 I, 3 H, 4 H, 5 I, 6 H, 7 H, 8 H, 9 I, 10 I, 11 H, 12 H, 13 H, 14 I, 15 I
- **9. teszt:** 1 I, 2 H, 3 H, 4 I, 5 H, 6 H, 7 H, 8 H, 9 I, 10 I, 11 H, 12 I, 13 H, 14 I, 15 I
- **10. teszt:** 1 I, 2 H, 3 H, 4 H, 5 I, 6 H, 7 I, 8 H, 9 I, 10 I, 11 I, 12 I, 13 I, 14 H, 15 I
- **11. teszt:** 1 I, 2 I, 3 H, 4 H, 5 I, 6 H, 7 H, 8 H, 9 H, 10 H, 11 H, 12 I, 13 I, 14 I, 15 H
- **12. teszt:** 1 H, 2 I, 3 H, 4 I, 5 H, 6 H, 7 I, 8 H, 9 I, 10 H, 11 I, 12 H, 13 I, 14 I, 15 H
- **13. teszt:** 1 H, 2 I, 3 H, 4 H, 5 I, 6 I, 7 H, 8 I, 9 H, 10 I, 11 H, 12 I, 13 I, 14 I, 15 H
- **Kiegészítő állítások:** K01 H, K02 I, K03 H, K04 H, K05 I, K06 H, K07 I, K08 H, K09 I, K10 H, K11 I, K12 I
