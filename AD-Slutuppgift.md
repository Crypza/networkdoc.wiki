# AD installation
1. Hantera
2. Lägg till roller och funktioner
3. Rollbaserad Funktionsbaserad installation
4. Välj server i serverpoolen
5. Lägg till **Active Directory Domain Services**
6. Lägg till **DNS-Server**
7. Fortsätt
8. Fortsätt
9. Klicka i "Starta om målservern automatiskt om det behövs"
10. Installera

# AD Konfiguration
1. Befodra servern till domänkontrollant
2. Lägg till en ny skog
3. Namnge skogen
4. Välj ett lösenord -> _qwe123!_
5. Välj NetBIOS-Domännamn -> HAHB
6. Installera

# AD Uppbyggnad
* **OU** -> Umeå, Luleå, Sundsvall etc.
> **_Varje OU får egna grupper, i grupperna byts (PLATS) ut mot OU:ets namn i stora bokstäver_**
* **Grupper** -> Admin(PLATS), IT(PLATS), Ekonomi(PLATS), Arbetare(PLATS)

# Lösenordspolicy
1. HAHB (lokal) i AD Admincenter
2. System
3. Password settings container
4. Högerklicka och välj lösenordsinställningar
5.

* Minsta lösenordslängd -> 10
* Nyligen använda lösenord får inte användas -> 5
* Lösenord måste uppfylla krav på komplexitet -> Ja
* Lagra lösenord med omvändbar kryptering -> Ja
* Framtvinga lägsta lösenordsålder -> 1
* Framtvinga högsta lösenordsålder -> 90
* Använd lådprincip för konto -> Ja
* Antal felaktiga inloggningsförsök -> 10
* Återställ antal misslyckade inloggningsförsök -> 30 (min)
* Kontot kommer att låsas tills en admin manuellt låser upp kontot

6. Lägg till... "Domänanvändare", "Domängäster" och "Domändatorer" kontrollera namn, blir det understruket så funkar det.
7. Spara