# Aplicație pentru evidența și gestiunea activității dintr-un club sportiv

## 1. Enunțul temei
Scopul acestui proiect este realizarea documentației de proiectare software pentru o aplicație dedicată **evidenței și gestiunii activității dintr-un club sportiv**. Aplicația își propune să digitalizeze procesele administrative și operaționale ale clubului: gestionarea membrilor, emiterea și reînnoirea abonamentelor, programarea antrenamentelor de grup sau individuale, evidența plăților și monitorizarea prezenței (check-in).

---

## 2. Specificațiile aplicației

### 2.1. Cerințe funcționale
* **Gestiunea utilizatorilor și autentificare:**
  * Autentificare securizată bazată pe roluri (*Administrator/Recepționer*, *Antrenor*, *Membru*).
  * Crearea, editarea și dezactivarea conturilor de membri și antrenori.
* **Gestiunea abonamentelor și plăților:**
  * Definirea tipurilor de abonamente (ex: Lunar Fitness, Nelimitat, Pachet 10 ședințe).
  * Asocierea abonamentelor la membri, urmărirea datei de expirare și înregistrarea plăților.
* **Programarea antrenamentelor și claselor:**
  * Crearea orarului de antrenamente de către antrenori sau administratori.
  * Rezervarea și anularea locurilor la antrenamente de către membri, cu verificarea capacității sălii.
* **Evidența prezenței (Check-in):**
  * Validarea accesului în club la recepție pe baza statusului abonamentului (Activ / Expirat).
* **Raportare:**
  * Generarea de rapoarte privind încasările lunare, abonamentele active și gradul de ocupare al claselor.

### 2.2. Cerințe non-funcționale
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
        UC3(Gestiune Abonamente & Plăți)
        UC4(Check-in / Validare Acces)
        UC5(Generare Rapoarte)
        UC6(Gestionare Orar Antrenamente)
        UC7(Vizualizare Listă Participanți)
        UC8(Rezervare / Anulare Antrenament)
        UC9(Vizualizare Status Abonament)
    end

    Admin --> UC1
    Admin --> UC2
    Admin --> UC3
    Admin --> UC4
    Admin --> UC5
    Admin --> UC6

    Antrenor --> UC1
    Antrenor --> UC6
    Antrenor --> UC7

    Membru --> UC1
    Membru --> UC8
    Membru --> UC9

``` 
### 3.2. Diagrama claselor (Class Diagram)
```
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
    Antrenor "1" --> "0..*" Antrenament : coordoneaza
    Membru "1" --> "0..*" Rezervare : efectueaza
    Antrenament "1" --> "0..*" Rezervare : contine
```
### 3.3. Diagrama de secvență (Sequence Diagram – Rezervare Antrenament)
```
sequenceDiagram
    actor M as Membru
    participant UI as Interfață Web
    participant Ctrl as Controller Rezervări
    participant DB as Bază de Date

    M->>UI: Selectează antrenament și apasă "Rezervă"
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
```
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
```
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
