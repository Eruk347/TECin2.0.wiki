API’et ligger som kernen i projektet. Det håndterer forbindelsen mellem de to frontend (Check-in og WEB) og databasen. Internt er API’et bygget op af tre grundsten; Controller, service og repository. <br>

### <ins>Controllerlaget </ins>
Controlleren er ansvarlig for at modtage forespørgsler og sende svar tilbage, både i form af data og fejlmeddelelser. De fleste controllere har en opbygning så de kan håndtere CRUD (Create, Read, Update, Delete) og benytter sig at http principperne Post, Put, Get og Delete. Der er findes to Get-requests, en hvor der modtages et id med forespørgslen for at finde en specifik entitet og én hvor der ikke sendes noget med, hvor der returneres en liste med alle entiteter indenfor området. <br>

Undtagelserne for dette er CheckIn-, InstruktorView- og LoginControllerne. Disse har unikke opsætninger, som er tilpasset til mere specifikke use-cases. <br>

CheckIn modtager et CheckInRequest fra Check-in frontenden og sender et CheckInResponse tilbage. Mere om XXXRequest og -Response i afsnit MMMM.<br>

InstruktorView modtager en string fra den del af WEB der håndterer visningen af dagens check-in. Strengen er sammensat af et gruppe-id og en dato i formatet YYYYMMDD, og er separeret af et komma. Et eksempel kunne være ”2,20230513”. Dette svarer til gruppe-id 2 og datoen 13/5-2023.<br>

Login modtager et UserLogin (XXXX), der indeholder et brugernavn og et password. Hvis brugeren godkendes, sendes en API token med tilbage, så API’et kan godkende forespørgsler der laves. <br>
Generelt for alle controllere er at når de modtager en forespørgsel, sendes den den videre til servicelaget, med evt. data der er modtaget med den oprindelige forespørgsel. <br>

De fleste af controllerne kræver authentication for at man kan få lov at få et svar. Enkelte som oprettelse af lærlinge, få liste af grupper og få liste af afdelinger kræver ikke noget, da de skal bruges til at oprette fra Windows-appen. Ligeledes kræves det ikke til login, for det ville ikke virke. Authetication er lavet med jwt-bearer tokens.<br>

Controlleren har kun adgang til en component i servicelaget, som er navngivet efter samme område som controlleren; GroupController->GroupService, StudentController->StudentService, osv.

### <ins>Servicelaget</ins>
Servicelaget er ansvarligt for at modtage et request fra controlleren, skrive det om og sende det til repositoriet, modtaget svar fra repostioriet, skrive svaret om og sende det videre til controlleren. Servicelaget gør hyppigt brug af mapping-metoder, der omskriver fra request til entitet og fra entitet til response. Det er også i servicelaget der bliver samlet data fra flere repositories, som skal bruges til et enkelt svar, eks. Login, som først kontrollerer om brugeren findes ved hjælp af user- og passwordrepository, derefter bruger det grouprepository til at finde informationer der skal bruges efter login.<br>

### <ins>Repositorylaget</ins>
Repositorylaget er ansvarlig for at kommunikere med databasen, men er opdelt i forhold til de enkelte tabeller i databasen. De fleste repositories har en opbygning så de kan håndtere CRUD (Create, Read, Update, Delete). Der er for det meste mere end én read-metode, fordi der skal hentes specifikke data, men stadig i en stor mængde, f.eks. ligger instruktører og lærlinge i samme tabel, men instruktører kan hentes uden at man får lærlinge med i database-svaret. <br>

Create-metoderne modtager et objekt, der skal lægges ned i tabellen. Hvis oprettelsen er en succes, bliver en kopi af entiteten returneret.<br>

Read-metoderne der returnerer lister, modtager ikke nogen parametre, modsat de Read-metoder der returnerer et enkelt objekt, modtager som regel et id, som identificerer det enkelte objekt.<br>

Update-metoderne modtager et objekt og et id-nummer, hvor id-nummeret bruges til at identificere hvilket objekt i databasen der skal opdateres, og objektet der kommer med, indeholder de værdier som skal opdateres. Da objektet der kommer med, oprindeligt er en form for kopi af entiteten i databasen, indeholder det også de værdier der ikke skal opdateres. Hvis opdateringen er en succes, bliver det opdaterede entitet returneret.<br>

Delete-metoderne modtager et id-nummer der identificerer hvilket objekt der skal slettes. Hvis sletningen er en succes, bliver en kopi af den slettede entitet returneret.<br>

# <ins>Request/Respond filosofi</ins>
Som basis for programmet bliver der brugt en del entiteter; brugere, grupper, afdelinger, osv. Det kunne være meget passende at sende disse entiteter mellem API’et og WEB-appen, men pga. forskellige relationer og krav til entiteterne kan dette ikke lade sig gøre.<br>

En gruppe skal eks have et id-nummer for at kunne eksistere, men da id-nummeret bliver oprettet af databasen, kan man ikke oprette en gruppe entitet i WEB-appen og sende den til oprettelse gennem API’et.<br>

Samtidig når man sender en gruppe entitet, så bliver gruppens afdelingen også sendt med, men når en afdeling bliver sendt, bliver dens grupper også sendt med. Dette skaber et loop af oprettede entiteter og vil få programmet til at crashe.<br>

Derfor bliver det brugt datatransfer objekter (DTO) til at eliminere de problemer. Når der skal laves nye eller redigeres i eksisterende entiteter, bliver der oprettet en Request-entitet, ofte skrevet med entitetnavnet foran ordet ”request”, eks. GroupRequest. Et request indeholder meget af den normale data for en entitet, men ikke dens id-nummer. Requests indeholder heller ikke andre entiteter, da de mest bruges til oprettelse eller opdateringer, og ikke skal vise data.<br>

Responses derimod, indeholder entiteter af andre entiteter som de har en relation til: grupper indeholder sin afdeling og en liste af brugere der er i gruppen. Men i stedet for at bruge de normale entiteter for bruger og afdelinger, har reponset sin egen version af de klasser, som indeholder al data fra de normale entiteter, på nær andre entiteter, for at undgå det uendelige loop.<br>

Request og response bliver omskrevet til entiteter i API’ets servicelag.<br>
