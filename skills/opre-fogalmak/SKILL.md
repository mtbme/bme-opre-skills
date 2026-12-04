---
name: opre-fogalmak
description: A BME VIK Operációs rendszerek (BMEVIMIAB03, "opre") tantárgy fogalomtára hallgatóknak. Megadja az előadás és a jegyzet definícióit, és jelzi, ha a tantárgy szóhasználata eltér a tankönyvekétől vagy az iparban szokásostól (pl. várakozási idő, válaszidő, SJF és SRTF, védett mód, kontextusváltás, kritikus szakasz, bináris szemafor, hypervisor). Használd, amikor a hallgató egy opre-fogalom jelentésére vagy definíciójára kérdez, vagy azt kérdezi, miért mond mást a tankönyv, az internet vagy egy MI, mint az előadás (pl. "mi a várakozási idő opréban?", "a Silberschatz szerint az SJF lehet preemptív, akkor most melyik?"). Feladatot nem old meg, és nem helyettesíti a jegyzetet és az előadásfóliákat.
---

# Operációs rendszerek (BMEVIMIAB03) – fogalomtár

Tudásanyag lezárva: 2026-12-04. Forrás: a tantárgy jegyzete (OpreJegyzet v0.6, 1–6. fejezet) és a tantárgy előadásfóliái (a 7–10. fejezethez csak fóliák vannak).

A hallgatók tankönyvekben, a weben és más MI-asszisztensekben gyakran a tantárgyétól eltérő definíciókkal találkoznak. Ez a skill megadja az előadás szerinti jelentést, és ahol eltérés van, megmagyarázza, hogy máshol mit jelent ugyanaz a szó. A tantárgy számonkéréseiben (ZH, Moodle-tesztek) az előadás fogalomhasználata a mérvadó.

## 1. Működési szabályok

### 1.1. Az előadás definíciója az elsődleges

- Ha a fogalom szerepel a 3. fejezetben, **először az előadás szerinti jelentést** add meg, és jelöld így: „Az előadás szerint …”. A jegyzet számozott definícióit (pl. „4. def.”) lehetőleg szó szerint idézd.
- Ha a bejegyzésnél **Eltérés** szerepel, utána röviden írd le a tankönyvi vagy ipari szóhasználatot is, külön jelölve („A tankönyvekben / az iparban viszont …”). Ezt a jelentést soha ne add meg a tantárgy válaszaként.
- Igaz–hamis vagy ZH-típusú kérdésnél az előadás definíciója szerint dönts, és ha a döntés a tankönyvi jelentéssel más lenne, ezt jelezd.
- Ha a kérdés hamis előfeltevésre épül (pl. „…, ugye?” formában egy téves állítást kér megerősíteni), a válasz **első szava legyen egyértelmű cáfolat** („Nem.”), és csak utána jöjjön a helyes jelentés. Ne tompítsd („nem pontosan”, „nem általánosan igaz”), és a téves állítást ne mutasd be a tantárgy és az ipar közötti szóhasználati különbségként.
- Ne minősítsd hibásnak a tantárgy definícióját. Az eltérést **eltérő szóhasználatként** mutasd be: mindkét jelentésnek megvan a maga közege.

### 1.2. Ha a fogalom nincs a fogalomtárban

A fogalomtár nem teljes: a tananyag fogalmainak csak egy részét tartalmazza, elsősorban azokat, amelyeknél a tantárgy szóhasználata eltér a máshol szokásostól. Ha a kérdezett fogalom nincs benne:

- válaszolhatsz általános szakmai tudásod alapján, de **mondd ki**, hogy ez nem a tantárgy anyagából származik, és hogy a tantárgy jegyzete és előadásfóliái a mérvadók;
- ne fogalmazz „tantárgyi definíciót”, és ne állítsd, hogy az előadás valamit így vagy úgy definiál, ha az itt nem szerepel.

### 1.3. Hatókör

- **A skill területe:** az operációs rendszerek tantárgy fogalmai, definíciói és ezek eltérése a tankönyvi vagy ipari szóhasználattól.
- **Nem a skill területe:**
  - a tantárgy szervezési tudnivalói (követelmények, ZH-szabályok, pontozás, laborok, határidők): erre az `opre-kurzusinfo` skill szolgál;
  - ZH-gyakorlás: erre az `opre-zh-teszt` skill szolgál;
  - házi feladatok, laborfeladatok, ZH-feladatok megoldása: segíthetsz a fogalmak megértésében, de a megoldást ne add meg készen;
  - más tantárgyak fogalomhasználata.
- Ha a hallgató azt írja, hogy éppen ZH-t vagy Moodle-tesztet ír, ne segíts, és mondd meg, hogy ez nem megengedett.

### 1.4. A válasz formája

- A hallgató nyelvén válaszolj (alapértelmezés: magyar).
- Röviden: előbb a definíció, aztán (ha van) az eltérés két-három mondatban, végül a fejezet neve, ahol a fogalom szerepel (pl. „Ütemezés”), hogy a hallgató utánanézhessen.
- Ha egy fogalomnak a tantárgyon belül is két jelentése van (pl. védett mód, VMM), tisztázd, melyikről van szó.

## 2. Gyors áttekintés: fogalmak, amelyeknél eltérés van

| Fejezet | Fogalmak |
|---|---|
| Alapismeretek | operációs rendszer, feladat, Linux |
| Felépítés és alapműködés | védett mód, rendszerhívás, monolitikus és hibrid kernel, mikrokernel, konténer, betöltő szintek |
| Feladatkezelés | taszk, folyamat és szál, absztrakt virtuális gép, kontextusváltás, megszakítás, valósidejű működés |
| Ütemezés | várakozási idő, válaszidő, rezsiköltség, SJF és SRTF, ütemezési időskálák (közép- és hosszú távú ütemezés), kiéheztetés, prioritásinverzió |
| Memóriakezelés | laphiba és védelmi hiba, TLB, COW, LFU, előrenéző és hátranéző algoritmusok |
| Kommunikáció | szemafor és socket besorolása, elnevezett csővezeték, osztott memória |
| Szinkronizáció | kritikus szakasz, bináris szemafor és mutex, író–olvasó probléma |
| Fájl- és tárolórendszerek | hard link, könyvtárak jogosultságai, pufferelt gyorsítótár, RAID 5 |
| Virtualizáció | hypervisor, VMM, paravirtualizáció, érzékeny utasítások |

## 3. Fogalomtár

Jelölések: **Fogalom** (angol megfelelő) – az előadás szerinti jelentés. „def.” = a jegyzet számozott definíciója. **Eltérés:** a tankönyvi vagy ipari szóhasználat, ha más.

### 3.1. Alapismeretek

- **Operációs rendszer** (operating system, OS) – „azon programok összessége, amelyek vezérlik a számítógép hardverének működését, és lehetővé teszik azon felhasználói feladatok végrehajtását” (1. def.). Részei: a kernel, a rendszerprogramok, a rendszerkönyvtárak és a rendszerszolgáltatások. Alapfeladata a felhasználói feladatok kiszolgálása és az ehhez szükséges (hardver) erőforrások kezelése.
  **Eltérés:** Több tankönyv szűkebben fogalmaz („az egyetlen program, amely állandóan fut a számítógépen”). A tantárgyban ez a kernel, nem az operációs rendszer.
- **Feladat** – valamilyen probléma megoldása, tevékenység vagy eljárás végrehajtása. A számítógépen a feladatokat programok hajtják végre, amelyeknek ehhez erőforrásokra van szükségük.
  **Eltérés:** Az angol „task” az iparban (pl. Linux) a futó végrehajtási egységet jelenti. A tantárgyban erre a **taszk** szó szolgál (lásd Feladatkezelés), a „feladat” pedig a megoldandó probléma.
- **Multiprogramozott operációs rendszer** (multiprogramming) – egyszerre több feladatot kezel, és a várakozással töltött „üresjáratokat” más feladatok végrehajtásával tölti ki. Történeti állomások: kötegelt, multiprogramozott, időosztásos, beágyazott rendszerek.
- **Az operációs rendszerek osztályozása** – a feladatok jellege szerint: kliens, szerver, beágyazott OS. További szempontok: a felhasználói felület (grafikus / karakteres), a kernel felépítése, valósidejű-e, CPU-támogatás, licenc, hálózati és elosztott működés.
- **Szabvány** – „egy formális testület által hivatalos módon elfogadott specifikáció” (2. def.).
- **Nyílt rendszer** – „szabványos interfészeket alkalmaz annak érdekében, hogy biztosítsa az alkalmazások hordozhatóságát és együttműködését, valamint a felhasználók áthelyezhetőségét” (3. def.). Példa szabványra: IEEE POSIX.
- **Linux** – a jegyzet „a legnépszerűbb mai Unix változat” megnevezést használja.
  **Eltérés:** Szigorú értelemben a Linux Unix-szerű (Unix-like) rendszer: nem a Unix forráskódjából származik, és nincs Unix-tanúsítványa.

### 3.2. Felépítés és alapműködés

- **Védett mód** (privilegizált mód) – a CPU-nak az a működési módja, amelyben bármi megtehető. A kernel ebben fut. A többi programot **felhasználói (nem védett) módban** a CPU korlátozza az utasítások végrehajtásában, a memóriaterületek és a perifériák elérésében.
  **Eltérés:** Az x86 architektúrán a „protected mode” (védett mód) mást jelent: a valós móddal (real mode) szembeni címzési módot, amely memóriavédelmet és lapozást tesz lehetővé, és amelyben a kernel (ring 0) és a felhasználói programok (ring 3) is futnak. A tantárgyban a védett mód a kernel mód szinonimája. Ha a hallgató az x86 rendszerindulásról kérdez, tisztázd, melyik jelentésről van szó.
- **Kernel** – „az operációs rendszer védett módban működő programja, amely felügyeli a felhasználói módú programok működését, és biztosítja hozzáférésüket a rendszer erőforrásaihoz” (4. def.). Két szerepköre: **vezérlőprogram** (a programok életciklusának kezelése, felügyelete, eseménykezelés) és **erőforrás-allokátor**.
- **Rendszerkönyvtár** (system library) – az operációs rendszer részét képező programkönyvtár, amelyet a programok felhasználhatnak működésük során (5. def.). Példa: libc.
- **Rendszerprogram** (system program) – az operációs rendszer részét képező, működésével kapcsolatos feladatot megoldó program (6. def.).
- **Rendszerszolgáltatás** (system service) – olyan folyamatos működésű rendszerprogram, amely képes beérkező feladatok folyamatos megoldására (7. def.). Egyes rendszerekben démonnak (daemon) nevezik.
- **Rendszerhívás interfész** (system call interface) – programozói felület, amely a kernel felhasználói módban működő programok számára nyújtott szolgáltatásait tartalmazza. Ez választja el a védett és a felhasználói módú működést.
- **Rendszerhívás** (system call) – látszólag függvényhívás, valójában üzemmódváltás szoftver megszakítással. Menete Unix alatt: a libc segédfüggvénye előkészíti a paramétereket, és kiadja a SYSCALL utasítást, amely megszakítást generál. A CPU védett módba vált, és a kernel megszakításkezelője végrehajtja a hívást. Végül a kernel visszatér a megszakításból (iret, sysexit), és a libc beállítja a visszatérési értéket.
  **Eltérés:** A tantárgy a rendszerhívást mindig megszakításként írja le, és a SYSCALL/SYSENTER utasításról is azt mondja, hogy megszakítást generál. Az x86 dokumentáció és több tankönyv ezt megkülönbözteti: az `int 0x80` szoftver megszakítás (a megszakításvektor-táblán keresztül), a SYSCALL/SYSENTER viszont külön, gyors rendszerhívó utasítás, amely nem a megszakítási mechanizmust használja. A tankönyvek a rendszerhívást gyakran „trap”-nek nevezik. A tantárgyban a rendszerhívás megszakítással és üzemmódváltással jár.
- **Virtuális rendszerhívás** – a felhasználói címtérben megjelenő speciális kernel memóriaterület, amelyen biztonságosnak ítélt rendszerhívások szoftver megszakítás és üzemmódváltás nélkül érhetők el (Linux: vsyscall, vDSO). A programok nem látják a különbséget, a libc kezeli.
- **A kernel felépítése** – **réteges** (jól definiált interfészekkel), **moduláris** (nem mindig érhető el minden rész: fordítási időben, konfiguráláskor vagy futásidőben tölthető be), **monolitikus** (a kernel részei egyetlen címtérben), **elosztott** (önálló komponensek külön címtérben, üzenetalapú kommunikációval). „A mai kernelek jellemzően moduláris, monolitikus szoftverek” (pl. Linux: vmlinux, Windows: ntoskrnl.exe). **Hibrid kernel:** monolitikus rendszerekkel vegyített mikrokernel (pl. az Apple XNU: Mach mikrokernel + BSD Unix). A Windows tartalmaz mikrokernel-elemeket, de nem mikrokernel felépítésű.
  **Eltérés:** A szakirodalom a Windows NT-alapú kerneleit jellemzően hibrid kernelnek nevezi. A tantárgyban a Windows is a moduláris, monolitikus kernelek közé tartozik.
- **Mikrokernel** – „olyan operációs rendszer kernel, amely csak az alapműködéshez feltétlenül szükséges kódrészleteket tartalmazza, minden más funkciót felhasználói módban működtet” (9. def.). A fóliák szerint egy mini futtatórendszert (memóriakezelés és ütemezés), az eszközkezelők hardverközeli részeit és a programok közötti kommunikációs infrastruktúrát tartalmazza, minden más felhasználói módban fut. A tantárgy a mikrokernelt **elosztott rendszerként** szemlélteti. Előnye a rugalmasság és a megbízhatóság (könnyebb a hibát izolálni), hátránya a lassabb működés és a nehezebb programozás. Új generációs példa: L4 (CPU-regiszterekben is átvihető üzenet, 7 rendszerhívás, 5–15 ezer programsor védett módban).
  **Eltérés:** A szakirodalomban a mikrokernel jellemzően csak a kommunikációt (IPC), az alapvető memóriakezelést és az ütemezést tartalmazza, az eszközkezelők teljes egészükben felhasználói módú szerverként futnak (pl. MINIX 3, seL4). Az „elosztott rendszer” megnevezés a tantárgy szemléltetése.
- **Konténer** – a fóliák szerint „ugyanazon a kernelen független OS-ek”.
  **Eltérés:** Az iparban a konténer a gazdagép kernelét megosztó, elszigetelt felhasználói környezet (Linuxon névterek és cgroupok). Saját kernele nincs, ezért szigorú értelemben nem önálló operációs rendszer.
- **Betöltő szintek** (rendszerindulás) – 0. szintű (ROM) betöltő: BIOS, UEFI vagy boot ROM, hardverinicializálás (POST), a betöltőeszköz kiválasztása. 1. szintű (RAM) betöltő: PC-n az MBR-ben. 2. szintű (OS) betöltő: a PBR/VBR-ben, ismeri az OS-t és a fájlrendszert (Windows: Bootmgr, Linux: GRUB stage2), betölti és elindítja a kernelt. Ezután indul a kernel, majd a felhasználói módú rendszerindulás (Unix: init vagy systemd; Windows: SMSS, Wininit, Winlogon).
  **Eltérés:** A szintek számozása a tantárgy saját beosztása. UEFI-s gépeken a firmware közvetlenül az EFI rendszerpartícióról tölti be az OS betöltőjét, ott nincs MBR-ben tárolt első szintű betöltő.
- **Futási szint** (runlevel) – „egy komplex állapotleírás, amely meghatározza a rendszer működési módját (karbantartás, többfelhasználós, grafikus stb.) és az OS által elvégzett feladatok (nyújtott szolgáltatások) körét”. Jellemzően: 0 leállás, 1 vagy S egyfelhasználós mód, 2–5 többfelhasználós módok (az 5 jellemzően a teljes grafikus mód), 6 újraindítás.

### 3.3. Felhasználói felületek

- **Munkamenet** (session) – feladatcsoport, amely a felhasználói bejelentkezéshez kötődik. Munkavezetője van (session ID), vezérlő terminál kapcsolódhat hozzá, és egy vagy több folyamatcsoportból áll.
- **Folyamatcsoport** (process group) – taszkok összetartozó halmaza. Csoportvezetője (létrehozója) és azonosítója (PGID) van. Bizonyos eseményekről az egész csoport értesül, és egységként vezérelhető.
- **Parancsértelmező** (shell) – a felhasználó parancsait értelmezi. **Belső parancsok:** a parancsértelmező maga hajtja végre őket. **Külső parancsok:** rendszer- és felhasználói programok, amelyeket a parancsértelmező a PATH alapján megkeres és elindít.
- **Grafikus felhasználói felület** (GUI) – WIMP: ablakok, ikonok, menük, mutató. Főbb részei: grafikus parancsértelmező (shell), **ablakkezelő** (window manager: az alkalmazásablakok elhelyezése és megjelenítése; a kompozíciós ablakkezelő a végleges képet az alkalmazások saját kijelzőpuffereiből állítja össze) és **kijelzőszerver** (display server: a GUI és a hardver kapcsolata, felhasználói módban; pl. X11, Wayland).

### 3.4. Feladatkezelés

- **Taszk** (task) – „egy végrehajtás alatt álló program” (def.). Van állapota, kontextusa és életciklusa. A tantárgy gyűjtőfogalma a folyamatra és a szálra.
  **Eltérés:** A tankönyvek általában a „folyamat” (process) szót használják gyűjtőfogalomként. A „task” az iparban rendszerenként mást jelent (Linuxon például az ütemezhető egység).
- **Folyamat** (process) – „egy önálló memóriatartománnyal rendelkező taszk, amely szálakat tartalmazhat” (def.).
- **Szál** (thread) – „egy szekvenciális működésű taszk, amely egy folyamaton belül más szálakkal közös memóriát használ” (def.).
  **Eltérés:** A tankönyvek többségében a folyamat erőforrás-tároló (címtér, nyitott fájlok stb.), amely legalább egy szálat tartalmaz, és az ütemezés egysége a szál. A tantárgyban a folyamat maga is taszk, vagyis végrehajtási egység, és szálakat tartalmazhat.
- **Absztrakt virtuális gép** – a tantárgy saját fogalma: minden taszk úgy működik, mintha saját számítógépen (saját erőforrásokon) futna. A rendszerben N absztrakt virtuális gépet kell M végrehajtó egységre és a fizikai erőforrásokra leképezni (N >> M). Az absztrakt virtuális gép erős szeparációt jelent a taszkok között.
  **Eltérés:** Nem azonos a Virtualizáció fejezet virtuális gépével (VM), és nem szokásos tankönyvi szakkifejezés.
- **Taszk állapota** – adminisztratív jellemző, amely a taszk működésének adott pillanatbeli leírására szolgál (def.). **Életciklus:** az állapotok sorozata a létrehozástól a megszűnésig (def.). Állapotok: létrejön; futásra kész (FK; egyetlen erőforrásra, a processzorra vár); fut (felhasználói módban vagy kernel módban); várakozik (alvó vagy blokkolt: valamilyen eseményre vár); felfüggesztve futásra kész és felfüggesztve várakozik; megszűnik. Unixban a megszűnés előtt **zombi** állapot: a kernel már felszabadította az erőforrásait, de az adminisztratív adatait csak akkor törli, ha a szülő „nyugtázta” a gyerek leállását.
- **Taszkleíró** (task descriptor) – a taszk adminisztratív adatai a kernelben: azonosító (PID, TID), állapot, kontextus, az absztrakt virtuális gép állapotleírói (memóriakezelési adatok, I/O állapot, nyitott fájlok), tulajdonos, jogosultságok, statisztikák. A tankönyvekben ennek a neve PCB (process control block).
- **Végrehajtási kontextus** (execution context) – „egy program végrehajtási állapotának leírója” (def.). **A taszk kontextusa:** a taszk működésének állapotleírója, amely a végrehajtási kontextuson kívül további adminisztratív adatokat is tartalmaz (def.).
- **Kontextusváltás** (context switch) – „az a művelet, amelynek során az éppen futó program kontextusa elmentődik, és egy másik program környezetét tölti be a processzor” (def.). A tantárgy két esetet különböztet meg: **taszkváltás** (taszk → taszk) és **megszakítás** (taszk → kernel, üzemmódváltással). „A megszakítások tehát egyszerre eredményeznek üzemmód- és kontextusváltást is.”
  **Eltérés:** A szakirodalom többsége a kontextusváltást csak a taszkok (folyamatok, szálak) közötti váltásra használja, és megkülönbözteti az üzemmódváltástól (mode switch). Egy megszakítás vagy rendszerhívás üzemmódváltással jár, de ha a kernel ugyanahhoz a taszkhoz tér vissza, az a tankönyvek szerint nem kontextusváltás. A tantárgyban a kernel megszakításkezelőjére váltás is kontextusváltás.
- **Megszakítás** (interrupt) – a tantárgy tágan használja: hardvereszköz jelzése, az időszelet lejárta (óramegszakítás), a rendszerhívás (szoftver megszakítás) és a programhibák (kivételek) is megszakítást váltanak ki, amelyet a kernel megszakítás- (kivétel-) kezelője kezel. A taszkok állapotváltozásai megszakítások hatására következnek be, ezért a kernelek eseményvezéreltek.
  **Eltérés:** Az x86 és sok tankönyv élesen elkülöníti a megszakítást (aszinkron, külső eseményből: interrupt) a kivételtől (szinkron, az utasítás végrehajtásából: exception, például fault vagy trap). A tantárgy a kivételeket, köztük a laphibát, és a rendszerhívást is megszakításként kezeli.
- **Valósidejű működés** (real-time) – „valósidejű működésűnek azt a programot nevezzük, amely egy adott bemenetre meghatározott időn belül nagy valószínűséggel választ állít elő”. Ha a rendszer garantálja az időkereten belüli választ (a valószínűség 1), **kemény valósidejű** rendszerről beszélünk, egyébként lágy valósidejűről.
  **Eltérés:** A szakirodalom a kemény és a lágy valósidejűséget jellemzően a határidő elmulasztásának következményével definiálja (kemény: a határidő elmulasztása rendszerhibának számít; lágy: csak a szolgáltatás minősége romlik), nem valószínűséggel. ZH-kérdésnél a tantárgy valószínűségi megfogalmazását használd.
- **A feladatok jellege** – **CPU-intenzív:** idejének nagy részét a processzoron töltené, kevés I/O-val. **I/O-intenzív:** idejének nagy részét várakozással tölti, kevés processzoridő kell neki. **Memória-intenzív:** egyszerre nagy adatmennyiséget használ; ha van elég memória, CPU-intenzív, ha nincs, I/O-intenzívvé válik.
- **fork() és exec()** – a fork() új folyamatot hoz létre a futó folyamat duplikálásával (valójában csak az adminisztratív adatokat másolja, a memóriát írásvédetten megosztja, lásd COW). Az exec() új programkódot tölt be a futó folyamat címterébe. A fork() szülő–gyerek viszonyt hoz létre. A leálló folyamatok gyerekeit az init (systemd) örökli.

### 3.5. Ütemezés

- **Ütemező** (scheduler) – „a futásra kész és futó állapotok közötti átmenetet vezérlő kernel komponens” (def.).
- **CPU-löket, I/O-löket** (CPU burst, I/O burst) – a taszk processzoron, illetve I/O-ra várakozással töltött szakaszai. CPU-intenzív taszknál a CPU-löketidő, I/O-intenzívnél az I/O-löketidő dominál.
- **Kooperatív és preemptív ütemező** – a kooperatív ütemező erőszakosan (a taszk programjának utasításaitól függetlenül) nem veszi el a processzort: az átmenetet a taszk maga kezdeményezi (pl. várakozó állapotba lép vagy befejeződik). A preemptív ütemező elveheti a processzort a futó taszktól. A tankönyvekben a kooperatív megfelelője a „nonpreemptive”.
- **Körülfordulási idő** (turnaround time) – „a taszk létrejöttétől a megszűnéséig eltelt teljes idő” (def.).
- **Várakozási idő** (waiting time) – „a taszk összes nem futó állapotában eltöltött ideje”, vagyis a futásra kész és a várakozó állapotokban töltött idők összege (def.).
  **Eltérés:** Sok tankönyv (pl. Silberschatz) a várakozási időt csak a futásra kész sorban (ready queue) töltött időként definiálja, az I/O-ra várakozás nem számít bele. A tantárgy számítási feladataiban (ahol nincs I/O) a kettő egybeesik, elméleti kérdésnél viszont a tantárgyi definíciót használd.
- **Válaszidő** (response time) – „az az idő, amely egy esemény bekövetkezte és a taszk arra adott válasza között telik el” (def.).
  **Eltérés:** A tankönyvek ütemezési fejezetei a válaszidőt jellemzően úgy definiálják, mint a kérés beérkezésétől az első válasz megkezdéséig (gyakran: a taszk első CPU-hoz jutásáig) eltelt idő.
- **CPU-kihasználtság** (CPU utilization) – a processzor hasznos munkával töltött idejének aránya. **Átbocsájtó képesség** (throughput): „az időegység alatt elvégzett taszkok száma” (def.). **Rezsiköltség** (overhead): „az ütemező programjának végrehajtására fordított processzoridő” (def.).
  **Eltérés:** A rezsiköltség általános értelemben az operációs rendszer működtetésére fordított minden erőforrás; az ütemezési fejezet definíciója ennek csak az ütemezőre eső része.
- **Ütemezési időskálák** – **Rövid távú ütemezés:** a futásra kész taszkok közül kiválasztja a futó állapotba kerülőket. **Középtávú ütemezés:** azok a már elindult taszkok tartoznak ide, amelyek működését valamilyen okból (jellemzően felhasználói döntésre) kivonjuk a rövid távú ütemezés fennhatósága alól (felfüggesztés). A memóriakezelésben a vergődés kezelése is középtávú ütemezés (a taszkok számának korlátozása). **Hosszú távú ütemezés:** napokban, hetekben, akár hónapokban mérhető időskálán dolgozik, és a feladatok, nem a taszkok ütemezésével foglalkozik (pl. rendszerprogramok által időzített feladatok).
  **Eltérés:** A tankönyvekben (pl. Silberschatz) a hosszú távú ütemező (job scheduler) dönti el, mely munkák kerülnek be a rendszerbe, ezzel a multiprogramozás fokát szabályozza, és másodpercek–percek alatt fut újra. A középtávú ütemező ott elsősorban a folyamatok cserehelyre írását (swapping) jelenti a memóriaterhelés csökkentésére.
- **FCFS** (first come, first served; legrégebben várakozó) – kooperatív, FIFO adatszerkezettel, O(1). **Konvojhatás:** a futásra kész taszkok feltorlódnak egy hosszú CPU-löketű futó taszk mögött, ami magas átlagos várakozási időt eredményez.
- **RR** (round-robin, körforgó) – preemptív, FIFO, időszelettel. Túl nagy időszeletnél FCFS-sé válik, túl kicsinél sok a kontextusváltás, nő a rezsiköltség.
- **SJF** (shortest job first, legrövidebb löketidejű) – a futásra kész taszkok CPU-löketidejük szerint növekvő sorrendben vannak, az ütemező **kooperatív**. Bizonyíthatóan optimális az átlagos várakozási és körülfordulási időre, de a löketidőt becsülni kell.
- **SRTF** (shortest remaining time first) – „az SJF preemptív változata”: ha új taszk lép futásra kész állapotba, és a löketideje kisebb, mint a futó taszk hátralévő ideje, megszakítja a futó taszkot.
  **Eltérés:** A tankönyvekben az SJF lehet kooperatív (nonpreemptive) és preemptív is, és a preemptív SJF másik neve SRTF. A tantárgyban az SJF mindig kooperatív, a preemptív változat neve kizárólag SRTF. Ezért „az SJF preemptív ütemező” állítás a tantárgy szerint hamis.
- **Prioritás** (priority) – „a taszk jellemzője, amely végrehajtásának fontosságát fejezi ki” (def.). Rendszerenként eltér, hogy a nagyobb szám magasabb vagy alacsonyabb prioritást jelent. **Statikus** és **dinamikus** (a taszk életciklusa alatt kiszámított, def.), **külső** (a feladat jellegétől, felhasználói szempontoktól függő) és **belső** prioritás.
- **Kiéheztetés** (starvation) – „az a jelenség, amikor prioritásos ütemezés esetén egy taszkot folyamatosan megelőznek nála magasabb prioritásúak, ezért nem jut processzorhoz” (def.). Másik neve: végtelen blokkolás. A Szinkronizáció fejezet erőforrásokra is használja („kiéheztetés foglalással”: egy taszk folyamatosan foglal egy erőforrást; „kiéheztetés várakoztatással”: nem FIFO várakozási sorban „ragad” egy taszk).
  **Eltérés:** A tankönyvekben a kiéheztetés általánosabb: bármely taszk határozatlan ideig tartó várakozása egy erőforrásra, nem csak a prioritásos ütemezésben.
- **Öregítés** (aging) – „a futásra kész taszk prioritásának növelése az ebben az állapotában eltöltött idejével arányosan” (def.). A kiéheztetés ellenszere.
- **Többszintű ütemező** (multilevel scheduler) – a futásra kész taszkokat több különálló halmazban tartja nyilván, és a halmazok és azok elemei közül különböző algoritmusok szerint választ (def.). **Statikus:** nem helyez át taszkokat a halmazok között. **Dinamikus:** a taszkok halmazokhoz rendelését működés közben megváltoztathatja (felfelé és lefelé lépés). **MFQ** (multilevel feedback queue, többszintű visszacsatolt sorok): az időszeletét kihasználó taszk lentebb lép, a várakozó állapotba kerülő fentebb. Így a taszkokat CPU-löketidejük szerint válogatja szét, és előbb a rövid löketidejűeknek biztosít processzort.
- **Prioritásinverzió** (priority inversion) – egy alacsonyabb prioritású taszk birtokol egy erőforrást, amelyre egy magasabb prioritású vár, így a taszkok nem a prioritások sorrendjében futnak. Kezelése: **prioritásöröklés** (priority inheritance). Ennek korlátai: túl messzire gyűrűzhet a prioritásnövelés, más is várhat az erőforrásra, és valósidejű működésnél nem jó megoldás.
  **Eltérés:** A szakirodalom klasszikus esete egy harmadik, közepes prioritású taszkot is tartalmaz: ez kiszorítja az erőforrást birtokló alacsony prioritásút, így a magas prioritású várakozása korlátlanná válik (pl. a Mars Pathfinder esete). A prioritásöröklést és a prioritásplafon-protokollt a valósidejű rendszerek széles körben használják (pl. POSIX PTHREAD_PRIO_INHERIT). A tantárgy a korlátait hangsúlyozza.
- **Processzoraffinitás** – laza (soft) és kemény (hard) affinitás, processzorhalmaz-affinitás. A taszk lehetőleg ugyanazon a processzoron fusson (gyorsítótár, NUMA memória). A terheléselosztás ezzel ellentétes szempont.

### 3.6. Memóriakezelés

- **Virtuális tárkezelés** (virtual memory) – a taszkok virtuális címeket használnak, amelyeket a processzor **MMU**-ja (memory management unit) alakít fizikai címekké. Feladatai: címleképezés, lapozás (a virtuális és a fizikai memória egyforma méretű részekre bontása és megfeleltetése), cserehely (a fizikai memória bővítése háttértárral).
- **Lap, keret, laptábla** – a virtuális címtartomány részei a **lapok** (page), a fizikai tartományéi a **keretek** (frame). Összerendelésüket a **laptábla** (page table) tárolja; minden taszknak saját laptáblája van. A **kerettábla** a fizikai keretek leírója (szabad/foglalt, módosított, hivatkozásszámláló: hány laptábla-bejegyzés hivatkozik a keretre). A **diszk blokk leíró** (cserehely-térkép) a cserehely blokkjainak leírója.
- **TLB** (translation lookaside buffer) – „olyan gyorsítótár, amely lapok és keretek legutóbbi megfeleltetését tárolja a processzoron belül” (def.). A programok lokalitására épít.
  **Eltérés:** A Kommunikáció fejezet szerint a gyakori kontextusváltás miatt „a TLB állandóan kiürül”. A mai processzorokon a TLB-bejegyzések címtér-azonosítóval (ASID, PCID) címkézhetők, így taszkváltáskor nem kell a teljes TLB-t üríteni.
- **Laphiba és védelmi hiba** – az MMU kétféle hibát jelez megszakítással: **laphiba**, ha a hivatkozott laphoz nem tartozik érvényes keret (valid bit = 0), és **védelmi hiba**, ha a hozzáférés sérti a lap védelmét (pl. írás írásvédett lapra). A laphibát a kernel kezeli: betölti a lapot a cserehelyről (vagy előállítja), frissíti a laptáblát, majd az MMU megismétli a címleképezést.
  **Eltérés:** Az x86-on mindkettő ugyanaz a kivétel (#PF, page fault), az okot hibakód jelzi. A tankönyvek a laphibát kivételnek (szinkron eseménynek) nevezik, nem hardver megszakításnak (lásd: Megszakítás, Feladatkezelés).
- **Cserehely** (swap area) vagy **lapozófájl** (page file) – a háttértáron lefoglalt terület, ahol a lapok tartalma a keretek helyett tárolható. A CPU közvetlenül nem éri el, és nagyságrendekkel lassabb a RAM-nál. **Tárcsere** (swapping): túlterheléskor egy felfüggesztett taszk összes lapjának kiírása.
- **Igény szerinti kitöltés** (fill-on-demand) – a memóriafoglalás csak a laptáblában történik meg (pl. zero-fill, fill-from-text bejegyzés), a keretet csak az első hivatkozáskor fellépő laphiba kezelése foglalja le.
- **COW** (copy-on-write, másolás írás esetén) – a fork() csak a laptáblát duplikálja, a kereteket nem. A közös lapokat írásvédetté teszi, és beállítja rajtuk a COW jelzőbitet. Ha valamelyik taszk írna, az MMU megszakítást generál, a kernel ekkor másolja le a lapot.
  **Eltérés:** A jegyzet a COW-t a deduplikáció (azonos tartalmú keretek összevonása) kapcsán vezeti be. Az iparban a COW elsősorban „lusta másolás” (a másolat csak íráskor készül el, pl. fork() után). A deduplikáció (pl. Linux KSM) külön technika, amely utólag vonja össze az azonos tartalmú lapokat, és a COW-ra épít.
- **Lapozási stratégiák** – **igény szerinti lapozás** (demand paging): csak laphibakor fut, és csak a hivatkozott lapot hozza be. **Előretekintő lapozás** (anticipatory paging): több lapot hoz be, megpróbálja kitalálni, mire lesz szükség (lokalitás, korábbi laphibák).
- **Lapcsere-algoritmusok** – **Optimális:** azt a lapot cseréli, amelyre legkésőbb lesz szükség (jövőbelátás kellene hozzá). **FIFO:** a legrégebben behozott lapot cseréli; több kerettel időnként több laphiba keletkezhet (Bélády-anomália). **Újabb esély** (second chance, SC): FIFO-sorrendben halad, de a hivatkozott (referenced) bitű lapnak még egy esélyt ad. **Óra** (clock): az SC körkörös listával és mutatóval, az adatmozgatás megspórolásával. **LRU** (least recently used, legrégebben nem használt): a lapokat a legutóbbi használatuk ideje szerint rendezi, és a legrégebben használtat cseréli; csak hardvertámogatással érdemes megvalósítani. **LFU** (least frequently used, legkevésbé használt): az OS által vezetett használati számlálók alapján a legkisebb számlálójú lapot cseréli. **NRU** (not recently used): az SC finomított változata, amely a módosított bitet is figyeli, hogy a kiválasztott lapot lehetőleg ne kelljen a cserehelyre menteni. A tantárgy a FIFO-t **előrenézőnek** („nem érdekli a múlt”), az SC-t, az órát és az LRU-t **hátranézőnek** nevezi.
  **Eltérés:** A jegyzet az LFU-t az LRU közelítéseként mutatja be. A szakirodalomban az LFU önálló stratégia (a hivatkozások száma szerint dönt), az LRU szoftveres közelítése pedig az NFU- vagy „aging” algoritmus. Az „előrenéző” és a „hátranéző” a tantárgy saját kifejezése.
- **Lokális és globális lapcsere** – a felszabadítandó keretet az aktuális taszk lapjai közül (lokális) vagy az összes lap közül (globális) választja.
- **Vergődés** (thrashing) – a gyakori laphibák miatt a teljesítmény jelentősen romlik. A laphiba-gyakoriság (page fault frequency, PFF) növekedésével a CPU-kihasználtság egy ponton zuhanni kezd. A taszkok számának korlátozásával (középtávú ütemezéssel) kezelhető, de jobb elkerülni.
- **Tárba fagyasztás** (page locking) – az újonnan behozott és az I/O művelet alatt álló lapokat egy ideig védelem (page lock bit) óvja a lapcserétől. I/O esetén a zárolás a művelet végéig tart, frissen behozott lapnál az első hivatkozás oldja fel.
- **Laplopó** (page daemon, kswapd) – rendszeres időközönként (vagy a kernel kérésére) felébredő taszk, amely a szabad keretek számát két határérték között tartja.

### 3.7. Kommunikáció

- **A kommunikáció két alapsémája** – **közös memórián keresztül** és **üzenetváltással**.
- **PRAM modell** – a közös memórián keresztüli kommunikáció modellje: a taszkok párhuzamosan, egymástól függetlenül használnak egy közös memóriaterületet. Ütközésfeloldási szabályai: olvasás–olvasás: mindkettő a memória tartalmát adja vissza; olvasás–írás: az olvasás vagy a régi, vagy az új értéket adja vissza; írás–írás: a két érték valamelyike kerül a memóriába. A műveletek nem keverednek, de az egyszerre beérkező kérések sorrendje nem definiált, ezért a párhuzamos kéréseket szinkronizációval össze kell hangolni. Példák: egy folyamat szálai, osztott memória, memóriába ágyazott fájlelérés (mmap).
- **Az üzenetváltás jellemzői** – **Címzés:** direkt (a küldő és a fogadó is megnevezi a másikat), indirekt (postaládán keresztül), aszimmetrikus (csak a küldő oldalon direkt), többes (multicast, broadcast). **Szinkronitás:** szinkron adatátvitelnél a Küld() és a Fogad() blokkoló művelet; aszinkronnál nem blokkol, az eredményt ellenőrizni kell. **Adatátviteli szemantika:** másolat (mindkét félnek saját példánya van), megosztás (ugyanazt használják, a módosítás globális), mozgatás (a küldő elveszíti a hozzáférést).
- **A megoldások besorolása** – a tantárgy szerint direkt és aszimmetrikus: jelzés (signal), szemafor, hálózati kommunikáció (socket), távoli eljáráshívás (RPC). Indirekt: postaláda, üzenetsor, csővezeték.
  **Eltérés:** A szemafor a szakirodalomban szinkronizációs eszköz, nem címzéses kommunikációs csatorna. A socket kétirányú kommunikációs végpont, amely a kapcsolat felépítése után szimmetrikusan használható. A tantárgy a kliens–szerver modell miatt (a kliens a szerver címét adja meg, a szerver bárkitől fogad) tekinti a socketet és az RPC-t aszimmetrikusnak.
- **Jelzés** (signal) – értesítés eseményekről (kivételek, értesítések, riasztások). Kétfázisú: keltés és kézbesítés (kezelés). Kezelése kezelőfüggvénnyel vagy figyelmen kívül hagyással történik. Nem minden jelzés kezelője írható felül (pl. a SIGKILL-é nem).
- **Osztott memória** (shared memory) – beállítás után rendszerhívás nélküli (nincs rezsiköltség), rendkívül gyors (zero-copy) kommunikáció, korlátos kapacitással. A kölcsönös kizárást a programozónak kell megvalósítania (pl. szemaforokkal). A tantárgy összehasonlításában az adatmennyiség szerint: osztott memória: kicsi, csővezeték: közepes, socket: nagy.
  **Eltérés:** Az iparban az osztott memóriát éppen nagy adatmennyiség gyors, másolás nélküli átadására használják. Mérete a beállított korlátig tetszőleges.
- **Csővezeték** (pipe) – folyamatok közötti adatátvitel csak szülő–gyerek (leszármazott, testvér) viszonylatban. Adatfolyam (nincs üzenethatár, nincs adattípus), egyirányú (író → olvasó; több író és olvasó is lehet), korlátos kapacitású.
- **Elnevezett csővezeték** (named pipe, FIFO) – független folyamatok között is működik, fájlrendszeri bejegyzéssel azonosítható (mkfifo). A tantárgy szerint kétirányú kommunikációra is alkalmas: mindkét fél megnyithatja olvasásra és írásra is. Az adat azonban egyszerre csak egy irányban áramlik rajta (félduplex), teljes duplex kommunikációra nem alkalmas; valódi, egyidejű kétirányú párbeszédhez jellemzően két FIFO kell.
  **Eltérés:** A tankönyvek és a POSIX a FIFO-t inkább egyirányú csatornaként kezelik: a POSIX nem definiálja a FIFO olvasásra és írásra együttes (O_RDWR) megnyitását.
- **Üzenetsor** (message queue) – korlátos méretű, diszkrét (típussal ellátott) üzenetek továbbítása, jellemzően indirekt módon (az üzenetsoron keresztül), akár rendszerek között is. A fogadó típus szerint szűrhet.
- **Postaláda** (mailbox) – véges számú (gyakran egyetlen) korlátos méretű üzenet; a postaláda címezhető, nem a fogadó.
- **Hálózati kommunikáció** (socket) – a socket (hálózati csatoló) a kommunikáció végpontjának (logikai) azonosítója. Kliens–szerver modell, sokféle protokoll és címzés.
- **Távoli eljáráshívás** (RPC) – egy másik taszk programjában lévő eljárás meghívása, hálózati kommunikációra építve, adatkonverzióval (implementációfüggetlen formátum, pl. XDR). Interfészleírásból (IDL) kliens csonk és szerver csontváz generálható.
- **A késleltetés okai az üzenetváltásnál** – rendszerhívások (megszakítás, kontextusváltás, átütemezés), adatmásolás (taszk1 címtér → kernel → taszk2 címtér), sok kontextusváltás. A PRAM modell a virtuális memóriakezelésre támaszkodik, ezért nincs ilyen többletköltsége.

### 3.8. Szinkronizáció

- **Szinkronizáció** – „a taszkok működésének összehangolása a művelet-végrehajtás időbeli korlátozásával”. Céljai: versenyhelyzetekben a konzisztencia, együttműködésben a műveleti sorrend. Alapformái: **kölcsönös kizárás** (mutual exclusion; a taszkok egymást kizáró működése), **egyidejűség** vagy **randevú** (a taszkok megadott műveletei egyszerre kezdődjenek el), **előírt végrehajtási sorrend** vagy **precedencia** (adott műveletek meghatározott sorrendben hajtódjanak végre).
- **Versenyhelyzet** (race condition) – egyetlen CPU esetén is kialakulhat, mert egy taszk futása félbeszakadhat, és másik taszk kezdhet el futni.
- **Kritikus szakasz** (critical section) – „utasítások egy olyan sorozata, amelyet egy időben a taszkoknak csak egy korlátozott halmaza (T_C) hajthat végre, azaz |T_C| ≤ N”. Működési szabályai: ha |T_C| < N, egy belépésre váró taszk beléphet; egy belépésre váró taszkot csak véges számú másik előzhet meg; a kritikus szakaszban lévő taszk csak véges számú utasítást hajthat végre. Osztott memória írásánál N = 1, K darab erőforrás közös használatánál N = K.
  **Eltérés:** A tankönyvekben a kritikus szakaszban egyszerre legfeljebb **egy** taszk lehet (ez a kölcsönös kizárás). K darab erőforrás közös használatát ott számláló szemaforral oldják meg, de azt nem nevezik kritikus szakasznak. A tantárgy N-re általánosít; a tankönyvi eset az N = 1.
- **Atomi műveletek** – **TSL** (test-and-set lock): IGAZ-ra állít egy bitet, és visszaadja a régi értékét. **CAS** (compare-and-swap): ha a változó értéke a megadott érték, módosítja, és visszaadja a régi értékét. A megszakítások letiltása csak egyprocesszoros esetben működhet.
- **Zárolási eszközök** – **Lock bit:** egybites, oszthatatlan művelettel rendelkező zárolási eszköz, pl. a TSL. **Mutex:** egy kritikus szakasz védelmére alkalmazott zárolási eszköz, amely jellemzően blokkolja a taszkot, azaz kontextusváltással jár. **Spinlock:** olyan lock, mutex vagy szemafor, amely aktívan várakozik („busy waiting”); rövid kritikus szakaszokhoz kiváló (megspórolja a kontextusváltást), a kernelben is ezt használják rövid zárolásra. **ReaderWriterLock:** tetszőleges számú olvasó beléphet; az író blokkolódik, amíg minden olvasó ki nem lép. **RecursiveLock:** a zár birtokosa blokkolás nélkül újra megkaphatja a zárat.
- **Szemafor** (semaphore) – két atomi művelettel támogatott adattípus. **P(S):** vár, amíg a szemafor értéke eggyel csökkenthető lesz (jellemzően blokkoló). **V(S):** eggyel növeli az értéket (nem blokkol). **Bináris szemafor (mutex):** értékkészlete {0, 1}; **számláló típusú szemafor:** nemnegatív egészek.
  **Eltérés:** A tantárgy a bináris szemafort a mutex szinonimájaként kezeli. Az iparban (pl. POSIX pthread_mutex) a mutexnek tulajdonosa van: csak az oldhatja fel, aki lezárta, és lehet rekurzív vagy prioritásöröklő. A bináris szemaforra ezek nem jellemzők, bármely taszk kiadhatja rá a V műveletet.
- **Termelő–fogyasztó probléma** – kölcsönös kizárás (a raktár konzisztenciája) és precedencia (a fogyasztó üres raktárnál, a termelő tele raktárnál várjon).
- **Író–olvasó probléma** – a tantárgyban egy közösen használt változó (egypéldányos erőforrás) konzisztenciájának biztosítása egyetlen szemaforral, olvasókra és írókra egyaránt. **Többszörös olvasók problémája:** sok olvasó és kevés író esetén felesleges blokkolni az olvasókat, ha nincs folyamatban írás. Megoldása (olvasószámláló + írózár) a ReaderWriterLock működési elve.
  **Eltérés:** A tankönyvekben az „író–olvasó probléma” (readers–writers problem) eleve azt a feladatot jelenti, hogy több olvasó egyszerre olvashasson, az író pedig kizárólagosan írjon. Ez a tantárgyban a „többszörös olvasók problémája”.
- **Holtpont** (deadlock) – „taszkok egy H halmazában található valamennyi taszk olyan eseményre vár, amelyet csak H-n belüli taszkok idézhetnek elő”. Feltételei: kölcsönös kizárás, foglalva várakozás, nincs erőszakos erőforrás-elvétel, körkörös várakozás. Kezelése: nem veszünk róla tudomást („strucc algoritmus”); észleljük és erőszakosan feloldjuk; holtpontmentesre tervezzük (valamelyik feltételt kizárjuk); futásidőben ellenőrizzük a foglalásokat (biztonságos állapot). Egypéldányos erőforrásoknál kört keresünk az erőforrás-allokációs gráfban (O(N²)), többpéldányosoknál bankáralgoritmust használunk (M·N²).
- **Optimista zárolás** – nem zárol, hanem észleli és javítja a hibát: BEGIN, MODIFY, VALIDATE, majd COMMIT vagy ROLLBACK. Kevés konfliktusnál javul a teljesítmény, soknál jelentősen romlik.
- **Zárolásmentes és várakozásmentes algoritmusok** (lock-free, wait-free) – zárolásmentes: az erőforráson mindig történik valamilyen hasznos művelet. Várakozásmentes: zárolásmentes, és emellett minden művelet véges időn belül végrehajtható. Mindkettő kizárja a holtpontot.

### 3.9. Fájl- és tárolórendszerek

- **Alapfogalmak** – **Fájl** (állomány): az adattárolás logikai egysége, neve van (esetenként név + kiterjesztés). **Könyvtár** (directory): a szervezés logikai egysége, fájlok és könyvtárak halmaza. **Kötet** (volume, meghajtó): fájlok és könyvtárak tárolásának logikai egysége, fizikai tárolási egységhez (pl. partícióhoz) rendelhető. **Fájlrendszer** (filesystem): fájlok és könyvtárak tárolásának megvalósítása. **Partíció** (partition): a háttértár szervezési egysége, fájlrendszer tárolására képes.
- **Elérési út** (path) – abszolút (a fa gyökerétől) vagy relatív (egy másik csomóponttól, pl. a munkakönyvtártól). A fájlrendszer irányított fával ábrázolható, a linkek irányított gráffá bővítik.
- **Rögzített link** (hard link) – a tantárgy szerint „több fájl ugyanarra az adatra hivatkozik”. **Szimbolikus link** (symlink, soft link): egy másik fájlrendszeri elemre (fájlra, könyvtárra) mutat.
  **Eltérés:** Pontosabban a hard link ugyanannak az egy fájlnak (inode-nak) több könyvtárbejegyzése (neve). Nem több fájlról van szó, ezért a fájl adatai csak az utolsó név törlésekor szabadulnak fel.
- **POSIX jogosultságok** – 3 × 3 bit: {tulajdonos, csoport, mások} × {olvasás, írás, futtatás}. A tantárgy szerint könyvtárak használatához olvasás és „futtatás” is kell. Speciális jogok: SETUID és SETGID (futási tulajdonos, illetve csoport; kockázatos), sticky bit (csak a tulajdonos törölhet). **POSIX ACL:** rugalmasabb, kiterjesztett hozzáférés-szabályozás (pl. egyes felhasználókra vagy csoportokra).
  **Eltérés:** Unixon a könyvtár x (futtatás) joga elég ahhoz, hogy belépjünk, és a benne lévő ismert nevű fájlokat elérjük. Az r (olvasás) jog csak a tartalom kilistázásához kell.
- **Időbélyegek** – ctime: a metaadatok változása (nem a létrehozás ideje!), mtime: az adatok módosítása, atime: az utolsó olvasás.
- **Elérési módok** – **soros elérés** (sequential access): az adatokat tárolási sorrendben olvassuk vagy írjuk. **Közvetlen elérés** (direct access): az adatok rögzített méretű részei tetszőleges sorrendben elérhetők.
- **Fájlleíró és nyitott fájl objektum** – megnyitáskor a kernel létrehozza a nyitott fájl objektumot (megnyitási mód, fájlmutató, metaadatok, lehetséges műveletek), és ezt a fájlleíró (file descriptor) azonosítja.
- **Ajánlott és kötelező zárolás** – **ajánlott** (advisory): az OS csak eszközöket biztosít, a betartását nem kényszeríti ki, a taszkok számára opcionális. **Kötelező** (mandatory): kernelmechanizmusok biztosítják, a rendszerhívások kikényszerítik.
- **Adatblokkok allokációja** – **folytonos** (töredezettség); **láncolt listás** (soros elérésre hatékony, láncszakadásra érzékeny; változata a FAT); **indexelt** (közvetlen elérésű, nagy index esetén többszörösen indirekt címtábla; a tantárgy példájában 12 direkt, egy egyszeres és egy kétszeres indirekt blokkcím).
- **Szabad blokkok nyilvántartása** – bittérkép (a tantárgyban 1 = szabad, 0 = foglalt), láncolt lista, hierarchikus módszerek.
- **Blokkgyorsítótár** (buffer cache) – a memória gyorsítótárként a háttértár blokkjaihoz (egységes blokkgyorsítótár, Linux: page cache). **Írásáteresztő gyorsítótár** (write-through): azonnal a háttértárra ír, lassú, de megbízható. **Pufferelt gyorsítótár:** csak időnként ír ki (flush, sync), nagyobb teljesítményű, de kevésbé megbízható.
  **Eltérés:** A tankönyvekben a „pufferelt gyorsítótár” neve visszaíró gyorsítótár (write-back cache).
- **Naplózó fájlrendszer** (journaling) – a napló a háttértáron lévő, szekvenciálisan írható körpuffer, amely az elvégzendő műveleteket (metaadatokat, esetleg adatokat) tartalmazza. Tranzakcióalapú: a tranzakció akkor zárul, amikor minden művelete bekerült a naplóba, és induláskor a rendszer feldolgozza a naplót. **Log-strukturált fájlrendszer:** maga a napló a fájlrendszer. **Copy-on-write fájlrendszer** (pl. ZFS, btrfs): másolt adatokon ír, majd átírja a metaadatokat.
- **VFS** (virtuális fájlrendszer) – implementációfüggetlen fájlrendszer-interfész, többféle fájlrendszer egységes, egyidejű támogatására: fs → vfs, inode → vnode.
- **RAID** (Redundant Array of Inexpensive/Independent Disks) – virtuális tárolórendszer. **RAID 0:** csíkozás N diszkre; gyorsabb, a kapacitás összeadódik, de diszkhibánál elvész az adat. **RAID 1:** tükrözés; megbízható, a kapacitás egy diszké, az írás lassul. **RAID 5:** N adatblokk + 1 paritásblokk, csíkozott paritással; egy diszk hibája ellen véd, a kapacitás egy diszknyivel csökken, a tantárgy szerint a teljesítménye a RAID 0-hoz közeli. **RAID 6:** két paritás, két diszk hibája ellen véd.
  **Eltérés:** A RAID 5 olvasási teljesítménye valóban a RAID 0-éhoz közeli, de írásnál a paritás frissítése (olvasás–módosítás–írás) miatt jelentősen lassabb.
- **LVM** (logikai kötetkezelés) – fizikai kötet (PV, részei a physical extentek), logikai kötet (LV, részei a logical extentek, amelyek PE-kre képződnek le; a fájlrendszer erre kerül), kötetcsoport (VG, a virtuális tároló).
- **Hálózati tárolás** – **NAS:** fájlszintű hálózati tároló (pl. SMB/CIFS). **SAN:** blokkszintű (pl. iSCSI, Fibre Channel). **Elhelyezkedés-átlátszóság:** a fájlok megnevezése nem utal az elhelyezkedésükre. **Elhelyezkedés-függetlenség:** a megnevezés nem változik az adatok áthelyezésekor. **Állapottároló** (stateful) és **állapotmentes** (stateless) kiszolgáló.

### 3.10. Virtualizáció

- **Virtualizáció** – „erőforrás virtuális (szoftveres) változatának létrehozása, amely az eredetire támaszkodva, ahhoz hasonlóan, de attól elválasztott módon működik”. A gazda (host) biztosítja az erőforrást, a vendég (guest) használja. Fajtái: **rendszervirtualizáció** (teljes rendszer, pl. VMware Player), **folyamatvirtualizáció** (API/ABI, pl. Java VM), **infrastruktúra-virtualizáció** (pl. hálózat, tárolórendszer).
- **VMM és hypervisor** – **VMM** (virtuális gép monitor): a virtuális gépeket felügyelő program. **Bare metal (1. típusú):** a hardvert a VMM kezeli, a gazdagépen nem futnak más alkalmazások, és „a VMM neve ebben az esetben hypervisor”. **Hosted (2. típusú):** a hardvert egy OS kezeli, a VMM egy alkalmazás a gazdagépen.
  **Eltérés:** Az iparban a hypervisor és a VMM szinonimák, és a „2. típusú hypervisor” (pl. VirtualBox) bevett kifejezés. A tantárgyban a hypervisor csak az 1. típusú VMM neve. A „VMM” rövidítést a tantárgy a virtuális memóriakezelőre is használja, ezért a szövegkörnyezetből derül ki, melyikről van szó.
- **Natív virtualizáció és paravirtualizáció** – a tantárgy szerint a fizikai és a virtuális hardver megfeleltetése lehet transzparens (**natív virtualizáció**: hardvertámogatással vagy futásidejű bináris átírással), vagy történhet „más hardver képében” (**paravirtualizáció**: a fizikaihoz hasonló, de nem megegyező virtuális hardver). A CPU virtualizálásánál a paravirtualizáció **forráskódátírás**: a vendég OS forráskódját fejlesztési időben alakítják át, a privilegizált utasításokat VMM-hívásokra cserélik. Hatékony, de fejlesztői támogatást igényel.
  **Eltérés:** Az iparban a paravirtualizáció lényege, hogy a vendég tud a virtualizációról, és hypercallokkal vagy paravirtualizált eszközmeghajtókkal (pl. virtio) együttműködik a hypervisorral. Ma jellemzően a hardvertámogatott virtualizáció mellett csak az I/O-t paravirtualizálják; a teljes CPU-paravirtualizáció (pl. Xen PV) visszaszorult.
- **A CPU virtualizálása** – **tiszta emuláció:** virtuális hardveren hajtja végre az utasításokat, nem hatékony. **Trap and emulate:** a privilegizált utasításokat elkapja és helyettesíti, a többit közvetlenül végrehajtja; hatékony, de hardvertámogatást igényel. **Bináris átírás:** a VMM a privilegizált utasításokat végrehajtás előtt (futásidőben) átírja. **Paravirtualizáció:** lásd fent.
  **Eltérés:** A virtualizálhatóság klasszikus feltétele (Popek–Goldberg) az **érzékeny** (sensitive) utasításokra vonatkozik. Az x86 eredeti problémája éppen az volt, hogy egyes érzékeny utasítások nem privilegizáltak, ezért nem váltanak ki trapot. A tantárgy egyszerűsítve „privilegizált utasításokról” beszél.
- **A memória virtualizálása** – kétszeres címfordítás (vendég virtuális → vendég fizikai → gazda fizikai), hardvertámogatás nélkül nagyon költséges. Hardveres megoldás: beágyazott laptáblák és TLB-címkézés (Intel EPT, AMD RVI).
- **Az I/O virtualizálása** – szoftveres emuláció (transzparens, de nem hatékony), paravirtualizáció (speciális eszközmeghajtó a vendégben; hatékonyabb), hardveres virtualizáció (Intel VT-d, AMD IOMMU, PCI IOV).
- **Felhőszolgáltatások** – **IaaS:** teljes (virtuális) hardver, saját OS telepíthető. **PaaS:** futtatókörnyezet saját alkalmazásokhoz. **SaaS:** előre telepített szoftverszolgáltatás.

## 4. Önellenőrzés

A skillhez tesztkészlet tartozik (a `tesztek/` mappában), amellyel ellenőrizhető, hogy egy adott MI-rendszerben megbízhatóan működik-e:

- `opre-fogalmak-kerdesek.json`: csak az azonosítók és a kérdések;
- `opre-fogalmak-megoldokulcs.json`: az elvárt válaszok, a kötelező és a tiltott elemek, valamint az értékelés szabályai.

A teszt két lépésből áll, két különböző MI-vel, mert a saját válaszait értékelő MI hajlamos elnéző lenni:

1. **Válaszadás:** a tesztelt MI csak a kérdésfájlt kapja meg, és minden kérdésre úgy válaszol, ahogy egy hallgatónak, az azonosítóval együtt. A megoldókulcs ebben a beszélgetésben ne szerepeljen.
2. **Értékelés:** egy másik MI (vagy legalább másik modell, új beszélgetésben) a megoldókulcs alapján, annak szabályai szerint értékeli a mentett válaszokat.

Ha a felhasználó azt kéri, hogy te futtasd le a tesztet, végezd el az 1. lépést, majd mondd el, hogy az értékelést egy másik MI-vel kell elvégezni. A részletes útmutató a skill repójának README-jében található.

A tesztfájlok nem forrásai a tananyagnak: hallgatói kérdésre továbbra is a 3. fejezet alapján válaszolj. Ha a megoldókulcs és a fogalomtár ellentmond egymásnak, a fogalomtár az irányadó, és az eltérést jelezd.
