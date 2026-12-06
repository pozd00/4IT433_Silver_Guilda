# Silver I · Business otázky a zdroje dat

**DPP / PID · 4IT433**

## Q01 · Čistý výnos kontrol podle MČ, pásma a druhu dopravy

Jaký je skutečný čistý výnos přepravní kontroly podle městské části, tarifního pásma a druhu dopravy?

**Zdroje a potřebná data:** **Fabric SQL:** kontroly, pohledávky, platby, vymáhání, reklamace a vratky. **PID seznam zastávek a GTFS:** poloha, tarifní pásma, zastávky, linky a druh dopravy. **Otevřená data Prahy:** hranice městských částí.

## Q02 · Úhrada pohledávek, zvýhodněná úhrada, vymáhání a segmenty dlužníků

Jak rychle cestující platí pohledávky, kolik jich využije zvýhodněnou úhradu, kolik končí ve vymáhání nebo exekuci a jaká je výtěžnost podle cesty vymáhání? Které segmenty dlužníků (recidivisté, cizinci, věkové skupiny) se vyplatí vymáhat?

**Zdroje a potřebná data:** **Fabric SQL:** evidovaní cestující, kontroly, pohledávky, platby, kroky vymáhání, reklamace a vratky.

## Q03 · Reklamace a vratky

Které důvody reklamací nejčastěji uspějí, jak dlouho trvá vyřízení, kolik peněz se vrací a proč vratky selhávají?

**Zdroje a potřebná data:** **Fabric SQL:** kontroly, reklamace, vratky, platby a podněty. **PID seznam zastávek a GTFS:** lokalizace podnětů podle zastávky či linky.

## Q04 · Jízdenka v aplikaci v době kontroly a výsledek reklamací

Kolik pokutovaných cestujících mělo v době kontroly mobilní aplikaci a jaký stav jízdenky v ní měli (platná, neaktivovaná, prošlá, koupená až po kontrole)? Odpovídá tomu výsledek reklamací?

**Zdroje a potřebná data:** **Fabric SQL:** kontroly, cestující a reklamace. **Azure SQL:** účty, prodeje a události nákupu a aktivace; potřebujeme čas začátku a konce platnosti dokladu.

## Q05 · Chyby aplikace, pády, opuštění nákupu a hodnocení

Které verze aplikace a operační systémy mají nejvíc neúspěšných plateb a pádů, kde uživatelé opouštějí nákup a jak se to projevuje v hodnocení a v pokutách uživatelů aplikace?

**Zdroje a potřebná data:** **Azure SQL:** uživatelé, relace a události aplikace (verze, OS, nákupní kroky, pokusy o platbu, pády). **App Store / Google Play:** uživatelské recenze. **Fabric SQL:** kontroly a reklamace.

## Q06 · Aktivní uživatelé, věrnost a push kampaně

Jak se vyvíjí počet aktivních uživatelů a jejich věrnost podle zdroje registrace a které push kampaně vedou k opakovaným nákupům?

**Zdroje a potřebná data:** **Azure SQL:** uživatelé a zdroje registrace, relace, kampaně, události a prodeje.

## Q07 · Slepá místa v kontrolách a prodeji

Na kterých linkách, zastávkách, v jakých městských částech, pásmech a hodinách se nejčastěji jezdí načerno a kontroluje vzhledem k prodejům a nabídce spojů („slepá místa“)?

**Zdroje a potřebná data:** **Fabric SQL:** kontroly a podněty. **Azure SQL:** prodeje s doloženou lokalitou. **PID seznam zastávek a GTFS:** zastávky, pásma, linky a jízdní řád. **Otevřená data Prahy:** hranice městských částí. **ČSÚ:** doplňkový celopražský kontext.

## Q08 · Výkon revizorů

Jsou mezi revizory výrazné rozdíly ve výkonu, v podílu asistencí policie a reklamací podle praxe, denní doby a druhu dopravy? Kontrolují revizoři mimo období platnosti?

**Zdroje a potřebná data:** **Fabric SQL:** revizoři a intervaly jejich oprávnění, kontroly, asistence policie a reklamace. **PID GTFS:** linky a referenční druh dopravy.

## Q09 · Počasí, svátky a prodejní kanály

Mění počasí a svátky prodej jízdenek, volbu prodejního kanálu a strukturu tarifů?

**Zdroje a potřebná data:** **Azure SQL:** prodeje, tarif a kanál. **Open-Meteo:** hodinové počasí. **Nager.Date:** české svátky.

## Q10 · Noc, víkendy, svátky a turistická sezóna

Jak se liší chování cestujících v noci (po 24:00), o víkendech, svátcích a v turistické sezóně (kanály, 24h a 72h jízdenky, kontroly, podíl cizinců, podněty)?

**Zdroje a potřebná data:** **Azure SQL:** prodeje, druh jízdenky a kanál. **Fabric SQL:** cestující, kontroly, revizoři a podněty. **Nager.Date:** svátky. **ČSÚ:** návštěvnost Praha. **PID GTFS:** kalendář a časy zastavení pro provozní čas nad 24:00.

## Q11 · Počasí a mimořádnosti vs. konfliktní kontroly a podněty

Zvyšují nepříznivé počasí a mimořádnosti podíl konfliktních kontrol s asistencí policie a počet podnětů cestujících?

**Zdroje a potřebná data:** **Fabric SQL:** kontroly, asistence policie, revizoři a podněty. **Open-Meteo:** počasí. **PID RSS / Golemio infotexts:** hlášení a výluky. **PID GTFS:** linky.

## Q12 · Stížnosti na zpoždění vs. skutečné zpoždění a mimořádnosti

Odpovídají stížnosti na zpoždění skutečným zpožděním a mimořádnostem? Zvyšují zhoršený provoz jízdu načerno?

**Zdroje a potřebná data:** **Fabric SQL:** podněty a kontroly. **Golemio:** evidované polohy a zpoždění. **PID RSS / Golemio infotexts:** mimořádnosti. **PID GTFS:** linky a zastávky.

## Q13 · Linky a uzly nejcitlivější na zpoždění

Které linky a přestupní uzly jsou nejcitlivější na zpoždění při horším počasí, výlukách a svátcích?

**Zdroje a potřebná data:** **Golemio:** pozorování vozidel a odděleně predikce odjezdových tabulí. **PID RSS / Golemio infotexts:** výluky. **Open-Meteo a Nager.Date:** počasí a svátky. **PID seznam zastávek a GTFS:** uzly, zastávky a linky, spoje a časy zastavení.

## Q14 · Kvalita provozu: DPP vs. ostatní dopravci

Jak se v čase liší kvalita provozu na linkách DPP oproti ostatním dopravcům v PID?

**Zdroje a potřebná data:** **Golemio:** identifikace skutečného dopravce u pozorovaných spojů. **PID GTFS:** `agency`, `routes`, `route_sub_agencies`. **Fabric SQL:** kontroly, podněty a reklamace. **PID RSS / Golemio infotexts:** mimořádnosti.

## Q15 · Dopad změn jízdních řádů a výluk

Jak změny jízdních řádů a dlouhodobé výluky ovlivňují zpoždění, vyhledávání spojení v aplikaci a prodeje?

**Zdroje a potřebná data:** **PID GTFS:** srovnatelné verze jízdních řádů. **PID RSS / Golemio infotexts:** historie výluk. **Golemio:** zpoždění. **Azure SQL:** prodeje a události vyhledávání spojení.

## Q16 · Kapacita spojů vs. poptávka

Ve kterých městských částech a obdobích kapacita spojů zaostává za poptávkou (prodeje, obyvatelé, sezónní návštěvnost)?

**Zdroje a potřebná data:** **Azure SQL:** prodeje s doloženou lokalitou. **PID GTFS:** zastávky, spoje, časy zastavení a kalendář. **PID seznam zastávek a Otevřená data Prahy:** lokalizace a hranice městských částí. **ČSÚ:** obyvatelé a návštěvnost za Prahu; **Provozní evidence dopravců:** kapacity vozidel a jejich nasazení.

## Q17 · Zrušené a vrácené transakce, zpoždění zápisu prodeje

Která zařízení a kanály mají nejvíc zrušených či vrácených transakcí a jak pozdě záznamy o prodeji dorazí do databáze?

**Zdroje a potřebná data:** **Azure SQL:** prodejní transakce, prodejní kanál a zařízení, stavy storna či vratky, čas prodeje a čas zdrojového zápisu.
