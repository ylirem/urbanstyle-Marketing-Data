# Week 3 - SQL JOINs  

### Nädal 3 äriküsimus:
- Nädala äriprobleem: UrbanStyle.ltd andmed on erinevates tabelites (sales, customers, products, inventory). Anna vajab vastuseid, mis nõuavad mitme tabeli ühendamist: kes ostab, kes ei osta, mis müüb, mis ei müü, ning kuidas müügikanalid ja linnad tulemust mõjutavad.  

### Mida õppisime:
- Õppisime ja kasutasime käsklusi/funktsioone: INNER JOIN, LEFT JOIN, RIGHT JOIN, PRIMARY KEY / FOREIGN KEY

Rollid oli jaotatud vastavalt teamcharter.md välja toodud rotatsioonile.

Mida leidsime:

ROLL A -  müügi ja kliendiandmete ühendamine:
- Kliente kokku, kes on sooritanud ostu – 2551
- Ostusid kokku - 9130
- Müügid linnade kaupa: Tallinn 38,4%, Tartu 20% ja Pärnu 14,3%.
- Lojaalsusprogrammi klientide müügid: pole klient 40,9%, bronze tase 16,2%, silver tase 22,6% ja gold tase 20,4%.
- Üle keskmise ostudega kliente on 29,9%.
- Ettevõtte käive sõltub suuresti väikeste ostusummadega tehingutest.
- Suur kasvupotentsiaal on ostjates, kes pole kliendiks registreerinud ja madala taseme klientide tõstmine kõrgemale tasemele.

ROLL B -  "Kadunud klientide" tuvastamine
- Kliente kokku: 3150 (koos potensiaalsete duplikaatidega)
- Kliente, kes pole ühtegi ostu teinud: 599
- Kliente, kes on ostnud: 2551
- Kliente, kes on registreerinud, aga pole kunagi ostnud leidus kõikides linnades. Kõige rohkem oli neid Tallinnas, Tartus ja Pärnus, vastavalt 231, 133 ja 70, mis moodusta 72% kõigist neist klientidest.
- Attud kliendid on nimekirja tekkinud kogu Urbanstyle tegutsemise jooksul. Esimene selline klient registreerus juba 2020 aasta jaanuaris ja viimane registreeris end, andmete lõppemise ajal ehk 2025 veebruari lõpus.    
ROLL C -    
ROLL D -  Müügikanalite efektiivsuse analüüs  
- Ülesanne: Mitme tabeli JOIN: millised müügikanalid toovad enim müüke ja millised kliendid kasutavad milliseid kanaleid? Koosta müügikanalite analüüs Annale.
- Leidsin ja otsisin:  
    - Müügikanalid ja nende olemasolu : 2 müügikanalit pood ja online.
    - Milline kanal toob enim müüke: Pood 2278 klienti, 6656 müüki summas 1 902 430.30
    - Uurida, millistest linnadest kliendid milliseid müügikanaleid kasutavad: Kõikidest linnadest kasutatakse nii poodi kui online ostlemist.
        - Suurim online müük Tallinn , kliente 667 ja oste 1194 summas 335 719.11
        - Suurim poodide müük Tallinn, kliente 910 ja oste 2407 summas 670 533.77
    - Millised tooted müüvad mis kanalis: mõlemad kanalist on kõik kategooriad esindatud.
        - Suurim müük jalanõud summas 248 8820.61 keskmine ost 393.70
        - Suurim müük meeste_riided summas 447 173.58 keskmine ost 328.32  
      
          
