# Silver I · DPP / PID

Společný standard Silver guildy pro projekt 4IT433. Podklady ze squadů jsme sjednotili do jednoho relačního modelu ve třetí normální formě (3NF).

## Dokumenty

| Dokument | Obsah |
|---|---|
| [Business otázky a zdroje dat](silver-i-business-otazky-a-zdroje.md) | Otázky Q01–Q17 s uvedením zdrojů u každé otázky. |
| [Datový model Silver](silver-jednotny-model.pdf) | Jeden diagram s entitami, klíči, vazbami a kardinalitami (revize 05). |
| [Datový model Silver – revize 06](silver-model-revize-06.md) | Změny modelu proti revizi 05: dopravci z GTFS, uzly PID, Trip Updates. Kde se liší od PDF, platí revize 06. |
| [Slovník businessových pojmů](silver-i-slovnik.md) | Společné definice pojmů, stavů a metrik. |

## Pravidla návrhu a implementace

- **Model a pojmenování:** Na jednu entitu připadá jedna tabulka s vymezeným zrnem a klíčem. Používáme malá písmena, podtržítka a prefix `silver_`. Sdílené číselníky jsou samostatné tabulky `silver_ref_*`.
- **Přepravní agenda:** Pohledávka a reklamace odkazují na kontrolu; platba a vymáhání na pohledávku; vratka na platbu a reklamaci. Úspěšné platby a dokončené vratky při výpočtu výnosu nejprve agregujeme odděleně podle pohledávky. Čistý výnos vykazujeme v měsíci kontroly.
- **Identita:** Přímé osobní údaje nepatří do analytických výstupů. Cestujícího a účet v aplikaci propojujeme jen přes doložený společný klíč či mapování, ne přes jméno, e-mail nebo telefon. Pokud nelze ověřit vazbu či platnost jízdenky v čase kontroly (Q04), výsledek je `NELZE_URČIT`.
- **Anonymizace osobních údajů:** Přímé identifikátory (jméno, e-mail, telefon, adresa, číslo dokladu, SPZ, IP) se ve Silver vrstvě nahrazují už při prvním zápisu, v Bronze zůstávají jen s omezeným přístupem. Pro klíče potřebné ke spojování používáme pseudonymizaci: SHA-256 se solí uloženou v Azure Key Vault (nikdy v kódu ani repozitáři), stejný vstup dává stejný výstup, takže vazby i počty po spojení zůstanou zachovány. Údaje, které analytika nepotřebuje, vypouštíme. Kvazi-identifikátory generalizujeme (datum narození → rok či věkové pásmo, adresa → obec či region). Mapování na původní hodnotu vzniká jen tam, kde je to nutné, v samostatné chráněné tabulce mimo Silver. Surová hodnota se nezapisuje do logů ani do chybových tabulek. Přístup doplňujeme o CLS/RLS a klasifikaci v Microsoft Purview. Sloupce s anonymizací označujeme ve slovníku (typ metody, zdrojový sloupec).
- **Zastávky a dopravci:** Rozlišujeme uzel, stanoviště, GTFS zastávku a tarifní pásmo; samotný název či ID uzlu nestačí jako klíč. Pokud je přiřazení nejednoznačné, v souhrnech událost ani její částku neduplikujeme. Vazba linka–dopravce může být N:M a měnit se v čase.
- **Čas a provoz:** Čas události ukládáme v UTC po určení zdrojové zóny. Pro lokální datum a lhůty používáme `Europe/Prague`; GTFS časy nad 24:00 zachováváme ve vztahu k provoznímu dni. Plán, predikce a doložený průjezd se neslučují. Místo zobrazení hlášení není automaticky zasažená zastávka.
- **Historie a přírůstky:** Historizujeme pouze změny doložené zdrojem nebo srovnatelnými snímky. Nepřítomnost prodeje v dalším přírůstku není storno; technický čas načtení není čas zápisu prodeje.
- **Kvalita:** Kontrolujeme jedinečnost a úplnost klíčů, referenční vazby, interpretaci stavů a zachování počtů i částek po spojení. Platná výjimka, neúspěšný pokus či nepovinná vazba nejsou automaticky vadou dat. Neshody a neznámé hodnoty vykazujeme odděleně.

## Rozhraní s Bronze

Rozsah dodávky vychází z přímé komunikace s Bronze guildou. Ve vyjádření z 3. 12. Bronze uvedla plán pro `agency`, `routes`, `route_sub_agencies` a `stops`; podrobný jízdní řád a způsob sběru Golemio nejsou součástí tohoto potvrzeného plánu. Se strukturou dat jsme se orientačně seznámili.

Pro scénáře Q02 a Q04 model popisuje cesty od přepravní kontroly k úhradě a vymáhání, respektive k účtu, jízdence a výsledku reklamace.
