# HackHub – Relazione tecnica del progetto

## 1. Introduzione

HackHub è una piattaforma web full-stack progettata per facilitare la gestione e la partecipazione agli hackathon. L'applicazione consente agli utenti di accedere alla piattaforma, consultare le competizioni disponibili, partecipare agli eventi e gestire le attività legate ai team.

Il progetto è stato sviluppato adottando un'architettura client-server, con una netta separazione tra frontend e backend. Questa organizzazione permette di mantenere indipendenti la gestione dell'interfaccia utente e la logica applicativa, facilitando la manutenzione e l'evoluzione del sistema.

### 1.1 Funzionalità principali

- **Autenticazione utenti:** registrazione e accesso attraverso un sistema basato su JWT.
- **Gestione Hackathon:** consultazione e gestione delle competizioni disponibili.
- **Partecipazione:** possibilità per gli utenti di partecipare agli hackathon.
- **Gestione Team:** funzionalità dedicate alla creazione e alla gestione dei gruppi di partecipanti.
- **Sicurezza:** protezione delle risorse attraverso Spring Security e autenticazione basata su token.
- **Comunicazione REST:** scambio di dati tra frontend e backend attraverso API REST.

## 2. Architettura del sistema

HackHub adotta un'architettura full-stack a tre livelli logici, composta da frontend, backend e database.

La comunicazione tra i componenti avviene attraverso richieste HTTP e API REST, con dati scambiati in formato JSON.

### 2.1 Stack tecnologico

**Frontend**
- Angular 22.
- TypeScript.
- HTML e SCSS.
- Bootstrap.
- Nginx per la distribuzione dell'applicazione compilata.

**Backend**
- Java 21.
- Spring Boot 3.2.4.
- Spring Web.
- Spring Security.
- Spring Data JPA.
- Spring Validation.
- Maven.
- JJWT per la gestione dei token JWT.

**Database**
- MySQL 8.
- Hibernate e Spring Data JPA per la persistenza dei dati.

**Containerizzazione e automazione**
- Docker.
- Docker Compose.
- GitHub Actions.
- GitHub Container Registry (GHCR).

### 2.2 Architettura applicativa

Il sistema è organizzato secondo il seguente flusso:

1. L'utente accede all'applicazione tramite browser.
2. Nginx distribuisce i file statici generati dalla build Angular.
3. Il frontend invia richieste HTTP al backend attraverso gli endpoint REST.
4. Spring Boot riceve le richieste e applica la logica applicativa.
5. Spring Security verifica l'autenticazione e autorizza l'accesso alle risorse protette.
6. Il backend utilizza Spring Data JPA e Hibernate per interagire con MySQL.
7. I dati vengono restituiti al frontend in formato JSON.

### 2.3 Diagramma dell'architettura

```mermaid
flowchart TD
    A["Utente / Browser"] --> B["Frontend Angular"]
    B --> C["Nginx"]
    C -->|"Richieste /api"| D["Backend Spring Boot"]
    D --> E["Spring Security / JWT"]
    E --> F["Controller"]
    F --> G["Service"]
    G --> H["Repository / JPA"]
    H --> I[("Database MySQL 8")]
    I --> H
    H --> G
    G --> F
    F --> B
```

## 3. Scelte progettuali

### 3.1 Backend – Layered Architecture

Il backend Java segue un'architettura a livelli, con l'obiettivo di separare le responsabilità e rendere il codice più organizzato, manutenibile e facilmente estendibile.

I principali livelli sono:

- **Controller:** gestiscono le richieste HTTP in ingresso e restituiscono le risposte al client.
- **Service:** contengono la logica applicativa e le regole di business.
- **Repository:** gestiscono l'accesso ai dati attraverso Spring Data JPA.
- **Entity:** rappresentano le entità persistenti e la loro mappatura sulle tabelle del database.
- **Security:** contiene la configurazione di Spring Security e i componenti dedicati all'autenticazione JWT.
- **DTO e Validation:** permettono di definire i dati scambiati attraverso le API e di verificarne la correttezza.

Questa suddivisione evita di concentrare tutta la logica nei controller e favorisce il riutilizzo dei componenti.

### 3.2 Frontend – Angular

Il frontend è sviluppato utilizzando Angular e segue il modello Single Page Application (SPA).

L'applicazione è organizzata in componenti, servizi e modelli, in modo da separare la presentazione dei dati dalla gestione della comunicazione con il backend.

I principali elementi architetturali sono:

- **Components:** gestiscono le schermate e gli elementi dell'interfaccia.
- **Services:** centralizzano le chiamate HTTP verso le API REST.
- **Models:** definiscono la struttura e la tipizzazione dei dati.
- **Guards:** controllano l'accesso alle rotte protette.
- **Interceptors:** gestiscono centralmente le richieste HTTP e l'inserimento del token di autenticazione, dove previsto.

### 3.3 Database e persistenza

Il database utilizzato è MySQL 8, scelto per la gestione relazionale dei dati e l'integrazione con l'ecosistema Spring.

L'accesso ai dati avviene attraverso Spring Data JPA e Hibernate, che permettono di utilizzare le entità Java per rappresentare le informazioni persistenti.

La configurazione del progetto prevede l'aggiornamento automatico dello schema tramite Hibernate, attraverso la proprietà `spring.jpa.hibernate.ddl-auto=update`.

## 4. Sicurezza e autenticazione JWT

Per proteggere le funzionalità riservate è stato implementato un sistema di autenticazione basato su JSON Web Token (JWT).

Il sistema utilizza Spring Security per la gestione degli accessi e JJWT per la generazione e la verifica dei token.

Il processo di autenticazione si articola nelle seguenti fasi:

1. L'utente inserisce le proprie credenziali attraverso il frontend.
2. Il frontend invia i dati al backend tramite l'endpoint di autenticazione.
3. Il backend verifica le credenziali e, in caso di esito positivo, genera un token JWT.
4. Il frontend utilizza il token nelle successive richieste verso le risorse protette.
5. Il backend verifica la validità del token prima di consentire l'accesso alle funzionalità riservate.

L'utilizzo dei token permette di gestire l'autenticazione senza mantenere una sessione applicativa tradizionale sul server.

### 4.1 Protezione delle credenziali

Le password degli utenti vengono gestite attraverso un meccanismo di hashing con BCrypt, evitando di memorizzarle in chiaro nel database.

Le informazioni sensibili, come le credenziali del database e la chiave JWT, vengono configurate attraverso variabili d'ambiente e non devono essere inserite direttamente nel codice sorgente.

## 5. Containerizzazione con Docker

Per semplificare l'esecuzione e garantire un ambiente coerente tra le diverse macchine, il progetto è stato containerizzato utilizzando Docker.

L'infrastruttura locale è composta da tre servizi indipendenti:

- Database MySQL.
- Backend Spring Boot.
- Frontend Angular distribuito tramite Nginx.

Docker Compose coordina i servizi, gestisce la rete interna e definisce le dipendenze necessarie all'avvio dell'applicazione.

### 5.1 Backend – Multi-stage build

Il Dockerfile del backend utilizza una strategia multi-stage.

**Build Stage**

Viene utilizzata un'immagine Maven basata su Eclipse Temurin 21 per compilare il progetto Java e generare il file JAR.

**Runtime Stage**

Il JAR generato viene copiato in un'immagine più leggera basata su Java 21 JRE. In questo modo, l'immagine finale non contiene gli strumenti di compilazione non necessari durante l'esecuzione.

### 5.2 Frontend – Multi-stage build

Anche il frontend utilizza una strategia multi-stage.

**Build Stage**

Un'immagine Node.js 22 installa le dipendenze e compila l'applicazione Angular, generando i file statici di produzione.

**Runtime Stage**

I file generati vengono copiati in un'immagine Nginx Alpine, che distribuisce l'applicazione tramite HTTP.

Questa soluzione evita di includere nell'immagine finale Node.js e le dipendenze utilizzate esclusivamente durante la compilazione.

### 5.3 Nginx e comunicazione tra servizi

Nginx svolge due funzioni principali:

- Distribuisce i file statici dell'applicazione Angular.
- Inoltra le richieste dirette agli endpoint `/api/` verso il servizio backend.

Il backend viene raggiunto utilizzando il nome del servizio Docker `backend` sulla rete interna di Compose.

Il frontend è esposto sulla porta 8080 della macchina locale, mentre il backend e il database non necessitano di un'esposizione diretta verso l'esterno.

### 5.4 Docker Compose

La configurazione Docker Compose definisce tre servizi:

| Servizio | Tecnologia | Funzione |
|---|---|---|
| `database` | MySQL 8 | Persistenza dei dati |
| `backend` | Spring Boot / Java 21 | API REST e logica applicativa |
| `frontend` | Angular / Nginx | Interfaccia web e proxy API |

Per il database viene utilizzato un volume Docker denominato `mysql_data`, che consente di conservare i dati anche quando i container vengono arrestati o ricreati.

È inoltre configurato un controllo di stato del database, utilizzato per verificare che MySQL sia pronto prima dell'avvio del backend.

## 6. Pipeline CI/CD con GitHub Actions

Il ciclo di integrazione e distribuzione del software è automatizzato attraverso GitHub Actions.

La pipeline viene attivata in seguito a un push o a una pull request verso il branch `main`.

Il workflow è organizzato in tre job principali.

### 6.1 Build Backend

Il job backend:

1. Recupera il codice dal repository GitHub.
2. Configura l'ambiente Java 21.
3. Avvia un servizio MySQL temporaneo dedicato alla pipeline.
4. Configura le variabili d'ambiente necessarie.
5. Esegue `mvn clean verify` per compilare il backend ed eseguire le verifiche previste da Maven.

### 6.2 Build Frontend

Il job frontend:

1. Recupera il codice dal repository.
2. Configura Node.js 22.
3. Installa le dipendenze tramite npm.
4. Esegue la build Angular attraverso `npm run build`.

### 6.3 Pubblicazione immagini Docker

Dopo il completamento positivo dei job backend e frontend, il job Docker viene eseguito sui push al branch `main`.

Le operazioni effettuate sono:

1. Accesso a GitHub Container Registry tramite il token automatico `GITHUB_TOKEN`.
2. Build dell'immagine Docker del backend.
3. Build dell'immagine Docker del frontend.
4. Pubblicazione delle immagini su GHCR.

Le immagini vengono pubblicate con due tag:

- `latest`, che identifica la versione più recente.
- L'identificativo univoco del commit Git, che permette di risalire alla versione del codice utilizzata per generare l'immagine.

### 6.4 Diagramma della pipeline

```mermaid
flowchart TD
    A["Developer"] --> B["Push / Pull Request su GitHub"]
    B --> C["GitHub Actions"]
    C --> D["Build e Verify Backend"]
    C --> E["Build Frontend"]
    D --> F{"Job completati?"}
    E --> F
    F -->|"Sì, su push main"| G["Build immagini Docker"]
    G --> H["GitHub Container Registry"]
    H --> I["Immagine Backend"]
    H --> J["Immagine Frontend"]
    F -->|"No"| K["Pipeline fallita"]
```

La pipeline automatizza quindi le attività di compilazione, verifica e pubblicazione delle immagini. La pubblicazione su GHCR non comporta automaticamente il deployment su un server pubblico: quest'ultimo richiede un'infrastruttura di esecuzione configurata separatamente.

## 7. Architettura di esecuzione e deployment

Attualmente HackHub dispone di un ambiente containerizzato funzionante in locale, avviabile tramite Docker Compose.

L'architettura permette di eseguire frontend, backend e database in container separati, mantenendo la comunicazione tra i servizi all'interno della rete Docker.

La pipeline GitHub Actions permette inoltre di generare e pubblicare le immagini Docker su GitHub Container Registry.

### 7.1 Ambiente locale

L'accesso all'applicazione avviene tramite browser all'indirizzo:

`http://localhost:8080`

Il browser comunica con Nginx, che distribuisce l'applicazione Angular e inoltra le richieste API al backend.

### 7.2 Distribuzione delle immagini

Le immagini Docker pubblicate su GHCR possono essere utilizzate per distribuire l'applicazione su un ambiente remoto compatibile con Docker.

Questa organizzazione separa la fase di build e pubblicazione dalla fase di esecuzione, rendendo possibile una futura integrazione con un servizio di hosting o un server cloud.

## 8. Istruzioni di build e run – From Scratch

Questa sezione descrive come scaricare il progetto, configurare le variabili d'ambiente e avviare l'intera applicazione da zero.

### 8.1 Prerequisiti

Prima di procedere, è necessario installare:

- **Git:** per clonare il repository.
- **Docker Desktop:** per eseguire i container.
- **Docker Compose v2:** normalmente incluso in Docker Desktop.

### 8.2 Clonazione del repository

Aprire un terminale ed eseguire:

```bash
git clone URL_DEL_REPOSITORY
```

Accedere alla cartella del progetto:

```bash
cd Hackhub
```

### 8.3 Configurazione delle variabili d'ambiente

Per configurare le variabili d'ambiente è disponibile il file `.env.example`, presente nella cartella principale del progetto.

Creare una copia del file e rinominarla `.env`:

```bash
cp .env.example .env
```

Aprire il file `.env` e sostituire i valori segnaposto con le proprie credenziali:

```dotenv
MYSQL_DATABASE=hackhub_db
MYSQL_USER=hackhub_user
MYSQL_PASSWORD=inserire_password
MYSQL_ROOT_PASSWORD=inserire_password_root
JWT_SECRET_BASE64=inserire_chiave_base64
```

Le variabili utilizzate sono:

- `MYSQL_DATABASE`: nome del database MySQL.
- `MYSQL_USER`: utente del database.
- `MYSQL_PASSWORD`: password dell'utente MySQL.
- `MYSQL_ROOT_PASSWORD`: password dell'utente root MySQL.
- `JWT_SECRET_BASE64`: chiave segreta Base64 utilizzata per firmare i token JWT.

La chiave JWT deve essere una stringa Base64 valida e adeguata all'algoritmo crittografico utilizzato dall'applicazione.

**Importante:** il file `.env` contiene informazioni sensibili e deve rimanere escluso dal repository Git tramite `.gitignore`. Il file `.env.example`, invece, può essere condiviso perché contiene solamente valori segnaposto.

### 8.4 Build e avvio con Docker Compose

Dalla cartella principale del progetto, eseguire:

```bash
docker compose up --build -d
```

Il comando:

- Costruisce l'immagine del backend.
- Costruisce l'immagine del frontend.
- Avvia il database MySQL.
- Avvia il backend dopo che il database risulta disponibile.
- Avvia il frontend tramite Nginx.

### 8.5 Verifica dei container

Per controllare lo stato dei servizi:

```bash
docker compose ps
```

Per visualizzare i log:

```bash
docker compose logs -f
```

Per visualizzare esclusivamente i log del backend:

```bash
docker compose logs -f backend
```

### 8.6 Accesso all'applicazione

Una volta completato l'avvio, aprire il browser e collegarsi a:

**http://localhost:8080**

L'interfaccia web di HackHub sarà disponibile e potrà comunicare con il backend attraverso il proxy Nginx.

### 8.7 Arresto dell'applicazione

Per arrestare i servizi ed eliminare i container:

```bash
docker compose down
```

Il volume MySQL non viene eliminato e i dati persistono.

Per ricostruire le immagini dopo eventuali modifiche al codice:

```bash
docker compose up --build -d
```

**Attenzione:** il comando `docker compose down -v` elimina anche i volumi e può comportare la perdita dei dati del database. Non utilizzarlo se si desidera conservare le informazioni salvate.

## 9. Configurazione per lo sviluppo locale senza Docker

È possibile eseguire separatamente frontend e backend per attività di sviluppo e debug.

### 9.1 Backend

Prerequisiti:
- Java 21.
- Maven.
- Un'istanza MySQL 8 attiva.

È necessario configurare le variabili d'ambiente richieste dal file `application.properties`:

```text
DB_URL
DB_USERNAME
DB_PASSWORD
JWT_SECRET_BASE64
```

Dalla cartella principale del progetto eseguire:

```bash
mvn spring-boot:run
```

Il backend sarà disponibile sulla porta 8080, salvo diversa configurazione.

### 9.2 Frontend

Prerequisiti:
- Node.js 22.
- npm.

Entrare nella cartella frontend:

```bash
cd hackhub-frontend
```

Installare le dipendenze:

```bash
npm install
```

Avviare il server di sviluppo Angular:

```bash
npx ng serve
```

L'applicazione frontend sarà disponibile all'indirizzo indicato dal server Angular.

## 10. Struttura del progetto

La struttura principale del repository è organizzata nel seguente modo:

```text
Hackhub/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── src/
│   └── main/
│       └── resources/
│           └── application.properties
│
├── hackhub-frontend/
│   ├── src/
│   ├── Dockerfile
│   ├── nginx.conf
│   └── package.json
│
├── Dockerfile
├── docker-compose.yml
├── pom.xml
├── README.md
├── .gitignore
├── .env.example
└── .env

```

Il backend si trova nella cartella principale del repository, mentre il frontend è organizzato in una directory indipendente.

La cartella `.github/workflows` contiene la configurazione della pipeline automatizzata.

## 11. Diagramma del deployment locale

Il seguente diagramma rappresenta l'ambiente di esecuzione configurato tramite Docker Compose.

```mermaid
flowchart TD
    U["Utente"] --> B["Browser"]
    B -->|"HTTP :8080"| N["Container Frontend - Nginx"]
    N -->|"File statici"| A["Angular SPA"]
    A -->|"Richieste /api"| N
    N -->|"Proxy HTTP"| BE["Container Backend - Spring Boot"]
    BE -->|"Connessione MySQL"| DB[("Container Database - MySQL 8")]
    DB --- V[("Volume persistente mysql_data")]
```

## 12. Conclusioni

HackHub rappresenta un'applicazione full-stack sviluppata attraverso tecnologie moderne e strumenti utilizzati nello sviluppo software professionale.

L'adozione di Angular per il frontend e Spring Boot per il backend permette di mantenere una netta separazione tra interfaccia utente e logica applicativa.

L'utilizzo di MySQL e Spring Data JPA garantisce una gestione relazionale dei dati, mentre Spring Security e JWT permettono di proteggere le funzionalità riservate.

La containerizzazione tramite Docker e Docker Compose rende l'applicazione portabile e semplifica l'avvio dell'intero sistema.

Infine, GitHub Actions automatizza la compilazione e le verifiche del progetto, oltre alla pubblicazione delle immagini Docker su GitHub Container Registry.

L'architettura realizzata costituisce una base modulare ed estendibile, predisposta per una futura distribuzione su infrastrutture cloud e per eventuali evoluzioni in termini di scalabilità e orchestrazione dei container.