# Week 3 - SQL agregatsioon

### Nädal 3 äriküsimus:
-  Kristi Tamm (CEO) vajab juhatuse koosolekuks koondnumbreid. Anna koordineerib: iga domeen (müük, kliendid, inventuur, turundus) peab andma oma koondandmed. Seekord ei piisa lihtsast SELECT-ist — vaja on GROUP BY, HAVING ja CTE-dega ehitatud ärianalüüse.

### Mida õppisime:
- Õppisime ja kasutasime käsklusi/funktsioone: GROUP BY, HAVING , window function, CTE's

Rollid oli jaotatud vastavalt teamcharter.md välja toodud rotatsioonile.

Mida leidsime:

ROLL A -  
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
  
ROLL D -  
