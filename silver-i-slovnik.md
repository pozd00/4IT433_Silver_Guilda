# Silver I · Slovník businessových pojmů

**DPP / PID · 4IT433 · finální znění definic pro Silver**

Slovník sjednocuje význam pojmů z projektového zadání, business otázek a modelu Silver. Definice zde mají finální znění. Při zpracování se neznámá hodnota odlišuje od záporného výsledku.


## 1. Organizace a zdroje

| Pojem | Definice pro Silver |
|---|---|
| DPP | Dopravní podnik hl. m. Prahy, a.s. Hlavní dopravce Pražské integrované dopravy, provozuje metro, tramvaje, trolejbusy a většinu městských autobusů. V projektu je zadavatelem (product owner je vyučující). |
| PID | Pražská integrovaná doprava. Jednotný dopravní systém Prahy a Středočeského kraje se společným tarifem a jízdními řády. |
| ROPID | Regionální organizátor Pražské integrované dopravy. Objednává a koordinuje dopravu v PID; DPP je jedním z dopravců, které objednává. |
| Dopravce | Firma, která na lince skutečně provozuje spoje. Na jedné lince se může dopravce v čase měnit. |
| Golemio | Datová platforma Operátora ICT s API pro polohy a zpoždění vozidel, odjezdové tabule a hlášení o provozu. |
| Operátor ICT | Organizace, která provozuje Golemio a pražský portál otevřených dat. |
| ČSÚ | Český statistický úřad. Zdroj počtu obyvatel a návštěvnosti ubytovacích zařízení (turistická sezóna). |
| Product owner (PO) | Zástupce zadavatele, v kurzu vyučující. Upřesňuje požadavky a schvaluje definice pojmů. |

## 2. Přepravní kontrola, pohledávky a péče o cestující

| Pojem | Definice pro Silver |
|---|---|
| Přepravní kontrola | Úkon revizora, při kterém se prověřuje platnost jízdního dokladu. Případ v interních datech není soupis všech zkontrolovaných cestujících. |
| Revizor | Osoba provádějící přepravní kontrolu. Má omezenou dobu platnosti oprávnění; kontrola mimo toto období je podezřelý případ. |
| Jízda načerno | Cestování bez platné jízdenky. Cestující, který je takto přistižen, je „cestující bez platné jízdenky“ (ve zkratce „černý pasažér“). |
| Poměr jízdy načerno k prodejům | Počet zjištěných případů bez platné jízdenky dělený počtem prodaných jízdenek ve stejném místě a období. Při nulovém jmenovateli se podíl neuvádí. Nejde o podíl neplatících cestujících. |
| Opakovaný černý pasažér (recidivista) | Osoba s nejméně dvěma různými případy bez platné jízdenky během 12 po sobě jdoucích měsíců. Počítají se případy s úhradou i bez ní, vynechávají se kontroly s uznanou reklamací. Totožnost se spojuje přes ověřený pseudonym, neprokázaná totožnost se vykáže zvlášť. Při kratším pokrytí se použije celé dostupné období a uvede se jeho rozsah. |
| Přirážka k jízdnému | Peněžní částka, kterou musí zaplatit cestující bez platné jízdenky. Vzniká z ní pohledávka. |
| Pohledávka | Dluh cestujícího vůči DPP vzniklý z přirážky. Má stav, termíny a může se platit, reklamovat nebo vymáhat. |
| Zvýhodněná úhrada | Úhrada nižší přirážky na místě nebo do 15 dnů od kontroly podle definice zadání; počítá se dosažení celé částky po příslušné slevě, ne pouhá dílčí platba. |
| Platba na místě | Úhrada přirážky přímo při kontrole, typicky u revizora, bez dalšího řízení. |
| Platba | Úhrada nebo evidovaný pokus o úhradu konkrétní pohledávky. Jedna pohledávka může mít více položek; do inkasa se počítají jen úspěšné platby. |
| Doba úhrady | Počet dní od kontroly do první plné úhrady pohledávky. U dílčích plateb rozhoduje datum, kdy kumulované úspěšné platby dosáhnou dlužné částky se zohledněním uznané slevy. |
| Vymáhání | Soubor kroků, kterými DPP získává neuhrazenou pohledávku, od upomínky po exekuci. |
| Upomínka | První krok vymáhání, výzva k zaplacení dluhu. |
| Exekuce | Nejtvrdší krok vymáhání, nucené vymožení dluhu. |
| Cesta vymáhání | Časově seřazená posloupnost evidovaných kroků vymáhání jedné pohledávky. Výsledek se hodnotí podle celé posloupnosti, ne jen podle počtu jednotlivých kroků. |
| Výtěžnost vymáhání | Pro skupinu pohledávek se stejnou cestou vymáhání: dokončené inkaso po zahájení vymáhání po odečtu souvisejících dokončených vratek, dělené součtem jejich neuhrazených částek při zahájení. Při nulovém jmenovateli se podíl neuvádí; následná úhrada sama o sobě nedokazuje účinek vymáhání. |
| Nevymahatelná pohledávka | Pohledávka po konečném kroku vymáhání, která zůstala neuhrazená zcela nebo zčásti. Vykazuje se jen neuhrazený zůstatek; pohledávka ve lhůtě, stále vymáhaná nebo zrušená po uznané reklamaci se nepočítá. |
| Inkaso | Součet skutečně přijatých plateb včetně úhrad na místě a po zahájení vymáhání. |
| Čistý výnos přepravní kontroly | Inkaso minus dokončené vratky po uznaných reklamacích; nedokončené vratky, nevymahatelný zůstatek ani náklady vymáhání se od inkasa neodečítají. Výnos se přiřazuje k měsíci kontroly. |
| Reklamace (námitka proti přirážce) | Podání cestujícího, kterým zpochybňuje oprávněnost přirážky. Může být uznána, částečně uznána nebo zamítnuta. |
| Důvod reklamace | Důvod, proč cestující rozporuje přirážku. Důvod je samostatný údaj, odlišný od výsledku; při chybějícím či nepřiřazeném kódu je neznámý. |
| Uznaná reklamace | Reklamace uznaná úplně nebo částečně; také „úspěšná reklamace“. Pokud byla přirážka uhrazena, může následovat vratka. |
| Doba vyřízení reklamace | Čas mezi podáním a rozhodnutím o reklamaci. |
| Vratka | Vrácení již uhrazených peněz cestujícímu; jeden řádek může označovat pokus o vrácení. Do odečtu inkasa se počítá pouze doložená dokončená vratka. |
| Selhaná vratka | Pokus o vrácení peněz, který nebyl dokončen úspěšně. Do vrácené částky nevstupuje; pozdější pokus se hodnotí samostatně. |
| Podnět cestujícího | Stížnost, pochvala nebo dotaz cestujícího (například na zpoždění, chování personálu nebo funkci automatu). |
| Asistence policie | Účast policie při přepravní kontrole. Vykazuje se jen na základě explicitního záznamu, nikoli odhadem z textu nebo z chybějících údajů. |
| Konfliktní kontrola | Kontrola s doloženým sporem nebo zásahem. Evidence asistence policie je dílčí ukazatel, nikoli doklad o všech konfliktech; chybějící evidence neznamená bezkonfliktní kontrolu. |
| Kontrola mimo období platnosti revizora | Kontrola, jejíž čas leží mimo všechny doložené intervaly oprávnění identifikovaného revizora. Chybějící revizor či interval znamená, že platnost nelze určit, nikoli porušení. |
| ZOPPK | Zápis o provedené přepravní kontrole. Číslo zápisu slouží mj. k dohledání přirážky pro platbu online ([DPP: On-line platba pokuty](https://www.dpp.cz/jizdne/pokuty-revizori/on-line-platba-pokuty)). |
| Cestující | Osoba evidovaná v přepravní agendě. Identita osoby a její účet v aplikaci jsou různé entity; jejich souvislost musí být doložena společným klíčem. |
| Výtěžnost z přirážek | Čistý výnos dělený celkovou předepsanou částkou všech pohledávek ve stejné skupině. Při nulovém jmenovateli se nevypočítává. |
| Číselník kroků vymáhání | Referenční seznam evidovaných kroků včetně příznaku konečnosti. Samotný výskyt kroku exekuce není důkazem, že vymáhání skončilo. |
| Důvod selhání vratky | Doložený důvod neúspěšného pokusu o vrácení částky. Stav selhání potvrzuje výsledek pokusu, nikoli příčinu. |
| Stav pohledávky, reklamace, vratky a vymáhání | Stav každé entity vyjadřuje její vlastní fázi či výsledek. Kódy patří do samostatných číselníků; neznámý kód nesmí automaticky znamenat zaplaceno, uznáno, vráceno ani ukončeno. |

## 3. Prodej jízdenek a mobilní aplikace

| Pojem | Definice pro Silver |
|---|---|
| Prodejní kanál | Cesta, kterou cestující jízdenku koupil: mobilní aplikace, SMS, automat, terminál ve voze nebo prodejní místo. |
| Automat | Stacionární prodejní zařízení na zastávce nebo ve stanici. |
| Terminál ve voze | Platební zařízení uvnitř vozidla. |
| Prodejní místo | Přepážka nebo kamenná prodejna. |
| SMS jízdenka | Jízdenka koupená odesláním SMS. |
| Tarif / druh jízdenky | Tarif stanoví pravidla a ceny jízdného; druh jízdenky je konkrétní produkt s vlastní cenou, časovou a územní platností. |
| Krátkodobá jízdenka | Jízdenka pro jednotlivou krátkou cestu nebo krátký časový úsek. V analýze se zařazuje podle skupiny produktu v tarifním číselníku, ne odhadem z délky nebo ceny. |
| Vícedenní jízdenka (24h, 72h) | Jízdenka platná 24 nebo 72 hodin od aktivace. Typicky ji kupují turisté. |
| Aktivace jízdenky | Událost, která uvede dříve zakoupený doklad do procesu nabytí platnosti. Čas aktivace a začátek platnosti jsou samostatné údaje, pokud mezi nimi tarif stanoví prodlevu. |
| Stav jízdenky při kontrole | Výsledek vyhodnocení dokladu vůči času kontroly: platný, ještě neplatný, prošlý, zakoupený až po kontrole, nebo bez doložené jízdenky při úplných datech. Při neověřené vazbě na účet, neúplných záznamech či chybějícím času se uvede `NELZE_URČIT`. |
| Ochranná lhůta | Pro projekt analytické okno po začátku kontroly pro označení pozdějšího nákupu. Délka je parametr analýzy a musí být uvedena spolu s výsledkem; nejde o tarifní lhůtu ani o důkaz úmyslu. |
| Zrušená / vrácená transakce | Storno ruší zaznamenaný prodej; refundace vrací zaplacenou částku. Události se vykazují odděleně podle doloženého stavu či události, nikoli podle absence v inkrementu. |
| Zpoždění zápisu prodeje | Rozdíl mezi časem původního zápisu do zdrojové databáze a časem prodeje. Technický čas načtení do Bronze jej nenahrazuje. |
| Relace aplikace | Jedno otevření mobilní aplikace od spuštění po ukončení. |
| Událost v aplikaci | Jednotlivá akce uživatele nebo aplikace: nákup, platba, aktivace, vyhledání spojení, pád. |
| Pád aplikace | Neočekávané ukončení aplikace. |
| Selhaná platba | Pokus o platbu v aplikaci, který neskončil úspěšným nákupem. |
| Opuštění nákupu | Uživatel začal nákup, ale nedokončil ho. Ukazuje, kde proces vázne. |
| Push kampaň / notifikace | Zpráva odeslaná do aplikace. Cílem je zvýšit nákupy, retenci nebo informovanost. |
| Aktivní uživatel | Uživatel s alespoň jednou relací aplikace v posledních 30 dnech k datu vyhodnocení. |
| Retence (věrnost) | Podíl uživatelů, kteří se do aplikace vrátí po určité době nebo nakoupí opakovaně. |
| Zdroj registrace | Kanál uložený u vzniku účtu, například kampaň nebo obchod s aplikacemi. Není totožný s prodejním kanálem a při chybějícím údaji se uvádí jako neznámý. |
| Atribuční okno | Určený interval od zaznamenané interakce s kampaní, v němž lze následný nákup kampani přiřadit podle stanoveného pravidla. Výsledek uvádí dobu okna i typ interakce; přiřazení nedokazuje účinek kampaně. |
| Recenze aplikace | Hodnocení a komentáře z App Store a Google Play. |
| Účet v aplikaci | Identita uživatele mobilní aplikace ve zdrojovém systému. Chybějící nebo nepotvrzená vazba na cestujícího se nevydává za informaci, že cestující účet nemá. |
| Prodej jízdenky | Jedna evidovaná prodejní událost k jízdence se zdrojovým identifikátorem. Jeden doklad se nepřepočítává jako další prodej podle zobrazení či formy dokladu. |
| Lokalizovaný prodej | Prodej s doloženým přiřazením k zařízení či lokalitě transakce. Nákupní místo a místo skutečné jízdy nejsou totéž; kanál sám o sobě lokalitu nedokládá. |

## 4. Doprava, jízdní řády a provoz

| Pojem | Definice pro Silver |
|---|---|
| Linka | Pravidelná dopravní trasa s číslem nebo označením (například tramvajová linka 22). |
| Spoj | Jedna konkrétní jízda vozidla po lince v určitém čase. |
| Zastávka | Místo, kde vozidlo staví. Každá má identifikátor a souřadnice. |
| Uzel | Skupina zastávek se společným názvem, například obě strany přestupního místa. |
| Přestupní uzel | Uzel, kde se potkává více linek nebo druhů dopravy. |
| Konečná | Poslední nebo první zastávka linky. |
| Tarifní pásmo | Oblast tarifu PID. Fyzické nástupiště může mít více záznamů PID/GTFS a více tarifních variant; nelze-li přiřadit jediné pásmo konkrétní události, zůstává neznámé. |
| Městská část | Správní část Prahy. Používá se k agregaci provozu a kontrol. |
| Druh dopravy | Metro, tramvaj, trolejbus, autobus apod. V GTFS se označuje jako `route_type`. |
| Jízdní řád | Plán spojů linek. Veřejně dostupný ve formátu GTFS. |
| GTFS | Standardní formát jízdních řádů (linky, spoje, zastávky, časy zastavení, kalendář). PID jej zveřejňuje denně. |
| GTFS Realtime | Doplněk GTFS pro aktuální polohy a zpoždění vozidel. |
| Provozní den (service day) | Den, ke kterému jízdní řád patří. Noční spoje po půlnoci stále patří k předchozímu provoznímu dni. |
| `service_id` | Identifikátor, který v GTFS určuje, ve které dny daný spoj jezdí (pracovní den, víkend, svátek). |
| Časy nad 24:00:00 | V GTFS má spoj po půlnoci čas například 25:10:00. Uchovává se jako sekundy od začátku provozního dne a převádí se na reálný čas v `Europe/Prague`. |
| Plánovaný odjezd | Čas odjezdu podle jízdního řádu. |
| Predikovaný odjezd | Odhad odjezdu systémem v reálném čase. Není to skutečný průjezd. |
| Skutečný odjezd / průjezd | Čas, kdy vozidlo zastávkou skutečně projelo. Bez důkazu ze zdroje se nesmí odvozovat z predikce. |
| Poloha vozidla | Poloha vozidla v daném okamžiku. Stejné vozidlo v jiném čase není duplicita. |
| Zpoždění | Rozdíl skutečného a plánovaného času pro doložený průjezd. Rozdíl predikovaného a plánovaného času je predikované zpoždění. Uložené snímky netvoří úplnou historii provozu. |
| Odjezdová tabule | Seznam nejbližších odjezdů ze zastávky. |
| Mimořádnost | Neplánovaná událost v provozu, například nehoda, porucha nebo odchylka od jízdního řádu. |
| Výluka | Plánované omezení provozu, například oprava trati, s dopadem na trasy linek. |
| Vyrovnávací čas | Plánovaná rezerva pro absorpci zpoždění, typicky mezi příjezdem a navazujícím odjezdem téhož vozidla po odečtu nutného obratu. Samotná mezera mezi spoji bez vazby na vozidlo rezervu nedokazuje. |
| Nabídka kapacity | Kapacita je počet míst, která mohou spoje nabídnout; k výpočtu jsou nutné kapacity vozidel. Počet plánovaných spojů či zastavení je ukazatel dopravní nabídky, nikoli počtu míst. |
| Slepé místo | Lokalita s vysokou plánovanou nabídkou spojů, nízkým evidovaným prodejem a nízkým počtem evidovaných kontrol ve stejném období; limity se uvedou s výsledkem. Nízký prodej sám o sobě neprokazuje jízdu bez jízdenky. |
| Turistická sezóna | Období zvýšené návštěvnosti Prahy, odvozené z dat ČSÚ o ubytování. |
| Svátek | Státní svátek ČR (Nager.Date). Mění chování cestujících a provoz. |
| Intenzita provozu | Počet spojů za časovou jednotku v dané oblasti; vždy se rozlišuje plánovaná intenzita od pozorované a uvádí se rozsah pozorování. |
| Místo zobrazení hlášení | Zastávka či tabule, kde je dopravní informace zobrazena; není automaticky místem dopadu události. |
| Zasažená zastávka | Zastávka, jejíž provoz je omezen podle strukturované vazby či jiného doloženého údaje; samotné zobrazení hlášení ji neidentifikuje. |
| ASW identifikátor | Kombinace čísla uzlu a čísla zastávky v datech PID. Samotné ID uzlu nelze použít jako GTFS `stop_id`. |

## 5. Datové pojmy (ingest, bronze, silver)

| Pojem | Definice pro Silver |
|---|---|
| Ingest | Přenos dat ze zdroje do Fabric. |
| Bronze | Vrstva s věrně uloženými zdrojovými záznamy či surovými odpověďmi a technickými metadaty načtení. Obchodní interpretace se provádí až ve Silver. |
| Silver | Vrstva s vyčištěnými, typově správnými, deduplikovanými a propojenými daty, nad kterou analytik odpovídá na otázky. |
| Gold | Analytická vrstva a reporty. V tomto kurzu mimo rozsah. |
| Inkrementální načítání | Načítání jen nových nebo změněných záznamů podle času změny. |
| Watermark | Poslední zpracovaná hodnota času změny, od které navazuje další načtení. |
| Idempotence | Opakované spuštění téhož načtení dá stejný výsledek a nevytvoří duplicity. |
| Deduplikace | Odstranění opakovaných záznamů téže entity. |
| Business klíč | Identifikátor entity ze zdroje, například `receivable_id`. |
| Granularita | Co přesně znamená jeden řádek tabulky (například jeden spoj na jedné zastávce v jednom dni). |
| Pseudonymizace | Nahrazení přímých identifikátorů pseudonymem; případné doplňující informace pro určení osoby jsou oddělené a chráněné. Pseudonymizace není anonymizace. |
| Osobní údaj | Jméno, adresa, e-mail, datum narození, číslo dokladu. Zachází se s ním jako se skutečným. |
| SCD2 | Historizace změn: při změně se starý řádek uzavře (`valid_to`) a vznikne nový (`valid_from`, `is_current`). |
| Snapshot | Pravidelný snímek stavu dat. Alternativa k SCD2. |
| 3NF | Třetí normální forma: neklíčové atributy závisejí na klíči, na celém klíči a ne tranzitivně na jiném neklíčovém atributu. |
| Číselník | Malá referenční tabulka se sjednocenými hodnotami (stavy, kanály, druhy dopravy). |
| Mapovací tabulka | Tabulka, která převádí hodnoty nebo identifikátory z jednoho zdroje na jiný (například interní zastávka → GTFS zastávka). |
| Mapování zastávek | Přiřazení zastávek z interních dat k zastávkám v GTFS. Nejtěžší úloha silver vrstvy; samotný název nestačí. |
| Karanténa | Oddělené uložení záznamů, u nichž je nutné vyřešit nesoulad před jejich použitím pro konkrétní výpočet; původní záznam v Bronze se nemění. |
| DQ pravidlo | Pravidlo kvality dat, například unikátnost klíče nebo platnost data. |
| Lineage | Původ dat: od kterého zdroje a přes které kroky se dostala do silver. |
| Schema drift | Změna struktury zdroje (nový nebo odstraněný sloupec). V bronze se zachycuje, ne ztrácí. |
| Úplnost sběru | Podíl úspěšných stažení za den u průběžného sběru. |
| Čerstvost dat | Jak staré jsou nejnovější data v tabulce. |
| SLO | Cíl úrovně služby, například data v silver do 07:00. |
| SLA | Dohoda mezi dodavatelem a objednatelem o měřitelné úrovni služby; samotná metrika zpoždění není důkazem nedodržení SLA bez konkrétního závazku. |
| Materialized Lake View (MLV) | Materializovaný (předpočítaný) pohled v Microsoft Fabric. Uvádí se jako vysvětlení pojmu, nikoli jako povolený nástroj nebo součást návrhu pro kurz. |
| Datový kontrakt | Zápis toho, co tabulka obsahuje, v jakém formátu, s jakou aktuálností a kvalitou. |
| Datový slovník | Popis tabulek a sloupců včetně významu, typu a klasifikace. |
| Sirotek | Záznam, který podle evidovaného klíče nemá dohledatelného rodiče, například platba bez odpovídající pohledávky. Vykazuje se odděleně; povolená nepovinná vazba není totéž. |
| Nelze určit | Explicitní výsledek pro neúplná nebo nejednoznačná data; odlišuje chybějící důkaz od skutečné záporné hodnoty. |

## Podklady

- Zadání 4IT433 a prezentace **Co data znamenají pro DPP Silver**, snímky 9–12 (metriky přirážek, reklamace, recidiva a další společné definice).
- Zdrojový projektový slovník a orientační prohlídka základní struktury dat.
- [DPP: Činnost přepravní kontroly](https://www.dpp.cz/jizdne/pokuty-revizori/cinnost-prepravni-kontroly) (ZOPPK) a [PID: otevřená data](https://pid.cz/en/opendata/) (GTFS a identifikátory zastávek).
