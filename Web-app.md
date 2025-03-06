### Login
På login siden indskrives brugernavn og password. Passwordet bliver krypteret inden det sendes med brugernavnet til API’et. Hvis informationerne passer, vil API’et sende et loginResponse tilbage, som indeholder informationer om brugere og om den grupper, brugeren er en del af. Disse inkluderer ting som gruppeId, gruppens mødetid, brugerens rolle, brugerens indstillinger og en authentication token. Disse informationer gemmes i session eller i globale variabler. Dette skal ensrettes på et tidspunkt, efter best-practice.<br>
### Checket ind/Forside 
Forsiden viser oversigten over hvor mange lærlinge der er checket ind på en given dag. Siden vælger som standard dags dato og bruger GroupId gemt i session/global, til at henter checkin information for dagen. Listen bliver udfyldt alt efter om brugerens indstillinger er sat til at se alle lærlinge i gruppen eller kun dem som er mødt op. Der er en væsentlig forskel på farverne alt efter hvilken visning der er valgt:
* Alle lærlinge vises: Forsinkede lærlinge vises med sennepsgul, ikke-fremmødte vises med koralrød
* Kun fremmødte: Forsinkede lærlinge vises med koralrød<br>
Man kan vælge andre grupper, der er i samme afdeling, og/eller vælge en anden dato, for at se checkin for det valgte.<br>
Farverne kan ses i afsnit XXXX.<br>

### Lærlinge
Siden viser en liste over gruppens lærlinge, med navn, tlf, email, sidste indcheckning og antal af lærlinge i gruppen. Der vises dog kun lærlinge der har været checket ind inden for de seneste 30 dage. De resterende kan ses på en tabel nedenunder, der som standard er skjult, men kan vises ved at trykke på en knap.<br>
Ud for hver lærlinge er der en rediger og slet knap, hvor man kan redigere i oplysningerne for lærlingen (på nær CPR-nummer) eller slette lærlingen fra systemet.<br>
Det er også muligt at oprette nye lærlinge, ved at trykke på opret under sidens titel.<br>
Hvis man klikker på lærlingens fornavn, kan man se en oversigt over de seneste 30 dages mødetider.<br>
### Gruppe/afdeling<br>
Siden viser ren oversigt over de grupper og afdelinger, som brugeren er den del af. Instruktører kan kun se de grupper der er i egen afdeling. Afdelingsledere kan se alle de afdelinger de er ledere for. Admin kan se alle afdelinger.<br>
Under hver afdeling, er der en liste over hver gruppe, hvor der er skrevet dagens fremmøde op, med ”til stede”, forsinket og ikke mødt. Ved at klikke på gruppens navn, kommer man ind til gruppens checkin side og kan se de specifikke lærlinge der er mødt/ikke mødt.<br>

# Roller
Der er lavet 5 roller, som brugere af systemet kan have. Hver bruger kan kun have 1 rolle. Rollerne kan udføre samme handling som rollen under dem, på check ind/ud, det er kun lærlinge der kan det. 
De 5 roller er:
1. Admin: Kan oprette afdelinger og tildele rollen som admin eller afdelingsleder.
2. Afdelingsleder (Departmenthead): Kan oprette grupper under sin(e) afdeling(er)
3. Koordinator: Kan oprette nye instruktører i sin afdeling
4. Instruktør: Kan oprette lærlinge og se checkin status.
5. Lærling (Student): Kan oprette sig som lærling og checke ind/ud.<br>

Hvis der skal udvides til andre skoler, skal der nok indføres en ”skoleadmin” rolle, så hver skole kan have en admin, der ikke kan se andre skoler.<br>
# Opdatering af programmet
Fra Visual Studio vælges ”Build->Deploy”. !!!!!VIGTIGT – der skal vælges IP-adressen til den korrekte server inden der bliver deployet. Det gøres under ”/Services/Global.cs”. Det drejer sig om ”public const string URL” som skal ændres, og det kan ses på kommentarerne i koden, hvilken adresse der hører til de forskellige deploys. Dette vil blive lavet om, i fremtiden, så programmet ved det ud fra computernavn!
Serverne opdateres ved at stoppe de to web-services for henholdsvis API og WEB. Mapperne API og WEB, som ligger på e-drevet, bliver lagt ind i en ny mappe under Backup, med dato for opdateringen. Derefter overføres filerne fra deploy mappen, som er specificeret i Visual Studio.