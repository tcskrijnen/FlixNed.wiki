## Architectuur

![](images/architecture.png)

Flixned is opgedeelt in twee delen, de Frontend and de Backend.

### Frontend Specificaties
- Angular app op een node.js omgeving.

### Backend
- Java Spring Boot
- Microservices opgebouwd in Spring Cloud (Eureka)
- 4 Microservices voor flixned functionaliteit
- 2 Microservices voor service registratie (Eureka) en gateway/loadbalancer (zuul)

## Deployment diagram
![](images/DeploymentDiagram.png)

### Microservice 
Functionaliteiten / verantwoordelijkheden per microservices

- Registration Service (Eureka)
   - Registratie van flixned services
- Gateway
    - Endpoint naar alle flixned services
- User Service
   - Retrieve User endpoint
   - Registratie endpoint
   - Profile endpoint
   - User DB
- Auth Service
   - Login endpoint
- Content Service
    - Media handling (movie / series)
    - User Playlist
    - Content DB
- Streaming Service
    - Streaming Endpoint
    - Stream DB


### Communicatie Microservices

Comunicatie doormiddel van RabbitMQ direct Exchanges.
- Bij registratie wordt een message gestuurt met user ID naar de Content service voor het aanmaken van een nieuwe playlist.
- Bij verwijderen van gebruiker wordt een message gestuurt met user ID naar de Content Service voor het verwijderen van de playlist.

Auth Service gebruikt REST endpoint van User Service login afhandeling.

## Messaging 

| Exchange | Queue | Key | Format |
| --- | --- | --- | --- |
| user-service-exchange | registerQueue | register | String |
| user-service-exchange | deleteQueue | delete | String |
| content-service-exchange | newSerieQueue | newSerie | String (JSON) |
| content-service-exchange | newMovieQueue | newMovie | String (JSON) |

### Storage
| Name | Type | Location | Purpose |
| --- | --- | --- | --- |
| Customer DB | MySQL | Google Cloud SQL | User database |
| Content DB | MySQL | Google Cloud SQL | Movie, serie and playlist database |
| Streaming DB | MySQL | Google Cloud SQL | Links to media content |
| Cloud Storage | Blob | Google Cloud Storage | thumbnails and media content |
