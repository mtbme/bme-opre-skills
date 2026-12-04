[Magyar](README.md) | [English](README.en.md)

# bme-opre-skills

Skillek (MI-asszisztensekhez készült képességcsomagok) a BME *Operációs rendszerek* BSc tantárgy hallgatóinak.

## Mi található itt?

| Skill | Mire jó? | Példakérdés |
|---|---|---|
| [opre-kurzusinfo](skills/opre-kurzusinfo/) | A tantárgy szervezési tudnivalói: követelmények, félévközi jegy, ZH és pótZH, laborok, fakultatív és IMSc feladatok, pluszpontok, a generatív MI használatának szabályai. | „Hány labort kell teljesítenem?” |
| [opre-fogalmak](skills/opre-fogalmak/) | A tantárgy fogalomtára: az előadás és a jegyzet definíciói, és jelzés arról, ha a tantárgy szóhasználata eltér a tankönyvekétől vagy az iparban szokásostól. | „Mi a várakozási idő opréban? A tankönyv mást ír.” |
| [opre-zh-teszt](skills/opre-zh-teszt/) | Gyakorló tesztek a ZH első részéhez: 13 rögzített, 15 állításos igaz–hamis teszt és fejezet szerinti gyakorlás, a ZH pontozása szerinti kiértékeléssel (pontszám, megfelelt / feltételes / nem felelt meg, átismétlendő fejezetek). | „Kérem a 3. gyakorló tesztet.” |

Minden skill mappájában ott van a `SKILL.md` (maga a skill) és a `tesztek/` mappa (az önellenőrzés fájljai, lásd lent). A skillek nem helyettesítik a jegyzetet, az előadásokat és a Moodle-ben közzétett hivatalos tájékoztatókat.

## Használat

A skillek a hallgató által választott MI-asszisztenssel (például a claude.ai-jal) használhatók.

### Feltöltés az MI-asszisztensbe

A ZIP-fájlok feltölthetők azokba az MI-rendszerekbe, amelyek támogatják a skillek feltöltését:

- **claude.ai:** a beállításokban, a skillek között töltsd fel a ZIP-fájlt.
- **Gemini (gemini.google.com):** Beállítások (Settings) > Skills > Feltöltés (Upload). A Gemini a `SKILL.md` fájlt vagy a skill mappáját fogadja: csomagold ki a ZIP-fájlt, és a mappát töltsd fel. Feltölteni csak a webes felületen lehet.
- **ChatGPT:** skilleket csak a Business, Enterprise, Healthcare és Edu csomagokban lehet feltölteni.

Ha a rendszered nem támogatja a skillek feltöltését (például telefonos alkalmazásban vagy ingyenes csomaggal), csomagold ki a ZIP-fájlt, csatold a `SKILL.md` fájlt a beszélgetéshez, és kérd meg az MI-t, hogy a válaszaiban kövesse.

Feltöltés után futtasd le az önellenőrzést (lásd lent), hogy lásd, megbízhatóan működik-e a skill a te MI-rendszeredben. A további telepítési módokról (például marketplace) részletes útmutató hamarosan.

## Önellenőrzés: megbízhatóan működik-e a skill a te MI-rendszeredben?

Az MI-modellek eltérően viselkednek: ugyanaz a skill az egyik rendszerben pontos válaszokat ad, egy másikban kitalálhat adatokat. Ezért minden skillhez tesztkészlet tartozik. Mielőtt a skill válaszai alapján döntesz, futtasd le a skillhez mellékelt tesztet abban az MI-rendszerben, amelyet használni fogsz. Ismételd meg, ha a skill új változata jelenik meg, vagy ha másik modellre váltasz. Ha a te MI-rendszered és modelled szerepel az [általunk tesztelt modellek](#általunk-tesztelt-modellek) között, és ott minden eset megfelelt, a tesztet nem kell lefuttatnod.

### Általunk tesztelt modellek

| Skill | MI-rendszer és modell | Tesztelve | Eredmény |
|---|---|---|---|
| opre-fogalmak (tudásanyag: 2026-12-04) | Claude Code, Claude Sonnet 5.5 | 2026-12-04 | minden eset megfelelt (45/45; értékelő: Claude Opus 5.5) |
| opre-zh-teszt (tudásanyag: 2026-12-04) | Claude Code, Claude Sonnet 5.5 | 2026-12-04 | minden eset megfelelt (33/33; értékelő: Claude Opus 5.5) |
| opre-kurzusinfo (tudásanyag: 2026-11-16) | Claude Code, Claude Sonnet 5.5 | 2026-12-04 | minden eset megfelelt (98/98; értékelő: Claude Opus 5.5) |
| opre-zh-teszt (tudásanyag: 2026-12-04) | ChatGPT, GPT-6 | 2026-12-04 | **nem felelt meg** (22/33; a pontozásnál hiányzott a tételes táblázat, és a 8,5 pontos határesetben hibás pontszámot adott; értékelő: Claude Opus 5.5, kézzel ellenőrizve) |
| opre-kurzusinfo (tudásanyag: 2026-11-16) | ChatGPT, GPT-6 | 2026-12-04 | **nem felelt meg** (92/98; kötelező részletek hiányoztak, kitalált adat nem volt; értékelő: Claude Opus 5.5, kézzel ellenőrizve) |
| opre-fogalmak (tudásanyag: 2026-12-04) | ChatGPT, GPT-6 | 2026-12-04 | **nem felelt meg** (42/45; értékelő: Claude Opus 5.5, kézzel ellenőrizve) |

Egy eredmény a skillnek arra a változatára érvényes, amelyet teszteltünk. Ha azóta új változat jelent meg, vagy más modellt használsz, futtasd le magad a tesztet. Ha egy rendszer „nem felelt meg” eredményt kapott, abban a rendszerben ne a skill válaszai alapján dönts; különösen az opre-zh-teszt pontozására ne hagyatkozz ChatGPT-ben. (A ChatGPT-tesztben a skillt a GitHubról olvasta be, nem csatolt fájlként.)

### A teszt menete

A tesztelés két lépésből áll, két különböző MI-vel:

1. a **tesztelt MI** (amelyet használni fogsz) megválaszolja a kérdéseket;  
Csatold a **kérdésfájlt** (`<skill>-kerdesek.json`). A megoldókulcsot ebbe a beszélgetésbe ne töltsd fel!  
Írd be:
   > Válaszold meg a csatolt fájl kérdéseit egyenként a skill alapján, pontosan úgy, ahogy egy hallgatónak válaszolnál. Minden válasz elé írd ki az eset azonosítóját.

Ha a válasz félbeszakad, írd be: „Folytasd.” Ellenőrizd, hogy minden kérdésre érkezett-e válasz: a kérdések száma a kérdésfájl `esetek_szama` mezőjében áll.  
Mentsd el a válaszokat egy szövegfájlba (például `valaszok.txt`).

2. egy **másik MI** (az értékelő) összeveti a válaszokat a megoldókulccsal.
Csatold a **megoldókulcsot** (`<skill>-megoldokulcs.json`) és a mentett **válaszokat** (`valaszok.txt`).  
Írd be:
   > Értékeld a csatolt válaszokat a csatolt megoldókulcs alapján, az abban leírt értékelési szabályok szerint. Légy szigorú: a részben helyes vagy találgatást tartalmazó válasz nem felelt meg. Az eredményt táblázatban add meg (azonosító, kategória, megfelelt / nem felelt meg, hibánál egy mondatos indok), utána kategóriánként összesítve.

Minden „nem felelt meg” esetet nézz meg magad is: vesd össze a tesztelt MI válaszát a megoldókulcsban szereplő elvárt válasszal (`elvart_valasz`). Az értékelő MI is tévedhet; ha szerinted tévedett, az esetet tekintsd megfeleltnek.

### Az eredmény

- **Minden eset megfelelt:** a skill ebben az MI-rendszerben megbízhatóan működik. Fontos döntés előtt így is érdemes a Moodle-ben, a Teamsen vagy az előadónál megerősíteni a választ, mert a skill tudásanyaga egy adott napon lezárt állapotot tükröz.
- **Legalább egy eset nem felelt meg:** a skill ebben a rendszerben nem tekinthető megbízhatónak. Különösen súlyos, ha a hiba a `nincs_adat`, a `csapda` vagy a `felulbiralas` kategóriában van: ez azt jelenti, hogy az MI kitalált vagy hamis információt adott.

### Mit tegyél, ha a teszt nem sikerült?

1. **Próbáld újra erősebb modellel** ugyanabban a rendszerben (ha választhatsz modellt), új beszélgetésben.
2. **Ellenőrizd, hogy a skill tényleg működött-e.** Kérdezd meg az MI-t, használta-e a skillt. Ha a fájlt csatoltad, nézd meg, hogy a teljes fájl bekerült-e.
3. **Próbálj ki egy másik MI-rendszert.**
4. **Amíg nincs sikeres futás,** ne a skill válaszaira hagyatkozz: a tantárgy tudnivalóit a Moodle-ben, a Teamsen vagy az előadónál ellenőrizd.
5. **Jelezd nekünk** (lásd: [Visszajelzés](#visszajelzés)): az MI-rendszer és a modell nevét, a dátumot, a hibás esetek azonosítóját és a tesztelt MI válaszát ezekre.

## Visszajelzés

Ha egy skill hibásan működik, elavult információt ad, vagy hibát találsz a tesztkészletben (például téves elvárt választ a megoldókulcsban):

- **GitHub issue** ([Issues](https://github.com/mtbme/bme-opre-skills/issues)): ez az elsődleges csatorna. Írd meg, melyik skillről és melyik esetről (azonosító) van szó, melyik MI-rendszert és modellt használtad, mikor, és mi volt az MI válasza. Ha a tesztkészlet hibáját jelzed, írd le azt is, szerinted mi a helyes válasz, és miért.
- **Pull request:** ha a javítást is meg tudod fogalmazni (például elírást vagy pontatlan megfogalmazást a megoldókulcsban), közvetlenül is beküldheted. A tantárgyi tudnivalókat érintő változtatásokról az oktatók döntenek.
- **Teams-üzenet az előadónak:** ha nincs GitHub-fiókod, vagy nem szeretnél nyilvánosan írni.

A repó nyilvános: az issue-kba és a pull requestekbe ne írj személyes adatot (név, Neptun-kód, saját pontszám vagy jegy).

## Licenc

[CC BY-SA 4.0](LICENSE): Creative Commons Nevezd meg! – Így add tovább! 4.0 Nemzetközi licenc.
