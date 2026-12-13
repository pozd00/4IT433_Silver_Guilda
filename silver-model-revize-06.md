# Datový model Silver – revize 06

Změny proti diagramu [silver-jednotny-model.pdf](silver-jednotny-model.pdf) (revize 05). Kde se tento dokument a PDF liší, platí tento dokument.

Výchozí stav: `silver-jednotny-model.pdf`, revize 05 (6. 12. 2026) v repu pozd00/4IT433_Silver_Guilda.
Rozsah: připomínky squadů z implementace v kanálu Odpoledni_Silver (Jan Hořejší, 10. a 13. 12. 2026).
Ověřeno na veřejných datech PID ze 13. 12. 2026 (`PID_GTFS.zip`, `stops.json` z data.pid.cz).

## Přehled: připomínka → změna v modelu

| # | Připomínka | Změna v modelu |
|---|---|---|
| 1 | Bude se model ještě redukovat, podle které verze pokračovat? | Žádná. Platí revize 06 (= 05 + změny níže). Plošně redukovat nebudeme, povinný základ označí table catalog (core / optional). |
| 2 | Agency má 1 záznam, 41 dopravců je v `route_sub_agencies`. Doplnit `silver_gtfs_operator` a upravit vazbu `silver_gtfs_route_agency`. | + `silver_gtfs_operator`; `silver_gtfs_route_agency` odkazuje na operátora místo na agency; upravit popis `silver_gtfs_agency`. |
| 3 | Jaký klíč pro skupiny zastávek PID, když node ani cis nejsou unikátní? | `silver_pid_node`: zrno = jeden uzel, PK `node_id` (odstranit „?“). Skupina ze `stops.json` není samostatný řádek, její název a CIS jdou do `silver_pid_stop`. Žádná nová tabulka. |
| 4 | Má `silver_person` zahrnovat uživatele aplikace bez záznamu v interní evidenci? | Žádná. Model to už odděluje: `silver_person` = `bronze_cestujici`, účty jsou v `silver_app_user`, páry v `silver_map_app_user_person`. |
| 5 | Trip Updates do samostatné tabulky, nebo do `silver_departure_obs`? | + `silver_trip_update_obs`. `silver_departure_obs` zůstává jen pro odjezdové tabule. |

Počet tabulek: 45 + 2 = **47**.

## Bod 2: dopravci

**Data (GTFS 13. 12.):** `agency.txt` má 1 řádek (`agency_id` 99, Pražská integrovaná doprava) a odkazuje na něj `routes.agency_id`. `route_sub_agencies.txt` má 922 řádků a 41 dopravců. `sub_agency_id` ↔ `sub_agency_name` je 1 : 1. `route_id + sub_agency_id` je unikátní a 53 linek má víc dopravců (N:M). `sub_agency_id` je samostatný číselník, na `agency_id` se napojovat nemá. Proto 905 z 928 řádků „nemělo vazbu“.

| Tabulka | Revize 05 | Revize 06 |
|---|---|---|
| `silver_gtfs_agency` | „Dopravce, případně ve verzi“, PK `agency_id + valid_from?` | „Organizátor systému PID (dnes 1 řádek)“, PK `agency_id` + `_valid_from`. Zdroj `bronze_pid_gtfs_agency`. |
| `silver_gtfs_operator` | – | **Nová.** „Skutečný dopravce, který provozuje spoje linek“, PK `sub_agency_id` + `_valid_from`, atribut `sub_agency_name`. Zdroj: distinct dopravci z `bronze_pid_gtfs_route_sub_agencies`. |
| `silver_gtfs_route_agency` | PK `route_id + agency_id + valid_from`, FK `route_id · agency_id` | PK `route_id` + `sub_agency_id` + `_valid_from`, FK `route_id` → `silver_gtfs_route`, `sub_agency_id` → `silver_gtfs_operator` (časový JOIN), atribut `route_licence_number`. Zdroj se nemění. |
| `silver_gtfs_route` | FK neuvedena | Doplnit FK `agency_id` → `silver_gtfs_agency`. |

Název `silver_gtfs_route_agency` necháváme, aby squadům nezmizela tabulka. Přejmenování na `silver_gtfs_route_operator` je volitelné.

## Bod 3: skupiny zastávek a uzly

**Data (`stops.json` 13. 12.):** 8 530 skupin, ale jen 8 015 uzlů. `node` se opakuje u 455 hodnot, `cis` u 9, `node + cis` u 9. Ani `node + cis + uniqueName` není unikátní (např. Bakov n.Jiz., Podhradí, žel.st. a Hodkov zast. mají dvě skupiny se stejným uzlem, CIS i názvem). Stanoviště `stops[].id` (`uzel/číslo`, např. `142/1`) je unikátní (17 009 záznamů) a jeho prefix vždy odpovídá `node` skupiny.

Skupina je tedy jen jmenná varianta uzlu, ne entita s vlastním klíčem.

| Tabulka | Revize 05 | Revize 06 |
|---|---|---|
| `silver_pid_node` | „Přestupní uzel PID“, PK `node_id?`, zdroj `pid.stops / stopGroups[]` | „Jeden uzel ASW“, PK `node_id` (distinct `node`). Název uzlu = nejčastější `uniqueName` ve skupinách uzlu. |
| `silver_pid_stop` | PK `pid_stop_id`, FK `node_id · physical_platform_id?` | Beze změny klíče a vazeb. Přidat sloupce skupiny: `group_name` (`uniqueName`), `cis`, `district_code`, `municipality`. |

## Bod 4: osoby a uživatelé aplikace

Beze změny modelu. `silver_person` obsahuje jen osoby z `bronze_cestujici`. Všechny účty včetně nespárovaných jsou v `silver_app_user`. Spárované dvojice jsou v `silver_map_app_user_person`, a to jen podle doloženého společného klíče (README, Identita). Jak přesně se páruje přes pseudonym, určí pravidla pseudonymizace ve standardu.

## Bod 5: GTFS Realtime Trip Updates

| Tabulka | Co obsahuje (1 řádek) | PK | Zdroj |
|---|---|---|---|
| `silver_trip_update_obs` **(nová)** | Predikce příjezdu a odjezdu jednoho spoje na jedné zastávce v jednom staženém souboru | `trip_id` + `start_date` + `stop_sequence` + `_observed_at` | `golemio.gtfsrt_trip_updates` |
| `silver_departure_obs` | beze změny (odjezdové tabule) | beze změny | Golemio departureboards |

Oba zdroje jsou predikce, ne doložený průjezd. Porovnávají se až v pohledu.
