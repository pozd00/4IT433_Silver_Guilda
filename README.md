# Standard Silver vrstvy – rozhodnutí Silver guildy

## Datový model

- Silver bude integrovaný relační model ve 3NF.
- Každá entita bude mít vlastní tabulku s ověřeným klíčem.
- Atributy budou záviset pouze na klíči.
- Číselníky budou uložené v samostatných tabulkách.

## Vstup z Bronze

Podle standardu Bronze v1.1 z 1. 12. 2026 přebírá Silver databázové tabulky `bronze_*` se zdrojovými sloupci a metadaty `_source`, `_ingested_at` (UTC) a `_run_id`. Fabric SQL poskytuje jednu ověřenou kopii devíti tabulek. Azure SQL poskytuje prodeje v `bronze_ticket_sale` a pět tabulek aplikace. Po plném načtení se přírůstky připisují. Aktualizaci stejného prodeje musí Silver rozpoznat podle ověřeného klíče a verze.

U API a otevřených dat je vstupem původní soubor v `Files/bronze/<zdroj>/<název>/dt=RRRR-MM-DD/`. Rozbalená tabulka je volitelná. Datum složky označuje pražský den sběru. Pro audit souboru se zachová vazba na cestu, zdroj a běh. Denní úplnost se vyhodnotí vůči očekávanému sběru včetně dnů bez běhu. Opakované pokusy se stejným výsledným stažením se nezapočtou vícekrát. Názvy `ops_ingest_log` a `ops_ingest_config` ještě podléhají dohodě guild.

## Pojmenování

- Tabulky budou mít prefix `silver_`.
- Názvy budou malými písmeny a slova oddělená podtržítkem.

## Entity

- Interní agenda bude rozdělená podle entit, například na cestující, revizory, kontroly, pohledávky a platby.
- GTFS bude zahrnovat linky, dopravce, vazby linka–dopravce, zastávky, spoje a časy zastavení.
- Osobní údaje se v Silver pseudonymizují.

## Historie změn

- Linky a vazby linka–dopravce se historizují metodou SCD2 podle denních snímků.
- Fabric SQL poskytuje jedinou úplnou kopii. Historii stavů lze sestavit pouze z doložených změn s datem ve zdrojových řádcích. Jinak Silver uchová stav zjištěný při načtení.
- U událostí se historizují změny textu.

## Časová pozorování

- **Polohy:** jeden řádek představuje vozidlo nebo spoj v konkrétním čase pozorování. Stejné vozidlo v jiném čase není duplicita.
- **Odjezdy:** granularita je spoj, provozní datum a pořadí zastávky. Plánovaný a skutečný odjezd se evidují odděleně.
- **Průjezdy:** jeden řádek na spoj a zastávku; opakované snímky nesmějí vytvářet duplicity. Predikovaný odjezd se nepovažuje za skutečný průjezd.
- **Události:** eviduje se začátek, konec, typ a dotčené linky a zastávky. Zastávku zobrazení hlášení evidovat odděleně, pokud dopad na ni není doložen.

## Vazby mezi zdroji

- Zdroje se propojují pouze pomocí ověřených klíčů a mapovacích tabulek.
- Interní zastávky se mapují na GTFS; evidují se i nejednoznačné a nenalezené případy.

## Kvalita

- Tabulky mají správné datové typy, deduplikaci, sjednocené číselníky a časové zóny.
- Vadné záznamy se podle pravidel DQ ukládají do karantény.
- Vede se lineage od zdroje do Silver a metrika úplnosti sběru za den.

## Pravidla z prezentace DPP

**Čistý výnos.** Součet přijatých plateb minus dokončené vratky po uznaných reklamacích. Selhané vratky se vynechají. Výnos se přiřadí k měsíci kontroly.

**Výtěžnost.** Čistý výnos dělený součtem předepsaných přirážek všech pohledávek ve stejné skupině. Při nulovém jmenovateli se podíl nevyčíslí.

**Nevymahatelná pohledávka.** Vymáhání skončilo konečným krokem a pohledávka nebyla plně uhrazena. Vykazuje se jen neuhrazený zůstatek. Zrušené pohledávky po uznané reklamaci se vyloučí.

**Recidivista.** Identifikovaná osoba s alespoň dvěma různými kontrolami bez platné jízdenky během 12 po sobě jdoucích měsíců. Počítají se zaplacené i nezaplacené případy, vyloučí se kontroly s uznanou reklamací. Neprokázaná totožnost se vykáže zvlášť. Při kratším pokrytí se použije celé dostupné období a jeho délka se uvede v README.

**Doba úhrady.** Počet dní od kontroly do plné úhrady pohledávky. U dílčích plateb rozhoduje datum dosažení celé dlužné částky se zohledněním uznané slevy.

**Aktivní uživatel.** Uživatel s alespoň jednou relací aplikace v posledních 30 dnech k datu vyhodnocení.

## Ověření modelu

- Na modelu se připraví ukázka, jak zodpovědět otázky DPP č. 5 a 11 pomocí čitelného SQL dotazu.

# Business požadavky a tabulky pro Silver

## Zdroj požadavků
- Podklady jsou dvě sady návrhů business otázek, celkem 20 otázek.
- Následuje návrh tabulek. U podmíněných výstupů se nejprve ověří dostupnost zdroje a potřebných vazeb.
- Všechny názvy níže jsou sjednocené a mají prefix silver_.

## Interní agenda (Fabric SQL)
- silver_person (osobní údaje odděleně a pseudonymizované), silver_inspector, silver_inspection_case
- silver_receivable, silver_payment, silver_collection_action
- silver_penalty_claim, silver_refund, silver_customer_submission
- Fabric SQL poskytuje jedinou úplnou kopii. Historii stavů lze sestavit pouze z doložených změn s datem ve zdrojových řádcích. Jinak Silver uchová stav zjištěný při načtení.

## Prodej a mobilní aplikace (Azure SQL)
- silver_ticket_sale
- silver_app_user, silver_app_session, silver_app_event, silver_app_campaign
- silver_app_store_review (žádný návrh ji nevyužívá, ale podle zadání se zpracovává)

## GTFS a seznam zastávek PID
- silver_gtfs_route (SCD2), silver_gtfs_agency, silver_gtfs_route_agency (SCD2)
- silver_gtfs_stop, silver_gtfs_trip, silver_gtfs_stop_time, silver_gtfs_calendar
- silver_pid_stop (uzly, tarifní pásma, souřadnice)
- Časy nad 24:00:00 se ukládají jako sekundy od začátku provozního dne.

## Otevřená data a API
- silver_city_district (hranice městských částí)
- silver_csu_indicator (obyvatelé a návštěvnost z ČSÚ na úrovni kraje)
- silver_pid_annual_stats (čeká na identifikaci zdroje, Bronze jej zatím nedodává)
- silver_weather_hourly, silver_public_holiday, silver_calendar_day

## Průběžný sběr (Golemio, RSS)
- silver_vehicle_position_obs, silver_stop_passage, silver_departure_obs
- silver_service_event, silver_event_route, silver_event_stop, silver_event_text_history (SCD2 pro text)
- silver_metric_stream_completeness

## Propojení a číselníky
- silver_map_stop_internal_to_gtfs: metoda, jistota a stav ověření; nenamapované záznamy jdou do karantény.
- silver_stop_district: přiřazení zastávky k městské části a pásmu.
- silver_ref_sales_channel, silver_ref_tariff, silver_ref_transport_mode
- Ostatní číselníky silver_ref_*: stavy, důvody, platební metody, typy událostí aplikace.
- silver_sales_device pouze tehdy, pokud zdroj obsahuje zařízení.

## Odvozené objekty nad Silver (pohledy nebo MLV)
- inspection_app_context: co měl cestující v aplikaci v době kontroly.
- receivable_net_outcome: čistý výnos na kontrolu (přijaté platby minus dokončené vratky, přiřazení k měsíci kontroly).

## Sjednocení názvů
- cestujici / silver_passenger → silver_person
- collection_vymahani / silver_collection_step → silver_collection_action
- claim_reklamace_pokuty / silver_claim → silver_penalty_claim
- podnet_cestujiciho / silver_passenger_feedback → silver_customer_submission
- pid_disruption / silver_incident → silver_service_event
- silver_stop_mapping → silver_map_stop_internal_to_gtfs

## Vazby, které je nutné ověřit
- Kontrola a prodej → zastávka, linka a GTFS (lokace, mapování zastávek).
- Osoba ↔ uživatel aplikace: nejprve doložit společný zdrojový klíč nebo ověřené mapování, potom spojovat přes pseudonym, ne přes surový e-mail nebo telefon.
- Řetězec kontrola → pohledávka → platba nebo vymáhání a reklamace → vratka.
- Identifikátory route_id, trip_id a stop_id mezi Golemio a GTFS.
- Zastávka → městská část a pásmo. Data ČSÚ lze propojit na úrovni kraje.
- Platnost revizora v době kontroly.

## Rizika a otevřené body
- Interní data a sběr z Golemio a RSS se mohou časově nepřekrývat; je třeba ověřit období dat ve Fabric SQL.
- Sběr běží jednou denně, proto jsou data o zpoždění snímky, ne úplná historie.
- Historie GTFS začíná až od našeho sběru.
- Mapování zastávek je kritická cesta, začíná se jím hned.
- Potvrdit délku okna pro nákup po kontrole, atribuci kampaní a prahy pro slepá místa. U definic z prezentace ověřit zdrojová pole, klíče a stavy.
- Objemné tabulky (gtfs_stop_time, app_event) se ukládají po změnách a ladí se nejdřív na vzorku.

## Pořadí implementace
- Vlna 1: interní agenda, ticket_sale, číselníky, GTFS, kalendář a počasí, mapování zastávek.
- Vlna 2: aplikace, zpracování již sbíraných provozních dat, městské části a ČSÚ; roční statistiky až po zajištění zdroje.
- Vlna 3: odvozené pohledy, dotazy pro otázky DPP, DQ report, slovník a kontrakty.


Zdroje pravidel: *Co data znamenají pro dopravní podnik*, snímky 9–12 a 14–16; *Standard pro bronze* a *Přehled zdrojů*, verze 1.1. Podrobnosti jsou v [modelu a otázkách](business-questions-and-data-model-navrh.md).
