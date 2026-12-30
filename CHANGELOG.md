# Változások

## 3.0.8 – 2026-12-30
- Mappák létrehozása, átnevezése és törlése (asztali és Android; IMAP, Gmail, Exchange, az asztalin Microsoft 365 is):
  - Asztali: jobb kattintás egy mappán vagy a fiók nevén → „Új mappa…”, „Új almappa…”, „Átnevezés…”, „Mappa törlése…”.
    Androidon ugyanez hosszan nyomva.
  - A törölt mappa a leveleivel és almappáival együtt a Kukába (Törölt elemek) kerül; a Kukából törölve végleg
    törlődik, erre külön figyelmeztet. Gmailben a mappa címke: a törlésekor a levelek megmaradnak.
  - Átnevezés után a kedvencek, a kitűzött levelek és a legutóbbi célmappák is követik a mappát.
  - A rendszermappák (Beérkezett, Elküldött, Kuka stb.) nem nevezhetők át és nem törölhetők.
- Keresés (asztali): a keresés bezárása után mindig a normál lista jön vissza. Korábban, ha a keresőmezőt
  előbb kiürítette (pl. a törlés gombbal), majd bezárta, a lista továbbra is a találatokat mutatta. A mező
  kiürítése is befejezi a keresést, és a szerveren még futó keresés is leáll.

## 3.0.6 – 2026-12-21
- Keresés (asztali):
  - A keresés valóban leáll a Leállítás gombra: az automatikus frissítés többé nem indítja újra magától
    (korábban percenként újraindult), és a még sorra nem került mappákban sem fut tovább a háttérben.
  - Ha nincs találat (vagy a keresés leállt, hibára futott), az üres lista alatt is ott a „Továbbiak
    keresése” gomb, mint Androidon.
  - Keresés közben egy levél megnyitása után a lista nem ugrik vissza az elejére: a görgetés és a
    kijelölt levél helyben marad (a kézi frissítés és a „Továbbiak keresése” is a meglévő találatok mellé
    tölti be az újakat).

## 3.0.5 – 2026-12-18
- Kapcsolódási hibák javítása:
  - IMAP (asztali): ha a kapcsolat menet közben szakad meg (a gép alvása, hálózatváltás, a szerver bontotta a
    tétlen kapcsolatot), a FlowMail csendben újrakapcsolódik és megismétli a műveletet (lista, levél
    megnyitása, olvasott/csillag/címke, szinkron) hibaablak helyett. Áthelyezést, törlést, küldést nem
    ismétel meg automatikusan.
  - IMAP (asztali): a „félig halott” kapcsolatot (alvás után) 10 mp alatt felismeri, nem várja ki a 30 mp-es
    időkorlátot.
  - IMAP (asztali): ha a levél elment, de az Elküldött mappába mentés nem sikerült, többé nem jelez
    küldési hibát (korábban ilyenkor a levelet újraküldhették, és kétszer ment el).
  - Microsoft 365: a tétlenül hagyott kapcsolat miatti „Connection aborted / RemoteDisconnected” hibánál
    csendben újrapróbál; a bejelentkezés frissítése időkorlátot kapott (korábban elakadhatott, és a fiók
    „lefagyott”).
  - Google: a lekérdezések megszakadt kapcsolatnál, időtúllépésnél, SSL-hibánál és átmeneti szerverhibánál
    újrapróbálnak (a küldés nem).
  - Exchange (EWS): átmeneti kapcsolatszakadásnál, „szerver foglalt” válasznál legfeljebb kb. 1 percig
    újrapróbál.
  - CalDAV: a kérések időkorlátot kaptak (egy nem válaszoló szerver eddig örökre megakaszthatta a naptárat).
  - A megmaradó kapcsolatszakadási hibák érthető magyar üzenetet kapnak.
- Android (IMAP/Gmail): ha a kapcsolat menet közben szakad meg, egyszer újrakapcsolódik és megismétli a
  műveletet.

## 3.0.4 – 2026-12-15
- Asztali: megszűnt az ablak alján megjelenő állapotsáv. Minden állapotüzenet (levél elküldve, kitűzés,
  áthelyezés, letöltés, keresés eredménye, kijelölés stb.) a bal alsó szinkronjelzőben látszik, a szinkron
  állapota mellett.

## 3.0.3 – 2026-12-15
- Asztali: az F5 / Frissítés gombos szinkron állapota a bal alsó szinkronjelzőben látszik
  („Szinkronizálás…”, majd „Szinkronizálva: óó:pp”), nem jelenik meg érte külön sáv az ablak alján.

## 3.0.2 – 2026-12-15
- Válasz mindenkinek: a Címzett mezőbe a feladó és az eredeti címzettek kerülnek, a Másolatba az eredeti
  másolatot kapók (a saját címed nélkül, ismétlés nélkül). Ha a levélből hiányoznának a címzettek, a
  levéllistában tárolt címzettek pótolják. A saját elküldött leveledre válaszolva az eredeti címzettnek megy.
  Asztali és Android.
- Asztali: a levéllista feletti Frissítés gomb (F5) most teljes szinkront indít: minden fiók mappái és
  olvasatlan-számai, minden fiók beérkezett levelei, a naptár és a szinkronizált FlowMail-adatok (címkék,
  kitűzések) – nem csak az épp látott listát. Androidon a kézi frissítés a FlowMail-adatokat is szinkronizálja.
- Új levél: mindig abból a fiókból indul, amelyikben épp állsz (a megnyitott mappa fiókja; vegyes nézetben a
  kijelölt levélé). Asztali és Android.
- Az asztali alkalmazásikon alsó sarkai is lekerekítettek (eddig szögletesek maradtak).

## 3.0.1 – 2026-12-14
- Elküldött levelek: a levéllistában a feladó (te) helyett a címzettek látszanak („Címzett: Kiss Péter, Nagy
  Anna…”), az avatar az első címzetté. Így van a Piszkozatok mappában és a vegyes nézetekben (Kitűzött,
  keresés) a saját leveleidnél is. Asztali és Android.

## 3.0 – 2026-12-14
Az első 3.0-s végleges kiadás – a 3.0-alpha1 … 3.0-beta10 előzetes kiadások minden újdonságával (lásd lent).
- Új felirat: „Flow” vékonyan és kisebben, „Mail” vastagon és nagyobban (asztali és Android).
- A levéllistában látszik a levelek teljes mérete (mellékletekkel), a sor jobb alsó sarkában.

## 3.0-beta10 – 2026-12-12 (előzetes kiadás)
- Asztali: javítva, hogy a 3.0-beta9-ben minden fiók mellett „(kapcsolódás…)” maradt, és a fiókok
  kapcsolódás utáni teendői (mappák frissítése, szinkron) elmaradtak.
- Android: a mellékletek megnyitásakor megjegyezhető, melyik alkalmazással nyíljon meg az adott kiterjesztés
  („Mindig ezzel nyissa meg a .pdf fájlokat”) – legközelebb kérdezés nélkül azzal nyílik. Módosítás:
  Beállítások › Hivatkozások és mellékletek, vagy a melléklet ⋮ menüjében „Megnyitás ezzel…”.

## 3.0-beta9 – 2026-12-10 (előzetes kiadás)
- Kitűzött levelek szinkronizálása eszközök között: ha egy levelet kitűzöl (vagy megszünteted), a fiók többi
  eszközén (asztali és Android) is kitűzött lesz. A kitűzés a levél Message-ID-ja alapján követi a levelet,
  áthelyezés után is.
- Címkék fiókonként: minden fiók a saját címkéit (nevét, színét, sorrendjét) kezeli. A Beállítások › Címkék
  oldalon fiókot lehet választani; a lista a fiók minden eszközén ugyanaz.
- Mindkettő a fiók postafiókjában tárolódik, egy rejtett „FlowMail Sync” levélben – saját szerver nélkül:
  IMAP-on a „FlowMail Sync” mappában, Gmailben rejtett címkével, Exchange-ben / Microsoft 365-ben az Outlookban
  nem látható mappában. Ha két eszközön közben mást módosítasz, a módosítások összefésülődnek (elemenként a
  későbbi nyer).

## 3.0-beta8 – 2026-12-04 (előzetes kiadás)
- Frissítés: az új verzió már nem csak jelzés – a FlowMail a háttérben letölti a telepítőt (haladásjelzővel),
  és egy gombnyomással telepíti.
  - Windows: „Telepítés és újraindítás” – a telepítő csendes frissítésként fut, utána a FlowMail újraindul.
  - Debian: a .deb a rendszer jelszókérőjével (pkexec) települ, utána a FlowMail újraindul.
  - Android: az APK letöltődik, a Telepítés gomb a rendszer telepítőjét nyitja meg (első alkalommal az
    „ismeretlen forrásból való telepítés” engedélyét kéri).
  - Beállítások › Támogatás: új „Automatikus letöltés” kapcsoló (alapból be). Csak a FlowMail kiadási
    tárolójából (GitHub) tölt le.

## 3.0-beta7 – 2026-12-04 (előzetes kiadás)
- Exchange naptár (asztali): javítva a „UnknownTimeZone: No time zone found with key Közép-európai téli idő”
  hiba esemény létrehozásakor / módosításakor Windowson. Az időpontok a helyi IANA-időzónával (ha ez nem
  állapítható meg, UTC-ben) mennek az Exchange-nek, nem a rendszer nyelvén kiírt zónanévvel.

## 3.0-beta6 – 2026-12-04 (előzetes kiadás)
- Asztali: az alkalmazásikon váltása azonnal látszik, újraindítás nélkül.
  - Windows: a FlowMail parancsikonjai (Start menü, asztal, tálcára rögzített ikon, automatikus indítás)
    a választott ikonra mutatnak (az eredetinél vissza a programéra), és az Intéző frissíti őket.
  - Linux: egy felhasználói .desktop-felülírás ikononként egyedi ikonfájlra mutat, így a menük, dokkok és
    feladatkezelők gyorsítótára nem tartja meg a régi ikont (KDE-n a menü-adatbázis is frissül).

## 3.0-beta5 – 2026-12-04 (előzetes kiadás)
- Ingyenes és támogatói mód (Licence Manager, mint a FlowDrive-ban; asztali és Android):
  - Ingyenes módban legfeljebb 5 e-mail-fiók használható (a többi megmarad, de szünetel; a csak naptár /
    névjegy fiókok nem számítanak bele), az alkalmazásikon nem választható (az eredeti látszik), az
    animáció csak „Csúszás” vagy „Nincs” lehet.
  - Támogatói kulccsal minden elérhető. Támogatás Revoluton QR-kóddal, a kapott kulcs (vagy .lic fájl)
    aktiválása a programon belül: Beállítások → Támogatás, illetve asztalon a mappasáv tetején a
    „♥ Ingyenes mód · Támogatás” gomb. Gépre kötött fejlesztői kulccsal a mód kipróbálható.
- Új verzió jelzése (mint a FlowDrive-ban): induláskor és naponta megnézi a nyilvános kiadási tárolóban
  (szsolt76/flowmail-public), van-e újabb FlowMail; ha igen, asztalon az ablak tetején, Androidon a levéllista
  tetején egy sáv jelzi (Letöltés a böngészőben, Újdonságok, Most nem). Előzetes verziónál az újabb előzeteseket
  is jelzi. Kikapcsolható: Beállítások → Támogatás.
- Új alapértelmezett ikon (zöld, a „Flow hullám” háttérrel) és zöld alapértelmezett színvilág.
- Android: ha a számláló szerint új levél érkezett a látott mappába, a lista azonnal frissül.
- Asztali: a Beállítások kapcsolói (pl. Mozdulatok → Fordított irány) nem nyúlnak a sor teljes szélességére.
- Android: sötét témában a saját színeket használó (formázott) levelek fehér alapon jelennek meg, ahogy a
  feladó tervezte, így a sötét betűk sosem kerülnek sötét háttérre; a színek nélküli levelek sötét háttéren,
  világos betűkkel.

## 3.0-beta4 – 2026-11-27 (előzetes kiadás)
- Asztali: ha induláskor egy fiók (pl. Gmail) átmeneti hibát ad a kapcsolódáskor, a mappák vagy a naptárak
  lekérésekor, a FlowMail hibaablak helyett csendben újrapróbálja (5, majd 20 mp múlva); csak a
  harmadik sikertelen próbálkozás jelez.
- Android: háttérkép esetén a levéllista sorai átlátszók (eddig tömörek voltak, a kép csak az elválasztó
  vonalaknál látszott); a panelek áttetszősége az asztalival egyező.
- Android: olvasottá / olvasatlanná tételkor az olvasatlan-számlálók (mappasáv, alsó sáv, fiókgombok)
  azonnal változnak, nem kell a szinkronra várni.

## 3.0-beta3 – 2026-11-27 (előzetes kiadás)
- Választható alkalmazásikon (asztali és Android): az eredeti mellett hat alternatív ikon (Átáramló boríték,
  Papírrepülő, @ hullám, Lendület, Minimál, Sötét) hét színben. Beállítások → Megjelenés → Alkalmazásikon.
  - Asztali: ablakok és tálca; Linuxon a menü / indító ikonja is (a felhasználói ikontémában).
  - Android: a kezdőképernyő és az alkalmazáslista ikonja (az indító néhány másodperc alatt frissül;
    a kezdőképernyőre kitett ikont lehet, hogy újra ki kell tenni). Az ikon gyorsmenüje megmarad.
- Javítva (asztali): ha egy korábbi FlowMail-példány a háttérben beragadt (pl. bezáráskor egy lassú
  hálózati hívás miatt), az új indítás nem jelent meg. Most új példány indul, kilépéskor pedig a folyamat
  biztosan, legfeljebb 3 mp alatt kilép.
- Javítva (Android): Exchange-fióknál a keresés sémahibát adott; most az Exchange keresőnyelvével (AQS)
  keres mezőnként, mint az asztali változat.

## 3.0-beta2 – 2026-11-27 (előzetes kiadás)
- Javítva: IMAP-fióknál keresés vagy frissítés közben „abort: command: LIST => unexpected response” hiba
  jöhetett (a levéllista lekérése nem várta meg a többi műveletet ugyanazon a kapcsolaton).
- A keresés leállítása most azonnali: IMAP-nál a keresés külön kapcsolaton fut, amelyet a Leállítás bont,
  Gmailnél a következő részletnél megáll. A keresés közben és utána a mappák, levelek nem várnak rá.
- Leállítás után a megtalált levelek rögtön látszanak (a „Keresés…” helyén is), és a korábbi lista nem
  számít bele a találatokba.

## 3.0-beta1 – 2026-11-27 (előzetes kiadás)
- Keresés: a találatok azonnal megjelennek. Először a helyben tárolt levelek közti találatok, majd ahogy
  a szerver válaszol, részletekben a többi (IMAP és Gmail; asztali és Android).
- A futó keresés leállítható („Leállítás” gomb a keresés állapotsoránál); a megtalált levelek maradnak,
  a keresés később a „Továbbiak keresése” gombbal folytatható.
- A találat helye felirat helyett kijelölő színnel látszik a listában (feladó / e-mail-cím, tárgy, előnézet,
  mellékletnél a gemkapocs). Felirat csak akkor van, ha a találat a sorban nem látható (a levél szövegében,
  ill. csak a címzettek között).

## 3.0-alpha3 – 2026-11-27 (előzetes kiadás)
- Android – javítva: a képernyőnél szélesebb levelek (pl. fix szélességű webshop-értesítők) jobb oldala
  levágódott. Most a levél teljes szélességében látszik (a képernyőhöz kicsinyítve, utána nagyítható);
  a később betöltődő képek után is újraigazodik.

## 3.0-alpha2 – 2026-11-26 (előzetes kiadás)
- Android – új megjelenés a képernyőtervek szerint (a színsémák, saját színek, háttérkép és animációk megmaradtak):
  - Levéllista: fejléc „N levél · M olvasatlan” alcímmel, frissítés / szűrés / keresés; fiókszűrő gombsor
    (Összes + fiókonként színes pötty és olvasatlan-szám); napok szerinti csoportok (MA, TEGNAP, KORÁBBAN);
    új sorok: lekerekített fiókszínű sáv, avatar, kiemelt olvasatlan idő, válasz/továbbítás jel, kitöltött címkék.
  - „Új levél” gomb és alsó sáv (kiemelt „pirula”, olvasatlan-jelvény a Leveleken).
  - Olvasó: felül Vissza + Törlés, Áthelyezés, Olvasatlan, Kitűzés, Címkék, Továbbiak; tárgy mellett a címkék;
    „Címzett: én, … · ma 10:24”; borostyán „A külső képek tiltva vannak.” sáv Betöltés gombbal; melléklet-kártyák
    (megnyitás, megosztás); alul Válasz / Mindenkinek / Továbbítás.
  - Mappák: FlowMail ikon és verzió, teljes szélességű „Új levél”, összecsukható „Összes beérkezett”, új mappafa
    animált nyilakkal, Beállítások, szinkron-kártya folyamatcsíkkal.
  - Kijelölés: „N levél kijelölve” fejléc; Áthelyezés / Másolás lap: Legutóbbiak teljes útvonallal,
    „Legutóbbiak kezelése”, Összes mappa összecsukható fában, a jelenlegi mappa jelölve.
  - Levélírás: Küldés gomb, Feladó színes ponttal, címzett-buborékok monogrammal, F / D / A formázógombok,
    kép és melléklet a formázósávon, melléklet-kártyák.
  - Fekvő telefon és tablet: új ikonsáv (Új levél, Levelek jelvénnyel, Naptár, Névjegyek, Beállítások),
    az olvasó eszközsorában Válasz / Mindenkinek / Továbbítás és Képek betöltése.
  - Dátumok: „Tegnap”, a héten a nap rövid neve.

## 3.0-alpha1 – 2026-11-26 (előzetes kiadás)
- Naptárak színe módosítható (asztali: jobb gomb vagy dupla kattintás a naptárlistában; Android: a naptárlistában
  a színes kör, a fiók sorában a paletta). Egy naptár vagy egy fiók összes naptára; „Alapértelmezett szín” is.
- Levél törlése visszavonható: a lista alján „Visszavonás” (asztalon Ctrl+Z is); a szerveren csak utána törlődik.
- Android – az új levél értesítés kibontva négy gombot ad: Elolvas, Kitűz, Csillag, Töröl.
- Android – a „Minden fiók” legördülő fiókválasztóban fiókonként az olvasatlan levelek száma is látszik.
- Android – javítva: egyes levelek szélesebben nyíltak meg a képernyőnél; most a képernyőhöz igazodnak.
- FlowMail terület választója (a „FlowMail” felirat mellett): Minden beérkezett, Kitűzött levelek, Kedvencek,
  Fiókok mappái egyenként be- és kikapcsolható (animáltan) – asztali és Android.
- Keresés: hol (Minden fiók / Aktuális fiók / Aktuális mappa) és miben (Egész levél, E-mail-cím, Tárgy, Üzenet,
  Melléklet). A szerveren, a teljes postafiókban keres; ha lehet még találat, „Továbbiak keresése”. A találatok
  kiemelve a listában (és jelzi, ha a találat a levél szövegében / mellékletben van). Animált beállítássáv és találatok.
- Levélíráskor azok a címek is felajánlódnak, akiknek korábban írtál (az elküldött levelekből; fiókonként
  egyszer az Elküldött mappa régebbi levelei is) – asztali és Android.
- Előzetes kiadás: a verziószámozás kezeli az alpha/beta kiadásokat (Android, .deb, Windows).

## 2.3.1 – 2026-11-20
- Javítva (Android): Google-naptárba nem lehetett eseményt felvenni („Bad Request”) – az időpont másodpercek
  nélkül ment el, amit a Google elutasít.
- Offline nincs több hibaüzenet a sikertelen kapcsolódásról: helyette csak egy halk „Offline – a tárolt …
  látszanak” jelzés (levelek, naptár, névjegyek; asztalon az állapotsorban, hibaablak nélkül, és percenként
  újra megpróbál kapcsolódni).
- Android – a naptár és a névjegyek indításkor a háttérben is betöltődnek és tárolódnak, így offline akkor is
  megvannak, ha előtte nem nyitottad meg őket (pl. a Google-névjegyek).

## 2.3 – 2026-11-20
- A naptár és a névjegyek offline is elérhetők (asztali és Android): a FlowMail helyben tárolja a naptárakat,
  az eseményeket, a címjegyzékeket és a névjegyeket. Megnyitáskor azonnal a tárolt adat látszik, utána
  frissül; hálózat nélkül a tárolt adatok maradnak („Offline – a tárolt adatok látszanak”). A háttérben az
  elmúlt egy hónap és a következő egy év eseményei is letöltődnek. Offline a tárolt események és névjegyek
  megtekinthetők, módosítani kapcsolat mellett lehet. Fiók törlésekor a tárolt adatai is törlődnek.
- Android – a havi naptárnézet lehúzható a képernyő aljáig (a rácsot vagy az alatta lévő fület húzva, vagy
  a fülre koppintva); ilyenkor a pöttyök helyett vékony, feliratos sávok mutatják az eseményeket. A FlowMail
  megjegyzi, melyik nézetet használtad utoljára.

## 2.2.1 – 2026-11-20
- Javítva (asztali): az új lapon nyíló (target="_blank") linkek – a hírlevelek többsége ilyen – kattintásra
  nem nyíltak meg a böngészőben.
- Egyszerű szöveges levelekben a webcímek is kattinthatók (asztali és Android).
- Android – „Cím mutatása és megnyitás” módban az első koppintás a link címét mutatja, a link csak egy újabb
  koppintásra (a linkre vagy a buborékra) nyílik meg.
- Linkgomb a levélnézet eszköztárán (asztali és Android): váltás a „rejtett”, „csak a cím megjelenítése” és
  „kattintható” mód között – ugyanaz, mint a beállításokban.

## 2.2 – 2026-11-20
- Linkek a levelekben (asztali: Beállítások → Általános → „Link a levélben”; Android: Beállítások →
  Hivatkozások): „Ne történjen semmi”, „Csak a cím mutatása” vagy „Cím mutatása és megnyitás”. A link
  címe a felülethez illő, színes, lekerekített keretű buborékban jelenik meg a link fölött (asztalon az
  egérrel fölé állva, Androidon koppintásra); megnyitáskor az alapértelmezett böngésző nyílik meg.
- Levélírás: ha webcímet írsz (szóköz vagy Enter után) vagy illesztesz be (http://…, https://…, www.…),
  a FlowMail megkérdezi, kattintható linkké alakítsa-e („Átalakítás”, „Nem”, „Mindig”, „Soha ne kérdezze”).
  Beállítás: „Webcím levélíráskor” – Kérdezzen rá / Mindig link legyen / Maradjon szöveg. Asztali és Android.

## 2.1 – 2026-11-20
- Android – „Azonnali értesítés (push)” mód (Beállítások → Értesítések), ahogy az AquaMail és a K-9 Mail
  is csinálja: bezárt programnál és alvó telefonon is azonnal jön az értesítés. IMAP-fiókoknál IMAP IDLE
  (a szerver szól az új levélről), Gmailnél kb. 30 másodpercenként kvótakímélő ellenőrzés, Exchange-nél
  percenként. Hálózatváltás után azonnal újrakapcsolódik; ha a rendszer mégis leállítaná, az ébresztő
  újraindítja. Az Android által előírt állandó értesítés halk, és az „Állandó értesítés elrejtése” gombbal
  kikapcsolható – a push ettől még működik. Nyitott programnál az új levél azonnal megjelenik a listában.

## 2.0 – 2026-11-20
- Választható animációk a felületek megjelenésére (Beállítások → Megjelenés → Animáció): Csúszás,
  Áttűnés, Nagyítás, Beúszás oldalról, Rugalmas vagy Nincs – asztalon és Androidon is, közös beállítással.
  Asztalon most először animál a FlowMail: nézetváltás (Levelek / Naptár / Névjegyek), a megnyitott levél,
  az új ablakok és párbeszédablakok; választáskor azonnali előnézet.
- Asztali – az oldalsáv tetején a program neve, mellette kis színes keretben a verziószám, alatta
  „Program: Schuszter Zsolt” (mint az Androidon); az „Új levél” gomb kisebb lett, és ez alá került.
- Asztali – az automatikus frissítés beállítása az Általános lapról a Szinkronizálás lapra került.

## 1.5.10 – 2026-11-20
- Javítva: az 1.5.9-es Android-alkalmazás indításkor összeomlott.

## 1.5.9 – 2026-11-20
- „Azonnali” szinkronizálás (a 10/30 mp helyett): az előző szinkron vége után 10 másodperccel újra
  szinkronizál (asztali és Android). Gmail-korlát kímélése: ha a postafiók nem változott, a FlowMail
  csak egy olcsó ellenőrzést végez (1 kvótaegység) a teljes lista helyett; sebességkorlátnál vár és újrapróbál.
- Gyorsmenü az alkalmazás ikonján (hosszan nyomva / jobb gombbal): „Új levél írása” és „Új naptárbejegyzés” –
  Androidon, Linuxon (alkalmazásmenü, dokk) és Windowson (tálca, Start menü). Asztalin a már futó FlowMail
  kapja meg a parancsot (egy második indítás is csak előtérbe hozza a megnyitott ablakot).
- Android – az új levélről szóló értesítésre koppintva maga a levél nyílik meg (több új levélnél a Beérkezett).
- Képcsatolmányok kicsinyítése: képek csatolásakor a FlowMail megkérdezi, átméretezze-e őket
  (eredeti, 1920, 1280 vagy 800 képpont) – asztalin és Androidon is; a fényképek elforgatása megmarad.

## 1.5.8 – 2026-11-20
- Javítva: az 1.5.7-es asztali változat (Linux és Windows) induláskor hibával kilépett.
- Lehúzásos szinkronizálás: a levéllista legtetején lefelé húzva (Androidon ujjal, asztalin érintőpaddal)
  azonnal szinkronizál.
- Automatikus frissítés már 10 másodpercenként is (10 mp, 30 mp, 1–60 perc) az asztali és az Android változatban.
  Asztalin a levéllista a választott gyakorisággal frissül, a mappák legfeljebb percenként.
- Android – bezárt programnál is jön értesítés: pontos ébresztővel ellenőriz (bezárt programnál legfeljebb
  percenként; alvó állapotban a rendszer ennél ritkábban engedi). A Beállítások → Értesítések lapon
  „Pontos időzítés engedélyezése”, Xiaomi/Redmi/POCO telefonon „Automatikus indítás” gomb – ezek nélkül
  a lesöpört FlowMail nem kap ébresztést.

## 1.5.7 – 2026-11-20
- Új alkalmazásikon: a boríték mögött a FlowVaulthoz hasonló hullám (asztali és Android, Android 13+ témás ikon is).
- Android – nincs több állandó „háttérben figyel” értesítés: a FlowMail csendben, a beállított időközönként
  ellenőrzi a leveleket (ébresztővel, újraindítás után is), és csak új levélnél ad értesítést.
- Egyéni színek (asztali és Android): saját kiemelőszín és háttérárnyalat a „+” gombbal, valamint „Egyéni”
  séma saját keret-, tartalom- és szövegszínnel.
- Asztali – kézmozdulatok: érintőpados vízszintes húzással a levéllistán (balra/jobbra) olvasottnak jelölés,
  csillag, kitűzés, törlés, áthelyezés vagy archiválás. Beállítás: Beállítások → Mozdulatok (irány megfordítható).
  A mozdulatok beállítása közös az Androiddal (exportban/importban is átkerül).
- Levélírás: címzett kiválasztása a címjegyzékből (több is egyszerre).
- Android – a címzettek az asztalihoz hasonló „Név ✕” címkékként jelennek meg; vesszővel, pontosvesszővel,
  Enterrel vagy javaslatra koppintva kerülnek be, a törlés gombbal az utolsó törölhető.
- Android – a levéllista bal szélén lévő sáv a fiók színét mutatja (egyesített nézetben minden levélnél,
  olvasottnál halványabban; egy fiók nézetében az olvasatlanoknál).

## 1.5.6 – 2026-11-20
- Android – levélírás formázott (HTML) szerkesztővel, mint az asztalin: félkövér, dőlt, aláhúzott, áthúzott,
  betűszín, betűméret, igazítás, felsorolás, számozott lista, idézet, hivatkozás, kép beszúrása, formázás
  törlése és „HTML forrás” nézet. Az aláírás és az idézett eredeti levél a szerkesztőben van (szerkeszthető);
  fiókváltáskor – ha még nem írtál bele – a másik fiók aláírása kerül be. A szöveges változat automatikusan készül.
- Android – értesítések javítva: új „Háttérfigyelés” (alapból bekapcsolva): a FlowMail a háttérben is fut,
  és a beállított gyakorisággal megnézi a beérkezett leveleket – egy halk, állandó jelzés mutatja. A gyártói
  akkumulátorkímélők (pl. Xiaomi/HyperOS) a sima háttérfeladatot leállították, ezért nem jött értesítés.
  Újraindítás után is elindul. „Próbaértesítés” gomb és „Akkumulátorkímélő kivétel” a Beállítások →
  Értesítések lapon.
- Android – Mozdulatok (új Beállítások-lap): húzás jobbra és balra a leveleken, választható művelettel:
  olvasott/olvasatlan, csillagozás, kitűzés, törlés, áthelyezés (a mappaválasztó a legutóbbi célokkal,
  eltávolíthatóan – mint az asztalin), archiválás. Alapból: jobbra olvasott/olvasatlan, balra törlés.
- Android – „Nagyobb nézet”: a megnyitott levél külön ablakban – a háttér elsötétül, a keret (lekerekítés,
  kiemelőszínű vonal, árnyék) nagyítva-áttűnve jelenik meg; címsorral és bezárás gombbal.
- Android – a közös Beérkezett nézetben a fiókot a levél ikonján lévő pötty helyett a fiók színével írt rövid
  név jelzi (a pötty olvasatlan-jelnek tűnt).

## 1.5.5 – 2026-11-20
- Android – javítva: megnyitáskor a levél egy pillanatra teljes méretben jelent meg, és csak utána „ugrott”
  a helyére. A levéltörzs most csak akkor látszik, amikor már a végleges nagyításban kirajzolódott
  (rövid áttűnéssel), és tömör háttérrel, így nem villan.
- Android – javítva: a megnyitott levelek újra olvasatlannak látszottak. Ha egy háttérfrissítés megelőzte az
  olvasottnak jelölést (vagy a szerver késve vette át), a lista visszaugrott olvasatlanra, és a tárolt lista
  is a régi állapotot őrizte. Most a beállított állapot (olvasott, csillag, címke) addig érvényes, amíg a
  szerver át nem veszi, és a változás azonnal a gyorsítótárba is bekerül – mint az asztalin.
- Android – címkék, mint az asztali változatban: a levélnél és kijelölt leveleknél a címke ikonnal tehetők
  fel/le (pipás lista, „Új címke…” névvel és színnel); a listában és a levél fejlécében színes címkék
  (a levélnél koppintásra levehető). Gmailben valódi címke, Exchange-ben Outlook-kategória, IMAP-on kulcsszó
  (a Thunderbird címkéivel kompatibilisen). Új Beállítások-lap: „Címkék” – szín, átnevezés, sorrend, törlés.
  Az asztali exportból a címkelista és a színek is átjönnek.
- Android – árnyaltabb felület: erősebb elválasztó vonalak, a keret (mappasáv, fejlécek) sötétebb, mint a
  tartalom (lista, levél); háttérképnél a tartalompanelek tömörebbek; vonal a fejléc és a lista között.
- Asztali: a fiókexport a címkék listáját és színeit is tartalmazza.

## 1.5.4 – 2026-11-20
- Android – Google-fiók: ugyanúgy működik, mint az asztali változat: ugyanaz az OAuth-kliens és ugyanazok a
  jogosultságok (Gmail, Google Naptár, Google Névjegyek – egy bejelentkezéssel), a levelezés a Gmail API-n át
  (címkék mint mappák, ugyanazokkal az azonosítókkal, mint az asztalin). A korábbi, IMAP-hoz kért „teljes
  levelezési hozzáférés” helyett így a Google oldalán is ugyanaz a három pipa jelenik meg. Ha valamelyiket
  kihagyod, a program szól. Az asztali exportból a Google-bejelentkezés is átjön (nem kell újra belépni).
- Android – Exchange: javítva a „stream was reset: HTTP_1_1_REQUIRED” hiba. Az NTLM-hitelesítés csak
  HTTP/1.1-en működik; a program most – mint az asztali – HTTP/1.1-et használ az Exchange-hez.
- Android – fekvő nézetben és tableten a panelek (mappasáv, levéllista) szélessége az elválasztó húzásával
  állítható, és megmarad.
- Android – letöltési korlát, mint az asztalin (Csak a fejléc, 1 KB, 2 KB, 10 KB, 50 KB, 100 KB, 1 MB, Teljes
  levél): a nagyobb leveleknek megnyitáskor csak a szövege töltődik le; „Teljes letöltés” gomb a levélnél.
- Android – gyorsítótár, mint az asztalin: be/ki, legfeljebb 100 MB … 2 GB, jelenlegi méret, Ürítés. A
  megnyitott levelek a készüléken maradnak, újranyitáskor hálózat nélkül, azonnal jelennek meg; a
  legrégebben megnyitottak törlődnek a korlát elérésekor.
- Android – animációk: lista ↔ levél lapozás, beúszó levélírás és beállítások, áttűnés a nézetek, a
  Beállítások lapjai és a levelek között, a lista sorai animálva rendeződnek, az elválasztó húzáskor kiemelődik.
- Asztali: a fiókexport a gyorsítótár beállításait is tartalmazza.

## 1.5.3 – 2026-11-20
- Android – fekvő nézet: a csukott oldalfiók nem lóg ki a kamera-kivágás melletti sávba; alacsony
  képernyőn tömörebb fejléc és olvasópanel; a lista a szélesség kb. 42%-a. A fiókszűrő gombsor helyett
  a fejléc alcímére koppintva lenyíló menü (Minden fiók / fiókonként), mellette az olvasatlanok száma.
- Android – gombok az asztali változat szerint: az oldalsó ikonsáv 56 px széles, 40×40-es, 9 px-es
  ikongombokkal (felirat nélkül), az alsó sáv lapos, kiemelés 24%-os színnel; az „Új levél” gomb
  lekerekített téglalap (nem kerek „lebegő” gomb); kapcsolók, menük és párbeszédablakok az asztali
  arányokkal (7–8–12 px).
- Android – Beállítások újratervezve: kategóriák ikonnal és leírással (Fiókok, Aláírások, Megjelenés,
  Szinkronizálás, Értesítések, Névjegy); telefonon lista → oldal, fekvő nézetben és tableten kétpaneles,
  mint az asztali beállításablak.
- Android – beépített háttérképek, ugyanazok, mint az asztalin (Sarki fény, Alkonyat, Hullámok, Köd,
  Éjszaka, Dűnék, Lila áramlat, Geometria); az asztali exportból a választott beépített kép is átjön.
- Android – olvasott/olvasatlan helyes megjelenítése: a levél letöltése már nem jelöli olvasottnak
  a szerveren (csak a megnyitás); az olvasatlan sor kiemelőszínű bal sávot, félkövér feladót és tárgyat,
  színes dátumot kap, az olvasott tárgya halványabb. A „⋮” menüben: „Csak olvasatlan” és „Mind
  megjelölése olvasottként”.
- Android – feladók logója a webről, mint az asztalin (a feladó domainjének ikonja, közvetlenül a
  domain webhelyéről, a készüléken tárolva; ingyenes levelezőknél monogram). Beállítások →
  Szinkronizálás → „Feladók logója” kapcsolóval kikapcsolható.
- Asztali: beépített háttérképek a Megjelenés oldalon (ugyanez a nyolc kép).

## 1.5.2 – 2026-11-19
- Android: **Kedvenc mappák**, mint az asztalin: egy mappán hosszan nyomva „Hozzáadás a kedvencekhez”;
  a Kedvencek a mappasáv tetején (több fióknál fiókonként), hosszan nyomva átrendezhetők és törölhetők.
  Az asztali kedvencek az importálással átjönnek.
- Android: **Kitűzött levelek**: a megnyitott levélnél (vagy kijelölt leveleknél) a gombostű ikonnal;
  a mappasávban külön „Kitűzött levelek” nézet a számukkal, a listában gombostű jelzi őket. A kitűzés a
  készüléken tárolódik, áthelyezés után is megmarad.
- Android: **értesítés új levélről** (Beállítások → Értesítések). Ha a program nincs megnyitva, a háttérben
  negyedóránként ellenőrzi a beérkezett mappákat; az értesítésre koppintva a Beérkezett nyílik meg.
- Android: **szinkronizálási állapot** a mappasáv alján, mint az asztalin: folyamatcsík, fiókok és
  levelek száma, a munkamenetben letöltött adatmennyiség, „Szinkronizálva: óó:pp”. Részei a
  Beállítások → Szinkronizálás → Állapotjelző alatt kapcsolhatók.
- Android: **háttérkép** (Beállítások → Megjelenés): kép választása, láthatóság csúszkával; a panelek
  félig átlátszók, mint az asztalin.
- Asztali: a fiókexport a kedvenc mappákat, az állapotjelző és a háttérkép láthatóságának beállítását
  is tartalmazza (az Androidnak).

## 1.5.1 – 2026-11-19
- Android: az aláírások HTML-ként szerkeszthetők, mint az asztali változatban: formázott szerkesztő
  (félkövér, dőlt, aláhúzott, betűméret, betűszín, lista, hivatkozás, kép beszúrása) és „HTML-forrás”
  fül. A beszúrt képek küldéskor beágyazott mellékletként mennek.
- Android: a mappasáv tetején a „FlowMail” mellett kis színes keretben a verziószám, alatta
  „Program: Schuszter Zsolt”.
- Android: fekvő nézetben és tableten is van „Új levél” gomb (a bal oldali sáv tetején).

## 1.5 – 2026-11-19
- Android – javítva: egyes levelek (pl. többrészes HTML-levelek) nem jelentek meg („SharedByteArrayInputStream
  cannot be cast to Multipart”). A JavaMail tartalomkezelőinek leírása (mailcap) kimaradt a csomagból; most
  benne van, a program induláskor be is regisztrálja, és ha mégsem lenne, a levelet akkor is feldolgozza.
- Android: az asztali változat beállításai.
  - Megjelenés: ugyanazok a színsémák (Rendszer, Világos, Sötét, Nord, Dracula, Tokyo Night, Gruvbox,
    Solarized, Rózsakert), kiemelőszín és háttérszín-árnyalat; az állapotsor is követi.
  - Aláírások fiókonként (az asztali HTML-aláírás képekkel együtt, beágyazott mellékletként küldve),
    „Válasznál, továbbításnál” kapcsolóval; levélírásnál előnézet, és levelenként kikapcsolható.
  - Szinkronizálás: időszak (7 nap … minden levél), levelek mappánként, automatikus frissítés percben.
  - „Importálás asztaliból”: az asztali fiókexport (.flowmail, titkosítva is) fiókjai, jelszavai,
    aláírásai és beállításai egy lépésben. A már meglévő fiókot frissíti.
- Asztali: a fiókexport a megjelenés és a szinkronizálás beállításait is tartalmazza (az Androidnak).

## 1.4 – 2026-11-19
- Android: **naptár és névjegyek**, az asztali változat szerint.
  - Új fióktípus: **CalDAV** (Nextcloud, Radicale, iCloud, SOGo, Stalwart …): URL,
    felhasználónév, jelszó, mentés előtti teszttel. Ha a szerver CardDAV-címjegyzéket is
    kínál, a névjegyek is megjelennek.
  - Naptár: Nap / Hét / Hónap / Napirend nézet, Előző–Ma–Következő, a naptárak fiókonként
    ki-be kapcsolhatók (a menüben, tableten az oldalsávban), színek a szerverről vagy a fiók
    színéből. Havi nézetben a kiválasztott nap eseményei a rács alatt/mellett. Ismétlődő
    események kibontva (az előfordulások csak olvashatók, mint az asztalin).
  - Eseményablak: cím, naptár, egész napos, kezdés/vége (dátum- és időválasztó), helyszín,
    leírás; szerkesztés, áthelyezés másik naptárba, törlés.
  - Exchange (EWS), Google Naptár és CalDAV-naptárak; Google Névjegyek, Exchange-névjegyek,
    CardDAV és helyi címjegyzék (a készüléken).
  - Névjegyek: címjegyzékek listája, keresés (név, e-mail, telefonszám), részletek
    „Levél írása” és „Hívás” gombbal, új / szerkesztés / törlés.
  - Levélírás: a címzett-mezők a névjegyekből javasolnak.
  - Google-fiók: a bejelentkezés most a naptárhoz és a névjegyekhez is engedélyt kér (az 1.3-ban
    felvett Gmail-fióknál egyszer újra be kell jelentkezni).

## 1.3 – 2026-11-19
- Új: **Android-változat** (`FlowMail-1.3.apk`, Android 8.0+), az asztali felület stílusában.
  - Fiókok: IMAP/SMTP, Gmail (bejelentkezés a böngészőben, az asztalival közös
    Google OAuth-klienssel), Exchange (EWS, NTLMv2 vagy Basic hitelesítés).
  - Közös beérkezett nézet fiókszűrővel, mappafa (almappák összecsukhatók), keresés.
  - Olvasás: HTML-levelek JavaScript nélkül, távoli képek csak engedéllyel (levelenként
    megjegyezve), mellékletek megnyitása.
  - Írás, válasz, válasz mindenkinek, továbbítás (mellékletekkel); a megválaszolt és
    továbbított levelek ikont kapnak.
  - Többes kijelölés hosszú nyomással: olvasott/olvasatlan, csillag, törlés, áthelyezés.
  - Áthelyezés/másolás a legutóbbi célmappákkal (egyenként vagy mind eltávolítható).
  - „További 50 letöltése” a lista alján; automatikus frissítés kétpercenként.
  - Elrendezés: telefonon álló nézetben lista ↔ olvasó, menüben a mappák és a Beállítások,
    alul Levelek/Naptár/Névjegyek; fekvő nézetben és tableten lista + olvasó, nagy
    képernyőn mappafával. Világos és sötét téma a rendszer szerint.
  - Fiók felvétele és szerkesztése mentés előtti teszttel; fiókok sorrendje állítható.
  - A naptár és a névjegyek a következő verzióban érkeznek.
- A GitHub-kiadás az APK-t is tartalmazza.

## 1.2.3 – 2026-11-19
- Javítva: Linuxon a program néha indulás után azonnal leállt („Fatal Python error: Aborted”).
  Induláskor minden fiók a saját háttérszálán egyszerre olvasta a jelszavát a rendszer
  kulcstartójából (Secret Service / D-Bus), miközben a titkosító könyvtár is ekkor töltődött be
  – ezek nem szálbiztosak. Most:
  - a kulcstartót egyszerre csak egy szál használja, a kiolvasott titkok a memóriában maradnak;
  - a kulcstartó és a titkosító könyvtár induláskor, a fő szálon töltődik be;
  - a Python szemétgyűjtése csak a fő szálon fut (időzítve), így Qt-objektum sosem
    szabadul fel háttérszálon.

## 1.2.2 – 2026-11-19
- A Microsoft 365 fióktípus gombja egyelőre rejtve van az új fiók ablakában (amíg nincs
  beépített Microsoft-alkalmazás). Egy meglévő Microsoft 365-fiók szerkesztésekor látszik.
- További levelek: ha a lista aljára görgetsz, és a legutóbbi letöltés elérte a beállított
  darabszámot (vagyis a szerveren valószínűleg van még), a lista alján megjelenik a
  „További N letöltése” gomb. Mappánként és az Összes beérkezett nézetben is működik
  (fiókonként), többször egymás után is; a háttérfrissítés a megnövelt darabszámmal fut
  tovább (újraindításig). A Gmail 500 levél fölött is lapozva tölt.
- Frissítéskor (és a továbbiak letöltésekor) a lista görgetése helyben marad.

## 1.2.1 – 2026-11-17
- Fiók hozzáadása: a fióktípusok sorrendje IMAP, Google, Exchange, Microsoft 365, CalDAV.
- „Kapcsolat tesztelése” minden fióktípusnál, mentés előtt (eddig csak IMAP-nál): IMAP+SMTP,
  Exchange (mappák, naptárak), Google és Microsoft 365 (böngészős bejelentkezés, mappák,
  naptárak), CalDAV (naptárak). Google-nél és Microsoft 365-nél a teszt során történt
  bejelentkezés a mentett fióknál megmarad (nem kell kétszer belépni); Mégse esetén törlődik.
  Szerkesztéskor az üresen hagyott jelszó helyett a tárolt jelszóval próbál.
- A gyakori kapcsolódási hibák érthető magyar üzenetet kapnak (elutasított kapcsolat,
  ismeretlen szervernév, időtúllépés, SSL-hiba, hibás jelszó).

## 1.2 – 2026-11-17
- Új fióktípus: **Microsoft 365** (Exchange Online, Outlook.com) a Microsoft Graph API-n,
  böngészős Microsoft-bejelentkezéssel (OAuth, MSAL). Az Exchange Online-ban az EWS 2026
  októberétől megszűnik, ezért a felhős postafiókokhoz ez az új típus kell; a helyi Exchange
  Serverhez továbbra is az „Exchange” (EWS) típus való.
  - Levelek: mappafa, gyors frissítés (csak az új levelek adatlapja töltődik le), keresés,
    olvasott/olvasatlan, zászló (csillag), kategóriák (címkék), áthelyezés, másolás, törlés,
    megválaszolt/továbbított jelölés (az Outlookkal közös módon), beágyazott képek,
    mellékletek, forrás.
  - Küldés: válasz a szálban (createReply), mellékletek 3 MB fölött is (feltöltési munkamenet),
    címzett-javaslat a gyakori partnerekből.
  - Naptár (összes naptár, egész napos és ismétlődő események, létrehozás/módosítás/törlés) és
    névjegyek (olvasás, írás).
  - A levelek változatlan azonosítót kapnak, így áthelyezés után is követhetők.
- A titkok darabolva is tárolhatók a kulcstartóban (a Windows Hitelesítőadat-kezelő
  bejegyzésenként csak kb. 1280 karaktert fogad el, a Microsoft-tokenek ennél nagyobbak).

## 1.1 – 2026-11-16
- Windows: a beépített Google-bejelentkezés (OAuth) most működik. A google_client.json
  eddig is bekerült a telepítőbe, de a PyInstaller 6 az _internal mappába teszi, és a program
  nem ott kereste. A GitHubos build most ellenőrzi is, hogy a csomagolt program megtalálja.
- Megválaszolt és továbbított levelek: kis nyíl ikon a tárgy előtt (a buboréksúgóban szövegesen
  is). IMAP: \Answered / $Forwarded jelző; Exchange: az Outlookkal közös „utolsó művelet”
  tulajdonság; Gmail: ha a szálban van tőled küldött, későbbi levél. A FlowMailből küldött
  válasz/továbbítás után az eredeti levél azonnal megjelölődik (a szerveren is).
- Több levél kijelölése (Ctrl+kattintás, Shift+kattintás, Ctrl+A): törlés (Del), olvasott /
  olvasatlan, csillag, áthelyezés és másolás egyszerre – jobb klikk a kijelölésen, a
  billentyűparancsok, vagy húzás a mappára. A kijelölés a háttérfrissítéskor is megmarad.
- Legutóbbi célmappák: az Áthelyezés / Másolás menük tetején a legutóbb használt mappák
  (fiókonként 8). A „Legutóbbiak kezelése” almenüben egyenként eltávolíthatók, vagy a lista
  üríthető.

## 1.0.9 – 2026-11-15
- Külső képek: ha egy levélnél egyszer betöltöd őket (kép ikon az olvasó műveletsávjában),
  a program megjegyzi, és újranyitáskor – újraindítás után is – rögtön megjelennek. A képek a
  gépre mentődnek (~/.cache/FlowMail/images, legfeljebb 300 MB), így másodszor már hálózat
  nélkül, azonnal látszanak. A döntés a levél Message-ID-jához kötődik, ezért áthelyezés után
  is megmarad. A kép ikon most kapcsoló: újbóli kattintással a képek ennél a levélnél újra tiltva.
- A Gyorsítótár ürítése a mentett képeket is törli.

## 1.0.8 – 2026-11-15
- Javítva: a fiókok sorrendje (Beállítások → Fiókok) most mindenhol ugyanaz: a mappalistában,
  az „Összes beérkezett” alatt, a Kedvencek fiókcsoportjaiban, a naptárak és a címjegyzékek
  között is. Eddig a Kedvencek a régi sorrendben maradtak, induláskor pedig a fiókok a
  kapcsolódás sorrendjében kerülhettek az „Összes beérkezett” és a naptárak alá.

## 1.0.7 – 2026-11-15
- Javítva: az új levelek csak újraindítás után jelentek meg. Az „Összes beérkezett” nézet
  csak akkor frissült, ha minden fiók végzett, és közben nem indult újabb frissítés – sok fiók
  és gyakori (pl. percenkénti) frissítés mellett ez sosem teljesült. Most minden fiók levelei
  azonnal megjelennek, amint megérkeznek, és egy mappára egyszerre csak egy lekérés fut
  (a frissítések nem torlódnak egymásra).
- Gyorsabb frissítés: IMAP-on és Exchange-en a már ismert leveleknek csak az állapota
  (olvasott, csillag, címkék) töltődik le, a fejléc és az előnézet csak az új leveleknek.
- IMAP: minden frissítésnél újra megnyitja a mappát, így azok a szerverek is friss állapotot
  adnak, amelyek a nyitva tartott mappában nem jelzik az új leveleket.
- Frissítéskor a mappák olvasatlan-számai is frissülnek (eddig csak indításkor).
- Javítva: a levélnézet helyi menüjében a „Forrás megtekintése” és a „Nyomtatás” hibát okozott.

## 1.0.6 – 2026-11-15
- Levelek áthelyezése és másolása mappák között (IMAP, Exchange, Gmail):
  - jobb kattintás egy levélen → Áthelyezés / Másolás, almappák szerinti almenükkel;
  - húzással a levéllistából az oldalsáv egy mappájára (Ctrl lenyomva: másolás);
  - Ctrl+Shift+V (áthelyezés), Ctrl+Shift+C (másolás), és új gomb az olvasó műveletsávjában.
  Gmailben a mappa címke: az áthelyezés a forráscímkét cseréli, a másolás új címkét tesz fel.
  A kitűzött levél áthelyezés után is kitűzve marad (ha a szerver megadja az új azonosítót).
- Mappafa: az almappák a szülőjük alatt jelennek meg (pl. INBOX / Important → a Beérkezett
  üzenetek alatt), kis nyíllal összecsukhatók; az összecsukott mappa jelvénye az almappák
  olvasatlanjait is mutatja. Az összecsukás megmarad újraindítás után is. Gmailben a
  beágyazott címkék („Ügyfelek/ABC”), Exchange-ben az almappák is fában látszanak.
- Frissítéskor megmarad az oldalsávban kijelölt mappa.

## 1.0.5 – 2026-11-15
- Windows: a címsor a választott témát követi (sötét/világos mód; Windows 11-en a pontos
  háttér- és szövegszín, kiemelőszínű ablakkeret, kerekített sarkok).
- Windows: Segoe UI Variable betűtípus Windows 11-en (Segoe UI Windows 10-en), saját
  tálca-azonosító – a tálcán a FlowMail ikonja jelenik meg és helyesen csoportosul.
- GitHub Actions: a .deb és a Windows-telepítő automatikusan készül; v* tagre GitHub Release.

## 1.0.4 – 2026-11-15
- IMAP-fiók: külön SMTP-felhasználónév és -jelszó adható meg („Külön SMTP-belépés”), ha a kimenő
  szerver más bejelentkezést kér; üres SMTP-jelszóval bejelentkezés nélkül küld (belső relay).
  A jelszó a kulcstartóban, külön bejegyzésben van; az export/import is kezeli.
- A fiók-ablakban nem marad üres sáv a mezők alatt.

## 1.0.3 – 2026-11-15
- Javítva: indítás után azonnal bezáródott (összeomlott) a Debian 13 PySide6 6.8-as Qt-jával.
  Oka az 1.0.1-ben a lekerekített menükhöz bevezetett alkalmazásszintű eseményszűrő volt, ami
  a PySide6 6.8-ban végtelen rekurziót okoz. A menük most saját osztályt kapnak, szűrő nélkül.
- Hibanapló: ~/.cache/FlowMail/flowmail.log – összeomlás esetén is ide kerül a hívási lánc.

## 1.0.2 – 2026-11-15
- Beépített Google OAuth-kliens: a Google-fiók felvételéhez nem kell semmilyen fájlt megadni,
  csak bejelentkezni (Debian: /etc/flowmail/google_client.json, Windows: a program mappája).

## 1.0.1 – 2026-11-15
- A levélnézet helyi menüje magyar és az app stílusú (Másolás, Hivatkozás megnyitása a böngészőben,
  Hivatkozás címének másolása, Levél írása mailto: címre, Kép másolása, Összes kijelölése,
  Nyomtatás, Forrás) – a Chromium angol menüje (Back, Reload, Save page…) helyett.
- A Qt saját szövegei magyarul (pl. szövegmezők menüje: Visszavonás, Kivágás, Beillesztés…).
- Minden lenyíló menü, legördülő lista és súgóbuborék az app stílusában, lekerekített sarkokkal.

## 1.0.0 – 2026-11-15
- Első teljes kiadás.
- Saját stílusú nyomtatási ablak (nyomtató, példányszám, papírméret, tájolás, színek, kétoldalas,
  vagy mentés PDF-be) – a programban már egyetlen rendszerablak sem jelenik meg.
- Beállítások → Általános: Fejlesztő: Schuszter Zsolt.
- Debian-csomag (.deb) és Windows-telepítő (Inno Setup, modern varázsló) készítése.
- A beépített Google-kliens helye: /etc/flowmail/google_client.json (Linux), illetve a program
  mappája (Windows).

## 0.9.5 – 2026-11-15
- A fájlválasztó azonnal megnyílik (kb. 0,1 mp). Eddig megnyitáskor minden csatolt meghajtót
  lekérdezett, és egy elérhetetlen hálózati meghajtó (SMB/NFS/sshfs) akár fél percig is
  blokkolhatta. Most a helyi meghajtókat a háttérben, a /proc/mounts-ból gyűjti, a hálózati
  meghajtókat kihagyja, és csak az aktuális mappát figyeli.

## 0.9.4 – 2026-11-15
- Kitűzött levelek a Kedvencek fölött: bármely fiók bármely mappájából kitűzhető levél
  (jobb kattintás → Kitűzés, gombostű a levél fölött, vagy Ctrl+T). A kitűzés a gépen tárolódik,
  kapcsolódás nélkül is listázható; a gyorsítótár ürítése nem törli.

## 0.9.3 – 2026-11-15
- Gmail kéréskorlát („Quota exceeded”): a FlowMail jóval kevesebb kérést küld – a már ismert
  levelek fejlécét nem kéri le újra (a gyorsítótárból is), csak az olvasatlan/csillag állapotot;
  a kéréseket ütemezi, korlátnál vár és újrapróbál.
- A háttérben futó frissítés kéréskorlát-hibája nem ugró ablakban, hanem az oldalsáv alján jelenik meg.
- A hibaablak a „<…>” jeleket tartalmazó üzeneteket is teljesen mutatja; egyszerre csak egy hibaablak.

## 0.9.2 – 2026-11-15
- Gyorsítótár: a letöltött levéllisták és megnyitott levelek a gépen maradnak (SQLite). Mappaváltáskor
  és induláskor azonnal megjelennek – még a kapcsolódás előtt –, a friss adat a háttérben jön.
  Beállítások → Szinkronizálás: be/ki, méretkorlát, ürítés.
- Exchange: a meghívók, válaszok és lemondások (MeetingRequest stb.) nem okoznak hibát az
  Elküldött és más mappákban.
- Érthető Google-hibaüzenetek (pl. „A Gmail API nincs bekapcsolva…” kattintható linkkel, vagy
  „nem kapott engedélyt”), bejelentkezéskor ellenőrzi, hogy minden hozzáférést megadtál-e.
- Google-fióknál „Újra bejelentkezés” gomb (Beállítások → Fiókok → Szerkesztés).
- A hibaablakban a hosszú linkek is tördelődnek és kattinthatók.

## 0.9.1 – 2026-11-15
- A naptárak színe a fiók színét követi (az első naptár pontosan a fiók színe, a többi annak
  árnyalata); a fiók színének módosítása azonnal látszik a naptárban is (CalDAV-nál is).
- Több fiók és naptár párhuzamos betöltése kevés magos gépen is.

## 0.9.0 – 2026-11-15
- Jól olvasható szinkronállapot az oldalsáv alján (háttérképpel is).
- Szinkronizálás közben folyamatcsík, „x / y levél” és letöltött adatmennyiség (KB/MB);
  a három rész külön-külön kapcsolható (Beállítások → Szinkronizálás → Állapotjelző).
- Fiókok exportálása és importálása (Beállítások → Fiókok): jelszavakkal vagy nélkülük,
  jelszóval titkosítva (PBKDF2 + Fernet) vagy anélkül.

## 0.8.0 – 2026-11-15
- Kedvencek fiókonként csoportosítva, a fiók neve a mappák fölött.
- Fiók: külön név az appban és a kimenő leveleken; saját szín választható.
- Feladók logója a domainjükről (kikapcsolható, gyorsítótárazva).
- A CalDAV-fiók csak a naptárban jelenik meg, a levelek között nem.
- Szinkronizálás: időszak, levelek száma mappánként, letöltési korlát (csak fejléc … teljes),
  „Teljes levél letöltése” gomb a nagy leveleknél.
- Nyomtatás és mentés PDF-be (Ctrl+P).
- Címjavaslatok gépelés közben: névjegyek, akiknek írtál, akiktől kaptál levelet, Exchange-nél
  a globális címlista is.
- Levéllista rendezése: dátum, feladó, tárgy, méret, olvasatlanok vagy csillagozottak elöl.
- Mellékletek: megnyitás, mentés, összes mentése, figyelmeztetés futtatható fájloknál;
  továbbításkor a mellékletek is mennek.
- A levéllistában nincs vízszintes görgetősáv.

## 0.7.0 – 2026-11-15
- Verziószám az ablak címében (FlowMail 0.7.0).
- Kedvencek: a mappa mellett a fiók színes pöttye és neve.
- Levéllista: a dátum alatt csillag és olvasott/olvasatlan kapcsoló; szűrés csillagozottra.
  A csillag Gmailben „Csillagozott”, Exchange-ben Outlook-zászló, IMAP-on \Flagged.
- Naptár: Nap, Hét, Hónap és Napirend nézet; események létrehozása, szerkesztése, törlése
  (Exchange, Google, CalDAV). Dupla kattintás az üres helyre: új esemény.
- Névjegyek: létrehozás, szerkesztés, törlés (Exchange, Google, helyi címjegyzék);
  „Feladó felvétele a névjegyek közé” a levél jobb kattintásos menüjében.
- A „Fiók hozzáadása” gomb kikerült az oldalsávból (Beállítások → Fiókok).
- Google: a névjegyek írásához új jogosultság kell, ezért a Google-fiókba egyszer újra be kell lépni.
- Magyar dátumformátumok, új görgetősávok.

## 0.6.0 – 2026-11-15
- Bal szélső sáv: Levelek / Naptár / Névjegyek nézet (Ctrl+1/2/3), alul a Beállítások.
- Naptár: havi nézet, a kiválasztott nap eseményei oldalt, naptárak ki-be kapcsolása.
- Névjegyek: címjegyzékenként vagy együtt, kereséssel, „Levél írása” gombbal.
- Címkék: Gmail-címke, Outlook-kategória, IMAP-kulcsszó (Thunderbird-kompatibilis).
  Jobb kattintásos menü, szűrés címkére és olvasatlanra, címkék kezelése a Beállításokban.
- Kedvencek húzással rendezhetők, mappák a Kedvencek közé húzhatók.
- Minden ablak az alkalmazás stílusában (kérdések, figyelmeztetések, színválasztó, mentés).
- Háttérszín és halványítható háttérkép.
- Az ablak mérete, helyzete és a panelek szélessége megmarad bezáráskor.
- Verziószám: Beállítások → Általános, illetve `python -m flowmail --version`.

## 0.5.0
- IMAP/SMTP fiókok, beépített Google OAuth-kliens támogatása, színsémák, saját fájlválasztó.

## 0.4.0
- Új levélíró (chipek, formázás, mellékletek), a Beállítások új stílusa.

## 0.3.0
- Átnevezés FlowMailre, Beállítások, kedvencek, forrás megtekintése, HTML-aláírás.

## 0.2.0
- Háromhasábos felület, egyesített beérkezett mappa.

## 0.1.0
- Első változat (Levelező): Exchange (EWS), Google, CalDAV.
