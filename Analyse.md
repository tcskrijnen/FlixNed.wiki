FlixNed is een NetFlix re-creatie waarbij gebruikers inloggen en naar series en films kunnen kijken. 
FlixNed bestaat uit de volgende onderdelen binnen de Enterprise software:
* Authenticatie component
* Klant profiel (management)
* Abonnementen component
* Streaming service (gekoppeld aan abonnement / Authenticatie)
* Administratie component voor klanten, media en abonnementen management.

## Technologie Keuze
Het idee is om een website applicatie te maken met backend API services.
Backend services wordt geprogrammeerd in Java met Spring Boot MVC.
Frontend wordt geprogrammeerd in Angular.

## Schetsen

### Login scherm
![](images/loginscreen.png)

### Registratie
![](images/registratie.png)

| Functie| Omschrijving|
| --- | --- |
| Registratie | Standaard form met email, naam en wachtwoord om in te loggen op de web applicatie. |
| Abonnement keuze  | Keuze uit verschillende abonnementen, die bepalen o.a de kwaliteit van de video stream bepalen. |
| Betaalmethoden | Keuze uit betaalmethodes.

### Hoofdscherm (na inloggen)
![](images/hoofdscherm.png)

| Functie| Omschrijving|
| --- | --- |
| Genres| Filteren op genres. |
| Zoeken  | Zoeken naar films / tv series. |
| Watchlist| Kijklijst |
| Profiel | Openen van profielpagina gebruiken. 

### Detail Scherm
![](images/detailscherm.png)

| Functie| Omschrijving|
| --- | --- |
| Informatie| Informatie van geselecteerde film / serie. |
| Afspelen | Afspelen van media. |
| Toevoegen aan kijklijst| Film / serie toevoegen aan kijklijst.

### Profiel scherm
![](images/profielscherm.png)

| Functie| Omschrijving|
| --- | --- |
| Aanpassen informatie | Informatie van gebruiker aanpassen, inclusief aanpassen van abonnement type. |
| Betaalmethoden aanpassen | Betaalmethoden managen.

### Kijklijst
![](images/kijklijst.png)

 | Functie| Omschrijving|
| --- | --- |
| Kijklijst managen | Kijklijst managen van series en films. 