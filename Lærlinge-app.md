Lærling app'en har to funktioner; daglig tjek ind for lærlinge og mulighed for at lærlinge kan tilføje sig selv til systemet. 
### Daglig tjek ind
Daglig tjek ind har en textbox, hvor man enten kan indtaste et cpr-nummer eller man kan benytte sig af en stregkode scanner, som scanner stregkoden på fronten af det gule sygesikringskort. Programmet krypterer cpr-nummeret og sender til API’et sammen med et timstamp og dato. Timestampet kommer fra Windows, så hvis nogen ændrer på computerens ur, vil det komme med ved checkin. Overvejelser gøres i forhold til at tidspunktet skal være på serveren i stedet, selvom det kan give problemer hvis der er langsom forbindelse.<br>
Programmet kan give brugeren nogle svar ved checkin, med en farve for hurtigt overblik; 
* ”Success”
* ”Allerede tjekket ind i dag” 
* ”For sent check ind
* ”Ikke oprettet/ingen forbindelse”<br>
Ved ”Success” eller ”Allerede tjekket ind” vil farven på boksen være (i hex) #28cdaf (turkis). <br>
Ved ”Ikke oprettet/ingen forbindelse” vil farven være (i hex) #fa5050 (koralrød). <br>
Ved ”For sent check ind” vil farven være (i hex) #cda01e (sennepsgul).<br>
Farverne kan ses i afsnit XXXX.<br>
### Oprettelse
Lærlinge har mulighed for selv at skrive sig ind i systemet. De præsenteres med en side hvor deres oplysninger skal indtastes; For- og efternavn, cpr-nummer, afdeling og hold. Det er frivilligt om man vil skrive sit telefonnummer og e-mail ind.<br>
Lærlinge har mulighed for at skrive sig ind i alle afdelinger og alle hold, men de kan kun tilhøre et hold. Der skal i fremtiden måske kunne laves bedre adskillelse, så det er nemmere for eks. GF2 elever, så de ikke vælger en gruppe i SOP.
<br>
# Opdatering af programmet
Fra Visual Studio vælges ”Build->Deploy”. !!!!!VIGTIGT – der skal vælges IP-adressen til den korrekte server inden der bliver deployet. Det gøres under ”/Services/Global.cs”. Det drejer sig om ”public const string URL” som skal ændres, og det kan ses på kommentarerne i koden, hvilken adresse der hører til de forskellige deploys. Dette vil blive lavet om, i fremtiden, så programmet ved det ud fra computernavn!