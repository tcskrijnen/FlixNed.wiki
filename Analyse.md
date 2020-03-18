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