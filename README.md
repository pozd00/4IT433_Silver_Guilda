# Standard Silver vrstvy – rozhodnutí Silver guildy

## Datový model

- Silver bude integrovaný relační model ve 3NF.
- Každá entita bude mít vlastní tabulku s ověřeným klíčem.
- Atributy budou záviset pouze na klíči.
- Číselníky budou uložené v samostatných tabulkách.

## Pojmenování

- Tabulky budou mít prefix `silver_`.
- Názvy budou malými písmeny a slova oddělená podtržítkem.

## Entity

- Interní agenda bude rozdělená podle entit, například na cestující, revizory, kontroly, pohledávky a platby.
- GTFS bude zahrnovat linky, dopravce, vazby linka–dopravce, zastávky, spoje a časy zastavení.
- Osobní údaje se v Silver pseudonymizují.

## Historie změn

- Linky a vazby linka–dopravce se historizují metodou SCD2 podle denních snímků.
- Stavy interních entit, například pohledávek a reklamací, se historizují metodou SCD2 porovnáním denních snímků z Bronze.
- U událostí se historizují změny textu.

## Časová pozorování

- **Polohy:** jeden řádek představuje vozidlo nebo spoj v konkrétním čase pozorování. Stejné vozidlo v jiném čase není duplicita.
- **Odjezdy:** granularita je spoj, provozní datum a pořadí zastávky. Plánovaný a skutečný odjezd se evidují odděleně.
- **Průjezdy:** jeden řádek na spoj a zastávku; opakované snímky nesmějí vytvářet duplicity. Predikovaný odjezd se nepovažuje za skutečný průjezd.
- **Události:** eviduje se začátek, konec, typ a dotčené linky a zastávky.

## Vazby mezi zdroji

- Zdroje se propojují pouze pomocí ověřených klíčů a mapovacích tabulek.
- Interní zastávky se mapují na GTFS; evidují se i nejednoznačné a nenalezené případy.

## Kvalita

- Tabulky mají správné datové typy, deduplikaci, sjednocené číselníky a časové zóny.
- Vadné záznamy se podle pravidel DQ ukládají do karantény.
- Vede se lineage od zdroje do Silver a metrika úplnosti sběru za den.

## Ověření modelu

- Na modelu se připraví ukázka, jak zodpovědět otázky DPP č. 5 a 11 pomocí čitelného SQL dotazu.

# Business požadavky a tabulky pro Silver

## Zdroj požadavků
- Podklady jsou dvě sady návrhů business otázek, celkem 20 otázek.
- Z nich vznikl jednotný seznam tabulek, které Silver potřebuje.
- Všechny názvy níže jsou sjednocené a mají prefix silver_.

## Interní agenda (Fabric SQL)
- silver_person (osobní údaje odděleně a pseudonymizované), silver_inspector, silver_inspection_case
- silver_receivable, silver_payment, silver_collection_action
- silver_penalty_claim, silver_refund, silver_customer_submission
- Historie stavů pohledávek, reklamací, vymáhání a vratek se vede metodou SCD2.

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
- silver_csu_indicator (obyvatelé a návštěvnost z ČSÚ)
- silver_pid_annual_stats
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
- receivable_net_outcome: čistý výnos na kontrolu (inkaso minus vratky a nevymahatelné).

## Sjednocení názvů
- cestujici / silver_passenger → silver_person
- collection_vymahani / silver_collection_step → silver_collection_action
- claim_reklamace_pokuty / silver_claim → silver_penalty_claim
- podnet_cestujiciho / silver_passenger_feedback → silver_customer_submission
- pid_disruption / silver_incident → silver_service_event
- silver_stop_mapping → silver_map_stop_internal_to_gtfs

## Vazby, které je nutné ověřit
- Kontrola a prodej → zastávka, linka a GTFS (lokace, mapování zastávek).
- Osoba ↔ uživatel aplikace: spojení přes stejný pseudonym, ne přes surový e-mail nebo telefon.
- Řetězec kontrola → pohledávka → platba nebo vymáhání a reklamace → vratka.
- Identifikátory route_id, trip_id a stop_id mezi Golemio a GTFS.
- Zastávka → městská část a pásmo; kódy městských částí vůči ČSÚ.
- Platnost revizora v době kontroly.

## Rizika a otevřené body
- Interní data a sběr z Golemio a RSS se mohou časově nepřekrývat; je třeba ověřit období dat ve Fabric SQL.
- Sběr běží jednou denně, proto jsou data o zpoždění snímky, ne úplná historie.
- Historie GTFS začíná až od našeho sběru.
- Mapování zastávek je kritická cesta, začíná se jím hned.
- Chybí definice od business: čistý výnos, nevymahatelná pohledávka, recidivista, časová okna u aplikace a kampaní.
- Objemné tabulky (gtfs_stop_time, app_event) se ukládají po změnách a ladí se nejdřív na vzorku.

## Pořadí implementace
- Vlna 1: interní agenda, ticket_sale, číselníky, GTFS, kalendář a počasí, mapování zastávek.
- Vlna 2: aplikace, průběžný sběr, městské části, ČSÚ a roční statistiky.
- Vlna 3: odvozené pohledy, dotazy pro otázky DPP, DQ report, slovník a kontrakty.
