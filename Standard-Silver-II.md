# Standard Silver II

**4IT433 · DPP / PID**  
Finální znění pro Milník 5 · revize modelu 06.

## 1. Rozsah a závaznost

Silver je společný relační model ve 3NF. Jeden řádek má jedno popsané zrno a jednoznačný klíč. V katalogu zůstává všech 47 tabulek z revize 06. Model je společný pro Q01–Q17; skutečná odpověď na otázku závisí na dostupných datech, jejich významu a doložených vazbách.

- **Core** je společné minimum pro každý tým. **Optional** vybírá squad podle svých otázek a dostupných vstupů. Katalog stanoví 22 tabulek core a 25 optional. Rozdělení se týká implementace Silver; nemění sběr ani rozsah dodávky Bronze.
- Zdrojem významu business pojmů je [slovník](https://github.com/pozd00/4IT433_Silver_Guilda/blob/main/silver-i-slovnik.md); seznam otázek a zdrojů je v [Q01–Q17](https://github.com/pozd00/4IT433_Silver_Guilda/blob/main/silver-i-business-otazky-a-zdroje.md).
- [Revize 06](https://github.com/pozd00/4IT433_Silver_Guilda/blob/main/silver-model-revize-06.md) má přednost před [diagramem rev. 05](https://github.com/pozd00/4IT433_Silver_Guilda/blob/main/silver-jednotny-model.pdf). Tento standard ji převádí do pravidel pro implementaci. Neoznačuje návrh klíčů nebo kontrol za ověřený běh ani pracovní data ve Fabricu za potvrzenou dodávku Bronze.

## 2. Tabulky, identifikátory a vazby

- Názvy tabulek a sloupců jsou malými písmeny s podtržítky, tabulky mají prefix `silver_`. Oddělené referenční číselníky používají `silver_ref_*`, vzniknou-li rozšířením katalogu. Zrnům odpovídají explicitní PK a FK; technický identifikátor kopie ani číslo řádku není business klíč.
- Neměnný zdrojový klíč zachováme, pokud je jednoznačný a smí se použít. Složený a odvozený klíč popíšeme v katalogu; opakovaný běh nad stejným vstupem musí dát stejný výsledek. Povinnost FK vychází z významu vazby, ne z toho, zda je zrovna dostupný zdroj.
- U vazeb N:M nejdřív stanovíme, na jakém zrnu se měří výsledek. Peníze, kontroly a jiné události se nesmějí násobit podle počtu připojených záznamů. Nejednoznačnou lokalizaci evidujeme odděleně; nulovou hodnotu, neznámou hodnotu a chybějící spojení evidujeme zvlášť.
- Zdrojové `_run_id` a identifikátor dávky nebo snímku zachováme v metadatech původu; vlastní ID Silver běhu je oddělené. Pokud řádek vznikne z více vstupů, evidence běhu umožní dohledat všechny použité dávky. Zdrojový čas načtení není čas business události.
- Pro technické sloupce verzování používáme `_valid_from`, `_valid_to`, `_is_current`; jsou jen u verzovaných nebo historických záznamů. Pro SCD2 platí interval `[od, do)`, nejvýše jedna aktuální verze a žádné překryvy pro stejný business klíč. Na chybějící verzi v neúplném vstupu nereagujeme ukončením platnosti. Bez doložených změn historii nedopočítáváme.
- Čas události převádíme na UTC jen při známé zóně. Lokální datum a lhůty vyhodnocujeme v `Europe/Prague`; neznámou zdrojovou zónu zachováme jako nejistotu. GTFS čas po 24:00 interpretujeme v rámci provozního dne, nikoli jako neplatnou hodnotu.
- Částky ukládáme jako desetinné hodnoty s doloženou měnou a pravidlem znaménka; nezapočítáváme automaticky neúspěšné pokusy. Původní stav zachováme pro dohledání mapování; neznámý stav se nemění na úspěch či zamítnutí.

## 3. Závazné změny revize 06

| Oblast | Pravidlo |
|---|---|
| GTFS organizátor a dopravce | `agency_id` z linky vede na organizátora `silver_gtfs_agency`. Skuteční dopravci jsou v `silver_gtfs_operator` z `route_sub_agencies`; business klíč je `sub_agency_id`, nepáruje se s `agency_id`. Operátora historizujeme podle SCD2, klíč jeho verze je `sub_agency_id + _valid_from`. `silver_gtfs_route_agency` je N:M s klíčem `route_id + sub_agency_id + _valid_from`; JOIN respektuje čas platnosti linky i dopravce. Samotná vazba linky nedokládá dopravce konkrétního spoje. |
| Uzly a stanoviště PID | `silver_pid_node` má jeden řádek na `node_id` (distinct `node`); pro název používáme nejčastější `uniqueName`, nerozhodnou shodu evidujeme. `silver_pid_stop` je podle `stops[].id`; `group_name`, `cis`, `district_code` a `municipality` jsou atributy. Skupina není entita. |
| Osoba a účet | `silver_person` obsahuje jen interně evidované osoby z `CESTUJICI`; `silver_app_user` všechny účty. `silver_map_app_user_person` obsahuje jen doložené jednoznačné dvojice. Nepárujeme podle samotného jména, telefonu nebo e-mailu a nevynucujeme vazbu. V Q04 chybějící důkaz znamená `NELZE_URČIT`. |
| Provozní data | `silver_trip_update_obs` ukládá samostatně predikce spoje na zastávce v jednom staženém souboru; `silver_departure_obs` výhradně predikce z odjezdových tabulí. Porovnání patří do běžného pohledu. Plán, predikce a doložený průjezd mají odlišný význam. |
| Snímky prodeje | Jeden výpočet používá jednu úplnou logickou dávku Azure SQL, nikoli řádky z několika úplných snímků dohromady. V Q17 je prodleva `CREATED_AT − SALE_TIMESTAMP`. Záporné hodnoty, neparsovatelné časy a neznámé stavy storna či vratky vyhodnotíme zvlášť. |

## 4. Načítání a ochrana údajů

1. Silver čte uložené Bronze nebo schválené referenční vstupy, nikoli interní zdroje, zrcadla či veřejná API napřímo. Rozsah dodávky Bronze dokládáme přímou komunikací s guildou. Snímek nebo dávku zvolíme podle úspěšného dokončení a úplnosti, ne podle samotného maxima času zápisu.
2. Notebook nebo pipeline přijímá identifikaci vstupu a režim transformace. Změny zapisuje podle zrna a klíče, nejprve ověří kvalitu. Opakování stejné dávky nesmí přidat duplicity ani novou historii. Selhání načtení nepublikuje neúplnou Silver verzi.
3. **Anonymizace osobních údajů:** Přímé identifikátory (jméno, e-mail, telefon, adresa, číslo dokladu, SPZ, IP) odstraníme nebo nahradíme už při prvním zápisu do Silver. V Bronze zůstávají jen s omezeným přístupem; surové hodnoty nepatří do GitHubu, logů ani sdílené karantény. Pro doložené klíče potřebné ke spojování používáme pseudonymizaci: SHA-256 se solí uloženou v Azure Key Vault, nikdy v kódu ani repozitáři. Stejný vstup dává stejný pseudonym, aby zůstaly zachované doložené vazby. Chybějící vazbu mezi interní evidencí a účtem nedopočítáváme. Údaje, které analytika nepotřebuje, vypouštíme; potřebné kvazi-identifikátory zobecňujeme (datum narození → rok či věkové pásmo, adresa → obec či region). Pseudonymizovaná data zůstávají osobními údaji.
4. Mapování na původní hodnoty vzniká jen tam, kde je to nutné, v samostatné chráněné tabulce mimo Silver. Přístup doplňujeme o CLS/RLS a klasifikaci v Microsoft Purview. Ve slovníku u dotčených sloupců uvádíme typ metody a zdrojový sloupec. Před publikací ověříme přístup role analytika přes všechny zpřístupněné cesty čtení, nikoli jen v SQL endpointu.
5. Nepřidáváme nový sběr, zrcadlo, plán ani nepovolený výpočet. Transformace držíme v nástrojích schválených pro předmět; pro vlastní notebook používáme Python bez Sparku. Dokumentační Milník 5 nevyžaduje spuštění kontrol z katalogu.

## 5. Kvalita a převzetí změny

| Kontrola | Podmínka a výsledek |
|---|---|
| Vstup celé dávky | Chybějící nebo neúplný povinný vstup zastaví publikaci; v logu je důvod a identifikátor dávky. |
| PK, typy, povinné FK | Chybějící PK, konflikt dvou řádků na stejném PK, neparsovatelný povinný údaj nebo chybějící povinný rodič jsou chyby. Po validaci a doložené deduplikaci evidujeme odděleně odmítnutí od platných záznamů. Kritické porušení kontraktu zastaví publikaci dotčené dávky. |
| Povolené výjimky | Nepovinná vazba, očekávaný neúspěšný pokus či doložená platná výjimka nejsou chyby. Nejasný stav, nejednoznačná vazba nebo záporná prodleva zůstávají viditelné jako příznak, pokud tabulkový kontrakt nevyžaduje odmítnutí. |
| Reprodukovatelnost | Opakování stejné dávky nezmění počet klíčů, výsledek ani historii. Kontrolujeme počty podle zrna a u peněz součty před a po JOIN. V logu je vstup, výstup, deduplikované a odmítnuté řádky, varování a stav; u agregací popíšeme očekávaný rozdíl zrna. |
| Dohledání a soukromí | Log a případná karanténa mají ID běhu, ID pravidla, počty a bezpečný odkaz pro oprávněnou roli. Bez surových osobních hodnot. |

### 5.1 Datové typy

U každého sloupce v implementovaném rozsahu uvedeme zdroj nebo odvození, cílový typ, povinnost a chování při chybě. PK a odpovídající FK mají stejný typ a normalizaci. Kódy a identifikátory s úvodními nulami nebo prefixy zůstávají text. U peněz stanovíme `DECIMAL(p,s)` podle zdroje, měnu a význam znaménka; chybějící částka není nula a vadný vstup nezaokrouhlujeme. Příznaky převádíme jen z doložených hodnot (např. `Y/N`); neznámý příznak není false. Obchodní datum zůstává datum; je-li čas veden zvlášť, spojíme ho s datem před převodem podle §2.

### 5.2 Číselníky

U kódů používaných pro význam, vazbu nebo výpočet evidujeme zdrojový kód, kanonický kód, definici a případný příznak pro metriku. Vycházíme z doloženého číselníku nebo schváleného mapování; četnost a název kódu samy nepotvrzují jeho význam. Mapování verzujeme, samostatné tabulky `silver_ref_*` přidáváme jen podle katalogu nebo jeho schváleného rozšíření. Nepřiřazený kód nesmí změnit metriku: zachováme stav „neznámý“ a varování, neodvozujeme úspěch ani zamítnutí. Prázdný kód rozlišujeme od vyplněného neznámého kódu. Např. stav „vyřízená reklamace“ není rozhodnutí „uznaná“.

### 5.3 Deduplikace podle zrna

1. V rámci zvolené dávky seskupíme podle PK z katalogu. U historie porovnáváme jen záznamy stejné verze, ne různé platné verze entity.
2. **Stejný PK a shodný významový obsah:** ponecháme jeden řádek a ostatní započítáme jako deduplikované; ingestní metadata nejsou změna obsahu.
3. **Stejný PK a odlišný obsah:** vítěze vybereme jen podle doloženého a zdokumentovaného zdrojového pravidla bez remízy. Jinak odmítneme celou konfliktní skupinu. Pořadí řádků, čas načtení ani plošný `DISTINCT` nejsou rozhodovací pravidlo.
4. **Různé PK:** neslučujeme jen kvůli shodnému rodiči, času či částce. Dvě platby stejné částky mohou být dva různé pokusy. Opakování stejné dávky nesmí přidat řádky ani verze.

### 5.4 Karanténa a varování

| Nález | Co uděláme |
|---|---|
| Chybí nebo je neplatný PK, nevyřešený konflikt PK, vadný povinný typ nebo nedoložený povinný FK | `ERROR`: řádek do karantény. Kritické porušení kontraktu zastaví publikaci dotčené dávky. |
| Nepovinný odkaz je prázdný | Platné NULL, ne chyba. |
| Nepovinný odkaz je vyplněný, ale jeho rodič chybí; nepovinnou hodnotu nelze převést; kód nemá přiřazený význam | `WARN`: pokud řádek zůstane použitelný, ponecháme ho s NULL nebo příznakem nejistoty. |
| Chybí povinný vstup nebo selže ochrana údajů | `FAILED`: nepublikujeme neúplný výstup a ponecháme poslední ověřenou verzi. |

Karanténa je oddělená od analytického výstupu; může být společná nebo po tabulkách. Minimum: ID běhu a dávky, tabulka, ID pravidla, závažnost a počet dotčených řádků. Detail jen přes bezpečný odkaz pro oprávněnou roli. Neukládáme surový řádek, volný text, tajemství ani identifikátory osob včetně pseudonymů. Varování počítáme zvlášť. U transformace 1:1 doložíme `vstup = výstup + deduplikované + odmítnuté`; řádek s více chybami počítáme jednou. Ověření může být dotaz, řízený běh nebo automatizovaná kontrola; nepředepisujeme testovací framework.

Každá položka katalogu má konkrétní kontrolu navíc. V PR uvádíme dotčené tabulky a otázky, změnu zrna nebo klíče, vstupní dávku, způsob ověření, dopad na osobní údaje a postup návratu při chybě. Návrh pravidla a výsledek testu značíme odděleně. Změnu schvaluje druhý člen týmu před sloučením.

## 6. Jak model odpovídá na Q01–Q17

Názvy v této tabulce jsou bez prefixu `silver_`. Jde o cesty v modelu, nikoli o tvrzení, že všechny zdroje a ukazatele jsou k dispozici.

| Otázka | Hlavní tabulky nebo cesta | Co nelze dovodit bez dalšího důkazu |
|---|---|---|
| Q01 | inspection_case → receivable; payment a refund agregovat zvlášť; map_stop_internal_to_gtfs → stop_district, stop_tariff_zone, gtfs_route | Nejednoznačné místo nebo pásmo nerozmnoží částku; výnos vykázat v měsíci kontroly. |
| Q02 | person, inspection_case → receivable → payment, collection_action, penalty_claim, refund | Úspěšnost a čas úplné úhrady vyžadují pravidla pro stavy a součet úspěšných plateb; nepředpokládat jednu platbu. |
| Q03 | inspection_case → penalty_claim; refund → payment podle doložené vazby; customer_submission | Důvod vratky, přímá vazba na reklamaci a čas vyřízení jen v doložených polích. |
| Q04 | inspection_case → person → map_app_user_person → app_user → ticket_sale / app_event; penalty_claim | Chybí-li doložený pár nebo údaj o platnosti dokladu v čase kontroly: NELZE_URČIT. |
| Q05 | app_user, app_session, app_event, app_store_review; map_app_user_person → inspection_case, penalty_claim | Hodnocení a pokuty nespojovat s jednotlivými událostmi bez doložené vazby. |
| Q06 | app_user → app_session, app_event a ticket_sale; app_event → app_campaign, je-li vazba doložená | Nákup po kampani není důkaz příčiny; definovat aktivity, kohortu a atribuční okno. |
| Q07 | inspection_case, customer_submission, ticket_sale → map_stop_internal_to_gtfs / gtfs_stop → stop_district, stop_tariff_zone; gtfs_trip, gtfs_stop_time, calendar_day | Porovnávat jen doložené místo a čas; nepozorované kontroly neodhadovat z nuly. |
| Q08 | inspector → inspection_case → penalty_claim; gtfs_route | Kontrola mimo oprávnění vyžaduje známý interval; neznámá platnost není porušení. |
| Q09 | ticket_sale → calendar_day, public_holiday a weather_hourly | Spojovat na stejné lokální datum a odpovídající hodinu; prodej počítat jednou. |
| Q10 | ticket_sale, inspection_case, person, customer_submission → calendar_day, public_holiday, csu_indicator; gtfs_stop_time | Noc a GTFS čas po 24:00 vyhodnocovat v příslušném kalendářním či provozním dni; ČSÚ je kontext Prahy. |
| Q11 | inspection_case, customer_submission, weather_hourly → service_event, event_route, event_stop | Místo zobrazení není dotčená zastávka; souběh s konfliktem není důkaz příčiny. |
| Q12 | customer_submission, inspection_case → vehicle_position_obs a service_event; pid_stop, gtfs_route | Trip Updates a departure_obs jsou predikce; použít je pouze jako oddělené srovnání. |
| Q13 | vehicle_position_obs, trip_update_obs, departure_obs → gtfs_route, gtfs_stop, pid_node; weather_hourly, service_event, public_holiday | Neslučovat pozorování s predikcemi; agregovat podle doloženého uzlu a zachovat časové pokrytí sběru. |
| Q14 | vehicle_position_obs → gtfs_route → gtfs_route_agency → gtfs_operator; service_event, inspection_case, customer_submission, penalty_claim | Pro více dopravců na lince potřebujeme skutečného dopravce spoje, ne výběr jednoho ze seznamu. |
| Q15 | gtfs_trip, gtfs_stop_time, gtfs_calendar_day → service_event, vehicle_position_obs; app_event, ticket_sale | Potřebujeme srovnatelné snímky a potvrzený význam vyhledávací události. |
| Q16 | ticket_sale → stop_district, gtfs_stop, gtfs_trip, gtfs_stop_time, gtfs_calendar_day; city_district, csu_indicator | Počet spojů je nabídka, nikoli počet míst; skutečná kapacita potřebuje doložená data o vozidlech a nasazení. |
| Q17 | ticket_sale → sales_device | Zařízení, stav storna a vratky počítat jen tam, kde je zdrojové pole doložené; prodlevu oddělit od času ingestu. |

## 7. Předání a implementační závislosti

1. Katalog vymezuje společné minimum 22 **core** tabulek a 25 **optional** tabulek; model zůstává společný v plném rozsahu.
2. Dopravce i vazba linka–dopravce mají vlastní historii. Změna atributů dopravce sama neukončuje vazbu k lince; při časovém JOIN vybíráme verzi dopravce platnou k posuzovanému času. Nedoložené páry účet–osoba nevytváříme; v dotčené části Q04 zůstává výsledek `NELZE_URČIT`.
3. Katalog připojit k README a sjednotit příští export diagramu s revizí 06. Tento soubor sám nemění GitHub, Fabric ani stav odevzdání.

## Příloha A. Silver table catalog

**Rozsah implementace.** Core zahrnuje 9 tabulek interní agendy, 5 tabulek prodeje a aplikace, 7 referenčních tabulek PID/GTFS a společný kalendář. Optional jsou detailní, podmíněné a doménově specifické tabulky. Označení core neznamená, že je vstup již dodán nebo ověřen. Otazník v původním klíči byl nahrazen výslovným „ke kontrole“.

| Tabulka Silver | Scope | Zrno jednoho řádku | Zdroj nebo původ | Klíč | Kontrola kvality |
|---|---|---|---|---|---|
| `silver_inspection_case` | core | Případ přepravní kontroly | bronze_prepravni_kontrola | case_id | neduplikovat kontrolu po napojení pohledávek. |
| `silver_inspector` | core | Revizor s evidovaným oprávněním | bronze_revizor | inspector_id | vyžadovat klíč a nepřenášet přímé identifikátory. |
| `silver_person` | core | Pseudonymizovaná osoba pouze z interní evidence | bronze_cestujici | person_pk | stabilní pseudonym pouze z interní evidence CESTUJICI. |
| `silver_receivable` | core | Jedna pohledávka | bronze_pohledavka | receivable_id | kontrolovat odkaz na kontrolu a neznásobit finanční částky po JOIN. |
| `silver_payment` | core | Platba nebo pokus o platbu | bronze_platba | payment_id | neúspěšný pokus zachovat, ale nepočítat do uhrazených částek. |
| `silver_collection_action` | core | Krok vymáhání | bronze_collection_vymahani | action_id | každý krok musí mít existující pohledávku. |
| `silver_penalty_claim` | core | Podaná reklamace přirážky | bronze_claim_reklamace_pokuty | claim_id | neznámý stav nepočítat jako schválení ani zamítnutí. |
| `silver_refund` | core | Záznam pokusu o vrácení peněz | bronze_refund | refund_id | započítat jen dokončené záznamy, nepovinnou vazbu nevymýšlet. |
| `silver_customer_submission` | core | Podnět cestujícího | bronze_podnet_cestujiciho | submission_id | do analytického výstupu ani logu nedávat původní volný text ani přímé identifikátory. |
| `silver_receivable_status_history` | optional | Doložená verze stavu dluhu | bronze_pohledavka: datované změny? | receivable_id + _valid_from | nepřekrývající se intervaly jedné pohledávky, změna musí být doložená. |
| `silver_penalty_claim_status_history` | optional | Doložená verze stavu reklamace | bronze_claim_reklamace_pokuty: změny? | claim_id + _valid_from | nepřekrývající se intervaly jedné reklamace, nepoužívat odhadnuté datum. |
| `silver_ticket_sale` | core | Jedna koupě jízdenky v jednom kanálu | bronze_ticket_sale ← Azure SQL TICKET_SALE | sale_id | jedinečnost prodeje v úplné dávce, neparsovatelné časy a záporné prodlevy vykázat zvlášť. |
| `silver_sales_device` | optional | Jedno prodejní zařízení | odvozeno: bronze_ticket_sale | device_id (ke kontrole ve zdroji) | použít pouze doložené ID, neodvozovat totožnost podle názvu. |
| `silver_app_user` | core | Jeden účet aplikace včetně nespárovaných | bronze_app_user | app_user_id | ponechat i nespárované účty; ověřit jedinečnost klíče. |
| `silver_map_app_user_person` | optional | Jedna doložená dvojice účet–osoba | Doložený společný klíč či schválené mapování; pravidlo párování otevřené | app_user_id (jen po potvrzení jednoznačnosti páru) | kontrolovat existenci obou klíčů, nejednoznačné páry nevytvářet; Q04 zůstává NELZE_URČIT. |
| `silver_app_session` | core | Jedna relace v aplikaci | bronze_app_session | session_id | je-li doložen začátek i konec, konec nesmí předcházet začátku. |
| `silver_app_event` | core | Událost v aplikaci | bronze_app_event | event_id | odlišit opakovanou platnou událost od duplicity stejného klíče. |
| `silver_app_campaign` | core | Jedna kampaň nebo notifikace | bronze_app_campaign | campaign_id | začátek musí předcházet konci, jsou-li oba časy dostupné. |
| `silver_app_store_review` | optional | Jedna recenze v obchodě | bronze_app_store_review | review_id (ke kontrole ve zdroji) | ověřit rozsah hodnocení podle zdroje, nevkládat text do sdíleného logu. |
| `silver_pid_node` | core | Jeden uzel ASW, po deduplikaci node | pid.stops / stopGroups[] | node_id | po DISTINCT musí být node_id jedinečné, nejčastější uniqueName je kandidát názvu. |
| `silver_pid_platform` | optional | Doložené fyzické stanoviště | odvozeno z doložených variant pid.stops | physical_platform_id | nevytvářet vazbu pouze přes název. |
| `silver_pid_stop` | core | Jedno stanoviště podle stops[].id; skupina je atribut | pid.stops / stopGroups[].stops[] | pid_stop_id (zdroj: stops[].id) | jedinečné stops[].id, existující node_id; název skupiny ani CIS nejsou klíč. |
| `silver_gtfs_stop` | core | GTFS zastávka v jednom snímku | GTFS stops | snapshot_date + stop_id | jedinečnost ID v rámci snímku, ne napříč snímky. |
| `silver_pid_stop_gtfs` | optional | Vazba varianty a GTFS ve snímku | pid.stops / gtfsIds[] + GTFS stops | pid_stop_id + snapshot_date + gtfs_stop_id | kontrolovat obě strany ve správných verzích, neduplikovat metriku přes kandidáty. |
| `silver_map_stop_internal_to_gtfs` | optional | Jeden kandidát pro interní lokaci | kontroly: název + linka; prodej neověřen | mapping_id | nejednoznačnou shodu nezapočítávat jako ověřenou. |
| `silver_city_district` | optional | Jedna městská část Prahy | praha.mestske_casti / GeoJSON | district_code | ověřit jedinečný kód a platnou geometrii, je-li ukládána. |
| `silver_stop_district` | optional | Přiřazení zastávky k městské části | bod zastávky v polygonu | snapshot_date + stop_id | ověřit oba klíče a neduplikovat více možných přiřazení. |
| `silver_stop_tariff_zone` | optional | Jedno pásmo zastávky ve snímku | GTFS stops / pid.stops: pole ověřit | snapshot_date + stop_id + zone_code | více různých pásem je povoleno, duplicitní vazba nikoli. |
| `silver_gtfs_route` | core | Doložená verze linky | GTFS routes | route_id + _valid_from | agency_id odkazuje na organizátora; kontrolovat platnost verze. |
| `silver_gtfs_agency` | core | Verze organizátora systému PID | bronze_pid_gtfs_agency | agency_id + _valid_from | kontrolovat klíč verze, nepovažovat jej za číselník dopravců. |
| `silver_gtfs_route_agency` | core | Časová vazba linky a skutečného dopravce N:M | bronze_pid_gtfs_route_sub_agencies | route_id + sub_agency_id + _valid_from | ověřit časově platnou linku a operátora, sub_agency_id nekontrolovat proti agency_id. |
| `silver_gtfs_trip` | optional | Spoj v jednom snímku | GTFS trips: dostupnost neověřena | snapshot_date + trip_id | ověřit linku ve stejném snímku. |
| `silver_gtfs_stop_time` | optional | Zastavení spoje v jednom snímku | GTFS stop_times: dostupnost neověřena | snapshot_date + trip_id + stop_sequence | ověřit spoj a zastávku ve stejném snímku; GTFS čas nad 24:00 není chyba. |
| `silver_gtfs_calendar_day` | optional | Platnost služby pro datum a snímek | GTFS calendar / calendar_dates? | snapshot_date + service_id + service_date | jeden výsledek pro službu, den a snímek po použití výjimek. |
| `silver_vehicle_position_obs` | optional | Pozorování vozidla v čase | Golemio / GTFS Realtime | vehicle_id + observed_at (ke kontrole po profilování) | ověřit rozsah souřadnic; jiná pozorování téhož vozidla nejsou duplicity. |
| `silver_departure_obs` | optional | Jedna predikce z odjezdové tabule v okamžiku sběru | Golemio departureboards | trip_id + service_date + stop_sequence + observed_at (ke kontrole po profilování) | zachovat čas pořízení, predikci neoznačovat za průjezd. |
| `silver_service_event` | optional | Jedno zdrojové hlášení | PID RSS / Golemio infotexts | source_code + event_id | neslučovat dvě zdrojová hlášení bez doložené identity. |
| `silver_event_route` | optional | Označení dotčené linky u hlášení | PID RSS; mapování linky ověřit | source_code + event_id + route_short_name_raw | kontrolovat existenci hlášení a doloženou vazbu na linku. |
| `silver_event_stop` | optional | Doložená role zastávky u hlášení | jen doložený podklad; jinak bez vazby | source_code + event_id + stop_id + stop_role (stop_id ve zdrojovém prostoru) | rozlišovat dotčenou zastávku a místo pouhého zobrazení. |
| `silver_event_text_history` | optional | Zaznamenaná verze textu hlášení | denní uložené odpovědi hlášení | source_code + event_id + _valid_from | zapsat pouze doloženou změnu, kontrolovat intervaly. |
| `silver_metric_stream_completeness` | optional | Úplnost zdroje v jednom dni | logy běhů Bronze | stream_code + date_local | oddělit selhání, prázdnou odpověď a neplánovaný běh. |
| `silver_calendar_day` | core | Jeden místní kalendářní den | Generováno v Silver; časová zóna Europe/Prague | calendar_date | jedno lokální datum na řádek, ověřit víkendový příznak. |
| `silver_public_holiday` | optional | Státní svátek ČR po dnech | nager.holidays | holiday_date | ověřit zemi a datum, nepovažovat různé události téhož dne za duplicitu. |
| `silver_weather_hourly` | optional | Hodina pozorování za Prahu | openmeteo.archive / forecast | observed_hour_utc | ověřit jednu hodnotu pro místo a hodinu, deduplikovat překryvy a ověřit zónu. |
| `silver_csu_indicator` | optional | Ukazatel, území, období a kategorie | csu.porkr01 / cru02m: Praha celek | dataset_code + indicator_code + territory_code + period_start + category_code | ověřit jednotku, období a území, nezaměňovat celou Prahu za městské části. |
| `silver_gtfs_operator` | core | Verze skutečného dopravce | bronze_pid_gtfs_route_sub_agencies (distinct dopravci) | sub_agency_id + _valid_from | jeden doložený název pro sub_agency_id v časovém řezu. |
| `silver_trip_update_obs` | optional | Jedna predikce spoje na zastávce v jednom staženém souboru | golemio.gtfsrt_trip_updates | trip_id + start_date + stop_sequence + _observed_at | úplný složený klíč a čas snapshotu, predikci nepovažovat za průjezd. |

Klíče označené „ke kontrole“ před zápisem profilovat nad povolenými uloženými vstupy; jejich hodnoty zde nepovažujeme za potvrzené.

## Příloha B. Šablona změny pro PR

```markdown
## Co se mění
Tabulky / otázky:
Zrno, PK, povinné a nepovinné FK:
Vstupní Bronze dávka a metadatový původ:
Core / optional a dopad na ostatní týmy:

## Jak změnu ověřit
DQ pravidla a očekávaný výsledek:
Skutečný výsledek nebo „zatím nespouštěno“:
Opakovaný běh a kontrola počtů / součtů:
Osobní údaje, log a přístup:
Postup pro návrat při chybě:
```

## Příloha C. Šablona nové tabulky

```markdown
Název / scope / vlastník:
Business význam a otázky:
Zrno jednoho řádku:
Zdroj, dávka a mapování sloupců (typ, null, význam):
Business klíč / PK / FK a kardinality:
Obnova dávky, časová zóna a historizace:
Klasifikace, přístup, pseudonymizace:
DQ: pravidlo, závažnost, akce při nálezu, metrika:
```

