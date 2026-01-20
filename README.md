## T2 – Relational vs. NoSQL

### Planner App
Acest proiect realizează o analiză comparativă între două tipuri de baze de date, una relațională (MySQL) și una NoSQL (MongoDB), folosind un set comun de date modelat pentru o aplicație de tip Planner App. Studiul acoperă diferențe de arhitectură, modelare a datelor, limbaje de interogare, consistență, performanță, toleranță la partiționare.

### Structură repository
- Documentația proiectului se găsește în fișierul *RaportTehnic.pdf*
- Diagramele se află în format jpeg, în folderul *diagrams*
- Codul pentru exemplificarea modelului ACID se găsește în fișierul *ACIDscripts.ipynb*
- Simulările pentru node failure se află în folderele *node_failure_mongodb*, respectiv *node_failure_mysql*
- Interogările pentru exericițiul 3 se găsesc în folderul *query_performance*

## System Architecture
Arhitectura sistemului este bazată pe două componente principale de stocare a datelor:
- o bază de date relațională MySQL
- o bază de date NoSQL MongoDB

Aplicația de test este implementată în Python și se conectează la ambele sisteme pentru a rula interogări simple și agregate, colectând metrici de performanță.

MongoDB este rulat într-un cluster Atlas, iar MySQL într-un serviciu cloud gestionat, Aiven. Acest lucru a fost ales pentru flexibilitatea mediului de lucru. 

## Data Model
Dataset-ul simulează o aplicație de tip Planner App și conține entități precum:
- User
- Profile
- Project
- Task
- Comment

În MySQL, datele sunt modelate folosind tabele normalizate și relații prin chei primare și chei străine (ex: user–profile one-to-one, project–task one-to-many).
<img width="2104" height="494" alt="image" src="https://github.com/user-attachments/assets/9274b6bf-025d-4043-ade8-87518f1b8479" />

În MongoDB, datele sunt organizate în colecții, folosind documente BSON. Relațiile one-to-one sunt modelate prin documente înglobate (embedded), iar relațiile one-to-many prin referințe între documente.
<img width="2712" height="594" alt="image" src="https://github.com/user-attachments/assets/b2e44640-104b-4395-9bfc-5b9c1311d68d" />

## Software and Hardware Configurations

Limbaj de programare: Python, SQL, Mongo Query Language
- MySQL Aiven service
- MySQL Workbench / TablePlus
- MongoDB Atlas/ Compass
- Librarii Python: mysql.connector, pymongo
- Docker 

Conectarea la bazele de date se face prin variabile de mediu definite într-un fișier .env.

În cadrul acestui proiect nu a fost utilizată o mașină virtuală. Bazele de date sunt rulate ca servicii cloud gestionate.

## Tool versions

Database Server : mysql Ver 8.0.42 for Win64 on x86_64 (MySQL Community Server - GPL)

Client GUI : MySQL Workbench 8.0.41

MongoDB Server: 8.0.17 (in Cloud)

MongoDB Compass: 1.48.2 (local pe Windows)

Docker version 28.5.1

Docker Compose version v2.40.2

#### Specificatiile instantei de cloud utilizate pentru baza de date MySQL

Node Specification: 1 vCPU (Virtual CPU).

Memory (RAM): 1 GB.

Storage: 1 GB (cu o rata de utilizare de ~29%). 

Hosting: Managed Cloud Instance (Aiven).

## Relevant Code Snippets

În cadrul exercițiului 3, măsurarea performanței a fost realizată prin cronometrarea timpului de execuție utilizând funcții ajutătoare ce calculează timpul de răspuns in milisecunde. Mai jos sunt atașate fragmentele de cod relevante. 

### Măsurarea timpului de execuție în MySQL
```
def time_query(cursor, query, description=""):
    start = time.time()
    cursor.execute(query)
    if cursor.with_rows:
        results = cursor.fetchall()
    else: 
        results = None
    end = time.time()

    elapsed = (end - start) * 1000  # ms
    print(f"{description} -> {elapsed:.2f} ms")
    return results, elapsed
```
<img width="2702" height="948" alt="image" src="https://github.com/user-attachments/assets/e3bf9a34-a476-4847-b6d4-07b8f200b92a" />


### Măsurarea timpului de execuție în MongoDB
```
def time_query(collection, query, projection=None):
    start = time.time()
    cursor = collection.find(query,projection)
    results = list(cursor)  
    elapsed = (time.time() - start) * 1000 
    print(f"Query: {elapsed:.2f}ms ({len(results)} documents)")
    return results, elapsed
```
<img width="2762" height="1538" alt="image" src="https://github.com/user-attachments/assets/73dc1b69-c5f8-4666-ad5d-de8726f0596d" />


### Explain in MySQL/Mongo DB
Pe lângă metricile de performanta, am analizat si planurile de execuție pentru a înțelege modul in care fiecare sistem procesează interogările. In MySQL, acest lucru a fost analizat cu ajutorul comenzilor EXPLAIN si EXPLAIN ANALYZE. In MongoDB am folosit metoda explain().

<img width="2208" height="730" alt="image" src="https://github.com/user-attachments/assets/7f70e854-1e5b-4bd1-b206-9fdb4fb3e20c" />
<img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/0ab4d7cd-d7a9-4e3b-a112-4c68ba525e02" />
<img width="250" height="300" alt="image" src="https://github.com/user-attachments/assets/2e1f0cce-77ef-4bab-a3b3-461f22d47466" />


## Video demonstrations:

Vizualizarea distributiei datelor în Cluster (Demo Video): 
https://drive.google.com/file/d/1xBKtI8pzAkvoTLOy-qaff_PLcOfZCec1/view?usp=sharing

Executia codului:
https://drive.google.com/file/d/1sOpfu36Vm1Hnvr5rPEmVClOdqNu15ZTd/view?usp=sharing
