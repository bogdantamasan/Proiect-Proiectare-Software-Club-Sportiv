# Aplicație pentru evidența și gestiunea activității dintr-un club sportiv

**Disciplina:** Proiectare Software  
**Student:** Tămășan Bogdan  
**Grupa:** a III-a  

---

## 1. Enunțul temei
Scopul acestui proiect este realizarea documentației de proiectare software pentru o aplicație dedicată **evidenței și gestiunii activității dintr-un club sportiv multidisciplinar**. Aplicația își propune să digitalizeze procesele administrative și operaționale ale clubului: gestionarea membrilor, administrarea secțiilor și a tipurilor de sporturi oferite, emiterea și reînnoirea abonamentelor, programarea antrenamentelor de grup sau individuale, evidența plăților și monitorizarea prezenței (check-in).

---

## 2. Specificațiile aplicației

### 2.1. Tipuri de sporturi gestionate în club
Aplicația permite definirea și administrarea mai multor discipline sportive, grupate pe categorii:
* **Sporturi de echipă:** Fotbal, Baschet, Volei, Handbal
* **Sporturi individuale & acvatice:** Înot, Atletism, Tenis de câmp, Tenis de masă
* **Fitness & Pregătire fizică:** Fitness & Forță, CrossFit, Functional Training, Pilates
* **Sporturi de contact:** Box, Kickboxing, Judo / Arte Marțiale

### 2.2. Cerințe funcționale
* **Gestiunea utilizatorilor și autentificare:**
  * Autentificare securizată bazată pe roluri (*Administrator/Recepționer*, *Antrenor*, *Membru*).
  * Crearea, editarea și dezactivarea conturilor de membri și antrenori.
* **Gestiunea tipurilor de sporturi (secții):**
  * Adăugarea, modificarea și organizarea disciplinelor sportive pe categorii și săli/terenuri alocate.
  * Asocierea antrenorilor și a tipurilor de abonamente la unul sau mai multe sporturi.
* **Gestiunea abonamentelor și plăților:**
  * Definirea tipurilor de abonamente (ex: Full Access Lunar, Abonament Înot, Pachet 10 ședințe CrossFit, Abonament Fotbal Juniori).
  * Asocierea abonamentelor la membri, urmărirea datei de expirare și înregistrarea plăților.
* **Programarea antrenamentelor și claselor:**
  * Crearea orarului de antrenamente pe fiecare sport în parte de către antrenori sau administratori.
  * Filtrarea orarului după tipul de sport și rezervarea/anularea locurilor de către membri, cu verificarea capacității sălii sau terenului.
* **Evidența prezenței (Check-in):**
  * Validarea accesului în club la recepție pe baza statusului abonamentului (Activ / Expirat) și a sportului inclus.
* **Raportare:**
  * Generarea de rapoarte privind încasările lunare, abonamentele active și popularitatea fiecărui tip de sport.

### 2.3. Cerințe non-funcționale
* **Performanță:** Timp de răspuns sub 2 secunde pentru operațiile de check-in și căutare membri.
* **Securitate:** Parole criptate (hashing) și control strict al accesului pe roluri (RBAC).
* **Disponibilitate:** Aplicația web trebuie să fie accesibilă 24/7 pentru rezervările membrilor.
* **Usability:** Interfață intuitivă, adaptată atât pentru desktop (recepție), cât și pentru mobil (membri).

---

## 3. Diagramele UML

### 3.1. Diagrama cazurilor de utilizare (Use Case)
```mermaid
flowchart LR
    Admin([Administrator / Recepție])
    Antrenor([Antrenor])
    Membru([Membru])

    subgraph Sistem Club Sportiv
        UC1(Autentificare)
        UC2(Gestiune Membri)
        UC3(Gestiune Tipuri de Sporturi)
        UC4(Gestiune Abonamente & Plăți)
        UC5(Check-in / Validare Acces)
        UC6(Generare Rapoarte)
        UC7(Gestionare Orar Antrenamente)
        UC8(Vizualizare Listă Participanți)
        UC9(Rezervare / Anulare Antrenament)
        UC10(Vizualizare Status Abonament)
    end

    Admin --> UC1
    Admin --> UC2
    Admin --> UC3
    Admin --> UC4
    Admin --> UC5
    Admin --> UC6
    Admin --> UC7

    Antrenor --> UC1
    Antrenor --> UC7
    Antrenor --> UC8

    Membru --> UC1
    Membru --> UC9
    Membru --> UC10
```

### 3.2. Diagrama claselor (Class Diagram)
```mermaid
classDiagram
    class Utilizator {
        +int idUtilizator
        +String nume
        +String email
        +String parolaHash
        +String rol
        +autentificare() bool
    }

    class Membru {
        +String telefon
        +Date dataInscriere
        +rezervaAntrenament(idAntrenament) bool
        +vizualizeazaAbonament() Abonament
    }

    class Antrenor {
        +String specializare
        +creeazaAntrenament() void
        +vizualizeazaParticipanti() List
    }

    class Sport {
        +int idSport
        +String denumire
        +String categorie
        +String locatie
        +String descriere
        +obtineAntrenamente() List
    }

    class Abonament {
        +int idAbonament
        +String tip
        +float pret
        +Date dataInceput
        +Date dataSfarsit
        +String status
        +esteActiv() bool
    }

    class Plata {
        +int idPlata
        +float suma
        +Date dataPlata
        +String metodaPlata
        +emiteChitanta() void
    }

    class Antrenament {
        +int idAntrenament
        +String denumire
        +DateTime dataOra
        +int capacitateMaxima
        +verificaLocuriDisponibile() int
    }

    class Rezervare {
        +int idRezervare
        +DateTime dataRezervare
        +String status
        +anuleaza() void
    }

    Utilizator <|-- Membru
    Utilizator <|-- Antrenor
    Membru "1" --> "0..*" Abonament : detine
    Abonament "1" --> "1" Plata : achitat prin
    Abonament "0..*" --> "1..*" Sport : ofera acces la
    Sport "1" --> "0..*" Antrenament : include
    Antrenor "1" --> "0..*" Antrenament : coordoneaza
    Membru "1" --> "0..*" Rezervare : efectueaza
    Antrenament "1" --> "0..*" Rezervare : contine
```

### 3.3. Diagrama de secvență (Sequence Diagram – Rezervare Antrenament)
```mermaid
sequenceDiagram
    actor M as Membru
    participant UI as Interfață Web
    participant Ctrl as Controller Rezervări
    participant DB as Bază de Date

    M->>UI: Filtrează după sport, selectează antrenament și apasă "Rezervă"
    UI->>Ctrl: cerereRezervare(idMembru, idAntrenament)
    Ctrl->>DB: verificaAbonamentActiv(idMembru)
    DB-->>Ctrl: Abonament Activ
    Ctrl->>DB: verificaLocuriDisponibile(idAntrenament)
    alt Locuri disponibile > 0
        DB-->>Ctrl: Locuri disponibile
        Ctrl->>DB: salveazaRezervare(idMembru, idAntrenament)
        DB-->>Ctrl: Confirmare salvare
        Ctrl-->>UI: Rezervare confirmată
        UI-->>M: Afișează mesaj de succes
    else Sala este plină
        DB-->>Ctrl: 0 locuri disponibile
        Ctrl-->>UI: Eroare: Clasă completă
        UI-->>M: Afișează mesaj de eroare
    end
```

### 3.4. Diagrama de stare (State Diagram – Ciclul de viață al unui Abonament)
```mermaid
stateDiagram-v2
    [*] --> InAsteptare : Creare abonament
    InAsteptare --> Activ : Confirmare plată
    InAsteptare --> Anulat : Neplată / Anulare
    Activ --> Suspendat : Cerere înghețare abonament
    Suspendat --> Activ : Reactivare
    Activ --> Expirat : Depășire dată sfârșit
    Expirat --> Activ : Reînnoire și plată
    Anulat --> [*]
    Expirat --> [*]
```

### 3.5. Diagrama de activitate (Activity Diagram – Procesul de Check-in)
```mermaid
flowchart TD
    A([Start: Membrul ajunge la recepție]) --> B[Scanare card / Introducere ID membru]
    B --> C{Există membrul în sistem?}
    C -- Nu --> D[Afișare eroare: Cont inexistent] --> Z([Stop])
    C -- Da --> E{Are abonament activ?}
    E -- Nu --> F[Notificare abonament expirat]
    F --> G{Dorește reînnoire?}
    G -- Da --> H[Înregistrare plată și activare abonament] --> I[Înregistrare prezență Check-in]
    G -- Nu --> Z
    E -- Da --> I
    I --> J[Permitere acces în club] --> Z
```

### 3.6. Diagrama obiectelor (Object Diagram)
```mermaid
classDiagram
    class m1["m1 : Membru"] {
        idUtilizator = 1042
        nume = "Andrei Popescu"
        email = "andrei@email.ro"
        telefon = "0740123456"
    }
    class ab1["ab1 : Abonament"] {
        idAbonament = 501
        tip = "Full Access Lunar"
        pret = 250.0
        status = "Activ"
    }
    class p1["p1 : Plata"] {
        idPlata = 889
        suma = 250.0
        metodaPlata = "Card"
    }
    class s1["s1 : Sport"] {
        idSport = 3
        denumire = "CrossFit"
        categorie = "Fitness & Pregatire fizica"
        locatie = "Sala A"
    }
    class r1["r1 : Rezervare"] {
        idRezervare = 310
        status = "Confirmata"
    }
    class a1["a1 : Antrenament"] {
        idAntrenament = 15
        denumire = "CrossFit & Forta"
        capacitateMaxima = 15
    }

    m1 --> ab1 : detine
    ab1 --> p1 : achitat prin
    ab1 --> s1 : include
    s1 --> a1 : are
    m1 --> r1 : efectueaza
    r1 --> a1 : pentru
```

### 3.7. Diagrama de colaborare (Collaboration Diagram – Rezervare Antrenament)
```mermaid
flowchart LR
    M[":Membru"]
    UI[":InterfataWeb"]
    Ctrl[":ControllerRezervari"]
    DB[":BazaDeDate"]

    M -- "1: selecteazaAntrenament()" --> UI
    UI -- "2: cerereRezervare(idM, idA)" --> Ctrl
    Ctrl -- "3: verificaAbonament(idM)" --> DB
    Ctrl -- "4: verificaLocuri(idA)" --> DB
    Ctrl -- "5: salveazaRezervare()" --> DB
    Ctrl -- "6: confirmareRezervare()" --> UI
    UI -- "7: afiseazaMesajSucces()" --> M
```

### 3.8. Diagrama componentelor (Component Diagram)
```mermaid
flowchart TB
    subgraph Frontend["&lt;&lt;component&gt;&gt; Interfață Web / Mobil"]
        UI_Auth["Modul Autentificare"]
        UI_Admin["Modul Recepție & Dashboard"]
        UI_Orar["Modul Sporturi, Orar & Rezervări"]
    end

    subgraph Backend["&lt;&lt;component&gt;&gt; Server Aplicație (API REST)"]
        API_Auth["Serviciu Autentificare & JWT"]
        API_Membri["Serviciu Gestiune Membri & Plăți"]
        API_Orar["Serviciu Sporturi, Programare & Check-in"]
        API_Raport["Serviciu Raportare"]
    end

    subgraph Data["&lt;&lt;component&gt;&gt; Nivel Date"]
        DB[("Bază de Date Relațională<br/>PostgreSQL / MySQL")]
    end

    UI_Auth --> API_Auth
    UI_Admin --> API_Membri
    UI_Admin --> API_Raport
    UI_Orar --> API_Orar

    API_Auth --> DB
    API_Membri --> DB
    API_Orar --> DB
    API_Raport --> DB
```

### 3.9. Diagrama de desfășurare (Deployment Diagram)
```mermaid
flowchart LR
    subgraph Client["&lt;&lt;device&gt;&gt; Dispozitiv Client (PC Recepție / Mobil)"]
        Browser["Browser Web<br/>(Chrome / Opera / Safari)"]
    end

    subgraph AppServer["&lt;&lt;server&gt;&gt; Server Aplicație (Cloud / VPS)"]
        WebSrv["Server Web<br/>(Nginx)"]
        BackendSrv["API Backend<br/>(FastAPI / Spring Boot)"]
        WebSrv --> BackendSrv
    end

    subgraph DBServer["&lt;&lt;server&gt;&gt; Server Bază de Date"]
        DBMS[("PostgreSQL / MySQL")]
    end

    Browser -- "HTTPS (TLS)" --> WebSrv
    BackendSrv -- "TCP/IP (SQL)" --> DBMS
```

---

## 4. Modul de implementare (Propunere arhitecturală)
*(Conform cerințelor, aplicația nu se implementează efectiv, ci se definește arhitectura propusă.)*

* **Arhitectură:** Model Client–Server pe 3 niveluri (3-Tier Architecture: Presentation, Business Logic, Data Access), bazat pe arhitectura **MVC (Model-View-Controller)**.
* **Frontend (Interfață):** HTML5, CSS3, JavaScript (sau React) pentru o interfață responsivă.
* **Backend (Logică de business):** Python (FastAPI / Django) sau Java (Spring Boot), expunând un API RESTful securizat prin token-uri JWT.
* **Bază de date:** Bază de date relațională (PostgreSQL / MySQL) pentru stocarea structurată a membrilor, sporturilor, abonamentelor, plăților și rezervărilor.

---

## 5. Interfețele proiectului

### 5.1. Interfața de Autentificare (Login)
Permite accesul securizat în sistem pe baza adresei de email, parolei și rolului utilizatorului (*Administrator*, *Antrenor*, *Membru*).

![Interfața de Autentificare](login.png)

### 5.2. Dashboard Administrator / Recepție
Oferă o imagine de ansamblu asupra activității zilnice (membri activi, check-in-uri, abonamente care expiră, încasări), bară de validare rapidă a accesului și tabel cu ultimele intrări.

![Dashboard Administrator](dashboard.png)

### 5.3. Interfața de Programare Antrenamente (Orar Membru)
Afișează clasele disponibile pe zile și discipline sportive (CrossFit, Functional Training, Înot etc.), antrenorul, numărul de locuri libere și permite rezervarea sau anularea unui loc.

![Orar Antrenamente](orar.png)

---

## 6. Modul de utilizare

* **Pentru Administrator / Recepționer:**
  1. Se autentifică în aplicație cu contul de administrator.
  2. Configurează tipurile de sporturi și abonamentele aferente din panoul de administrare.
  3. La sosirea unui membru, introduce numele sau ID-ul în bara de **Check-in Rapid** pentru a valida accesul.
  4. Pentru clienți noi, accesează secțiunea **Membri**, completează datele și asociază un abonament prin înregistrarea plății.
  5. Accesează secțiunea **Rapoarte** pentru a urmări încasările și activitatea pe fiecare sport.

* **Pentru Antrenor:**
  1. Se autentifică în sistem și accesează secțiunea **Orar Antrenamente**.
  2. Creează sau actualizează sesiunile de antrenament pentru sportul pe care îl coordonează și verifică lista membrilor înscriși.

* **Pentru Membru:**
  1. Se autentifică în portalul web/mobil.
  2. Verifică valabilitatea abonamentului propriu în antetul portalului.
  3. Accesează **Orar Antrenamente**, filtrează după tipul de sport și ziua dorită și apasă **Rezervă loc** (sau **Anulează rezervarea** dacă nu mai poate participa).
