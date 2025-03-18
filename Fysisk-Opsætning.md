# IIS-server
Begge servere er installeret med Windows Server 2026 og har MSSQL og IIS installeret. Adgang til SQL-serveren er ens for både PROD og test

API’et er den eneste med adgang til databasen, og hvis oplysningerne for databasen ændres, skal de også ændres for API’et i filen ”appsettings.json”. Dette bliver ændret i version 2.0, hvor det vil blive til enviroment variabler på selve computeren systemet kører på.<br>



# Lærlinge app
Lærlinge app'en skal køre på en Windows computer, og kræver .net 6.0 runtime for at virke.