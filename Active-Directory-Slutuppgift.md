## AD installation
1. Öppna Server manager, hantera
2. Lägg till roller och funktioner
3. Rollbaserad eller funktionsbaserad installation
4. välj en server i serverpoolen
5. Lägg till "Active Directory Domain Services" och "DNS-Server"
6. Hoppa över Funktionssidan
7. Kryssa "Starta om målservern automatiskt om det behövs"
8. Installera

## AD Konfiguration
1. Klicka på flaggan uppe till höger i Server Manager
2. Befordra den här servern till en domänkontrollant
3. Lägg till en ny skog, namnge skogen OBS! Använd en punkt
4. Sätt ett lösenord, Elochenergi@123
5. Välj NetBIOS-Domännamn - VIKTORS
6. Installera

## AD Uppbyggnad
1. Inne i Server Manager, klicka verktyg upp till höger och öppna AD Administrationscenter
2. På väster sida högerklickar du på det som slutar på (lokal) - I mitt fall "Viktors (lokal)". Välj nytt och organisational Unit (OU). Namnge - I mitt fall gjorde jag tre stycken, Umeå, Järle och Övertorneå. Kryssa även i rutan för skydd mot borttagning.
3. Gå in i det ny OU. Högerklicka och skapa tre nya grupper, Admin (plats), Arkitekt (plats) och Ekonomi (plats). platsen bytes ut mot Umeå, Järle och Övertorneå i mitt fall. Gör samma i alla OU.

## Lösenordspolicy
1. Viktors (lokal) i AD Admincenter
2. system
3. Password settings container
4. Högerklicka och gå in i lösenordsinställningar
5. 
*  minsta Lösenordslängd: 10
* Nyligen använda lösenord får inte användas: 5
* Lösenord måste uppfylla krav på komplexitet: Ja
* Lagra lösenord med omvändbar kryptering: Nej
* Framtvinga lägsta lösenordsålder: 1
* Framtvinga högsta lösenordsålder: 90
* Använd lådprincip för konto: Ja
* Antal felaktiga inloggningsförsök: 10
* Återställ antal misslyckade inloggningsförsök: 30 (min)
* Kontot kommer att låsas tills en administratör manuellt låser upp kontot
6. Lägg till... Skriv "Domänanvändare", "Domängäster" och "Domändatorer" kontrollera namn, blir det understruket så funkar det.
7. Spara