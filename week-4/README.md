# Week 3 - SQL agregatsioon

### Nädal 4 äriküsimus:
-  Kristi Tamm (CEO) vajab juhatuse koosolekuks koondnumbreid. Anna koordineerib: iga domeen (müük, kliendid, inventuur, turundus) peab andma oma koondandmed. Seekord ei piisa lihtsast SELECT-ist — vaja on GROUP BY, HAVING ja CTE-dega ehitatud ärianalüüse.

### Mida õppisime:
- Õppisime ja kasutasime käsklusi/funktsioone: GROUP BY, HAVING , window function, CTE's

Rollid oli jaotatud vastavalt teamcharter.md välja toodud rotatsioonile.

Mida leidsime:

ROLL A -  Müügi koondandmed   

Müügi andmete analüüsi põhi punktid:
- Parim kuu: 2024 detsember, käibega: 170 623.28€
- Halvim kuu: 2023 jaanuar, käibega: 79 735.03€
- Suurima käibega kategooria: jalanõud, käive: 774 034.75€
- Suurima müüdud ühikute arvuga kategooria: meeste riided - 4121 ühikut

Leitud anomaaliad, mille olemus tuleks välja selgitada, ning toimetada vastavalt:  
- Peale andmete ametliku lõppu (2025-02) leidub müügiandmetes 32 müüki, koguväärtusega: 8865.94€; soovitus oleks kas kustutada või parandada müügi kuupäevad.

Soovitan Kristil edastada juhatusele järgneva sõnumi:
- Müügi trend on kergelt positiivne, aga hüplik. Selle ühtlustamiseks soovitan fokuseerida turundus suve ja jõulude vahelistele aegadele.   

ROLL B -  
ROLL C -  Inventuuristatistika 
- Ülesanne: Analüüsi tootekategooriaid, laoseisu ja müüdud vs laos suhteid. Kasuta GROUP BY, HAVING ja window functions, et leida probleemsed kategooriad.
- Leidsin ja otsisin:
  - Tootekategooriate koondandmed
    - 5 erinevat kategoortat
    - Suurima tootearvuga kategooria: meesteriided 82 erinevat toodet.
    -  Kõrgeim keskminehind jalanõudes 214.10.-
  - Müüdud vs laos
    - Enim müüdud tooteid kategoorias meesteriided 4121 ühikut, ühtlasi ka kõige suurema laoseisuga 101189 ühikut.
  - Toodete järjestus kategooria sees
    - Järjestus kõrgeima jaehinna alusel:

| category 	    | product_name                      | retail_price |ranking |
|---------------|-----------------------------------|-------------:|-------:|
| aksessuaarid 	| Luksuslik metallist labakindad    | 231.13 	     | 1      |
| jalanõusid 	  | Õhuline sünteetiline sporditossud | 434.08 	     | 1      |
| laste_riided 	| Vintage fliisist koolikomplekt    | 168.82 	     | 1      |
| meeste_riided | Vintage tweed kampsun             | 374.54 	     | 1      |
| naiste_riided | Boheemlaslik linane pullover      | 351.33 	     | 1      |
  
ROLL D -  Uurisin turunduskampaaniate ROI:
- Pood 65,4% käibest ostud, 835.15€ kliendi kohta
- Online 34,6% käibest ostud, 590.12€ kliendi kohta
- Mitme turunduskanaliga ostud on 75% kogukäibest.
- Mitme turundukanaliga on seotud 7615 tellimust ja 2103 klienti.
- Kõige suurema käibe kuu oli nii poes kui onlines detsember 2024.
- Onlines olid tulemuslikumad kuud veel juuni ja juuli 2024 ning poes august 2024.
- Keskmine tellimuse summa oli kõige suurem Instagrami kanalis 313,80€ ja talle järgnesid email ning Google_organic.
- Tellimuste arv ühe kanali kohta oli kõige suurem Google_organic ja Direct turunduskanalis.
- Turunduskampaaniate kulud puuduvad, seega ei saa tulemuslikkuse kohta järeldust teha.  

