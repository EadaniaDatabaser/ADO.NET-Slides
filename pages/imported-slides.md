---
theme: default
title: Databaser – ADO.NET
layout: cover
---

# Databaser
## ADO.NET og databaseadgang fra C#

Fra SQL i DB Browser til databaseoperationer i vores egne applikationer

---
layout: default
---

# Fra SQL til en applikation

Vi har implementeret RealmQuest som en relationel database og arbejdet med SQL i DB Browser.

Vi kan nu:

- Oprette tabeller og definere keys og constraints.
- Indsætte, fremsøge, opdatere og slette data.
- Kombinere information fra flere tabeller med JOIN.

Næste skridt er at udføre disse operationer fra vores C#-kode.

Databasen og SQL-sproget er de samme. Vi ændrer måden, vi kommunikerer med databasen på.

---

# Dagens mål

Vi skal kunne forbinde en C#-applikation til vores SQLite-database.

Vi arbejder med at:

- Oprette og åbne en databaseforbindelse.
- Udføre SQL-statements fra C#.
- Læse resultater og omsætte dem til objekter.
- Bruge parametre til at sende værdier til databasen.
- Samle databaseadgangen i et Repository.

Vi tager udgangspunkt i den eksisterende RealmQuest-database.

---

# Hvad er ADO.NET?

ADO.NET er en samling af klasser og interfaces i .NET til at arbejde med data og relationelle databaser.

Databaseadgangen sker gennem en **provider**, som understøtter det konkrete databasesystem.

En provider stiller blandt andet klasser til rådighed til at:

- Etablere en forbindelse til databasen.
- Udføre SQL-statements.
- Læse resultater fra forespørgsler.
- Håndtere transaktioner.

Til SQLite anvender vi **Microsoft.Data.Sqlite**.

---

# Fra DB Browser til C#

I DB Browser skriver vi SQL og undersøger resultatet manuelt.

I en C#-applikation skal vores kode udføre de samme trin:

| Trin | Applikationens ansvar |
|---|---|
| 1 | Åbne en forbindelse til databasefilen |
| 2 | Oprette en kommando med et SQL-statement |
| 3 | Udføre kommandoen |
| 4 | Behandle resultatet, hvis der er et |
| 5 | Frigive forbindelsen og øvrige ressourcer |

SQLite udfører stadig SQL og håndhæver databasens constraints.

Vores C#-kode bestemmer, hvornår operationerne udføres, og hvordan resultaterne bruges.