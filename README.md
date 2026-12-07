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
