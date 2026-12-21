# Databaseprogrammering – Udviklingsstatus

## Ændret undervisningsplan

Der er nu tre undervisningsdage i uge 2.

Det tidligere planlagte projekt gennemføres ikke umiddelbart efter databaseundervisningen. De studerende skal først have IT og forretningsudvikling, derefter påskeferie og efterfølgende projekt.

Den ekstra undervisningsdag anvendes til ORM, Entity Framework Core og perspektivering.

De studerende må selv vælge mellem ADO.NET og EF Core til projektet.

## Dag 1 – Grundlæggende databaseprogrammering

Status: Udarbejdet.

- ADO.NET
- SQLite
- Connection Strings
- Connections
- Commands
- SQL Parameters
- ExecuteReader
- ExecuteScalar
- ExecuteNonQuery
- CRUD
- Data Mapping
- Øvelser med RealmQuest

## Dag 2 – Avanceret ADO.NET og applikationsarkitektur

### Færdigt

Cirka slide 1–48 er udarbejdet.

- Relational Data Mapping
- Mapping af relationer
- Transactions
- Commit og Rollback
- ACID
- Transactions direkte i SQL
- Begrænsninger ved samlet SQL-udførelse
- Transactions i ADO.NET
- Implementering af SellItem
- Sammenligning af SQL Batch og applikationsstyrede Transactions
- Connection Lifetime
- Connection Ownership
- Connection Pooling
- Øvelse 1

### Repository Pattern, Interfaces, DI og MonoGame

Status: Slides udarbejdet efter den godkendte progression.

#### 1. Repository Pattern

- Genbesøg omdøbning af en spillerprofil og de kendte CRUD-metoder i Program.cs
- Visualisér blandede ansvarsområder, og introducér Separation of Concerns
- SRP, Encapsulation og Abstraction
- Adskillelse af Data Access og Business Logic
- Repository kontra databasetabel
- Implementering af en konkret SqlitePlayerRepository før interfacet
- Genbrug af CRUD fra dag 1
- Genbrug af Data Mapping og Connection Management
- Refactoring af Program.cs
- Brug Magic Move til at vise flytningen af databasekoden

#### 2. Interfaces og Dependency Injection

- Vis behovet for at kunne udvikle uden SQLite, før IPlayerRepository introduceres
- Dependency Inversion
- Constructor Injection som hovedeksempel for obligatoriske afhængigheder
- Method Injection og Property Injection til sammenligning
- Udskiftelige implementations
- InMemoryPlayerRepository
- Ingen DI Container nødvendig

#### 3. Praktisk afprøvning

- Verificér brugerhandlingen i konsollen med InMemory og SQLite
- Forklar forskellen på at afprøve brugerhandlingen med InMemory og at kontrollere databaseadgangen med SQLite
- Vis, at interfacet håndhæver signaturer, mens adfærd og constraints skal verificeres særskilt
- Kontrollér eksplicit Update ved at slå spilleren op før og efter kaldet
- Nævn Unit Tests og Integration Tests kort som senere automatisering. Gennemfør afprøvningen i konsollen.

#### 4. Integration med MonoGame

- Sammenlign Program.cs og GameWorld som steder, hvor afhængighederne samles
- Genbrug den samme PlayerService og Repository-kode til spillerdata
- Vis Constructor Injection i PlayerManager
- Skeln mellem Game State i hukommelsen og Persistent State i databasen
- Placér opslag og gemning ved relevante handlinger i Game Loop
- Introducer DTO senere, når spillerlisten har brug for et udsnit af Player

#### 5. Øvelse 2 – Refactoring

- Refactor CRUD, GetPlayerWithCharacters, GetInventory og SellItem
- Afgræns Repository og Interface efter spillerprofiler og inventory
- Saml implementationerne ved opstart, og anvend Constructor Injection i PlayerService
- Afprøv spillerhandlingerne med SQLite som kerneopgave. Udvid InMemory med relaterede objekter som valgfri opgave og bevar eksplicit Update.
- Verificér relationel mapping, vellykket salg og Rollback mod SQLite.
- Valgfri integration med MonoGame

Dag 2 slutter med den praktiske øvelse. ORM, EF Core, databaseperspektivering og Client-Server Architecture behandles på dag 3.

## Dag 3 – ORM, EF Core og perspektivering

Status: Forsiden, ORM-introduktionen og de første EF Core-gennemgange er udarbejdet. Code First-opslaget bruger EnsureCreated og HasData i en separat demofil. Derefter genbruges modellen og Find mod en eksisterende RealmQuest-fil. Scaffolding perspektiveres til en eksisterende database med mange tabeller og uden EF-model. Relationel indlæsning, LINQ, Migrations og Repository-integration behandles i senere blokke.

Følgende er et foreløbigt forslag til indhold. Rækkefølge og omfang skal diskuteres med underviseren.

### 1. Motivation for ORM

- Gentag manuel Data Mapping
- Identificer Boilerplate Code
- Object-Relational Impedance Mismatch
- ORM kontra Micro-ORM
- ADO.NET, Dapper og Entity Framework Core
- Fordele, ulemper og tradeoffs

### 2. Introduktion til EF Core

- Installation af NuGet Packages
- DbContext
- DbSet
- Entity Classes
- Entity Configuration
- Mapping mellem Classes og Tables
- SQLite Provider
- DbContext Lifetime

### 3. CRUD med EF Core

- Create
- Read
- Update
- Delete
- SaveChanges
- Change Tracking
- Sammenligning med ADO.NET

### 4. LINQ og Queries

- Where
- FirstOrDefault
- ToList
- Select
- OrderBy
- Oversættelse fra LINQ til SQL
- Deferred Execution
- Genereret SQL

### 5. Relationships

- Navigation Properties
- Primary Keys og Foreign Keys
- One-to-Many
- Many-to-Many
- Join Entities med ekstra attributter
- Include og ThenInclude
- Eager Loading
- N+1 Query Problem

### 6. Transactions og Persistence

- SaveChanges og implicitte Transactions
- Eksplicitte Transactions
- Sammenligning med ADO.NET
- Tracking kontra No Tracking
- Databaseoperationer og DbContext Lifetime

### 7. Database Schema og Migrations

- Eksisterende database kontra genereret database
- Database First kontra Code First
- Fluent API og Data Annotations
- Migrations
- Ændring af Database Schema

### 8. EF Core og applikationsarkitektur

- Integration med eksisterende Repository Pattern
- DbContext og DbSet som eksisterende abstraktioner
- Hvornår et yderligere Repository giver mening
- Integration med MonoGame
- Sammenligning af ADO.NET og EF Core i samme arkitektur

### 9. Øvelse – EF Core

- Anvend RealmQuest
- Konfigurer EF Core med SQLite
- Implementer CRUD
- Indlæs relaterede Entities
- Implementer en Transaction
- Sammenlign implementationen med ADO.NET
- Forklar, hvad EF Core håndterer, og hvor ADO.NET giver mere direkte kontrol

### 10. Perspektivering – Databaser

- Byg på de studerendes grundviden. Brug kendte databaseproblemer til at introducere nye begreber og lade dem begrunde deres egne valg.
- Views
- Triggers
- Stored Procedures
- Indexes
- Query Performance
- Lokal databasefil kontra databaseserver
- Eventuelt kort perspektivering til NoSQL

### 11. Client-Server Architecture

- Flere brugere på forskellige maskiner
- Direkte databaseadgang kontra API
- Multiplayer og traditionelle applikationer
- Authentication og Authorization
- Server-side Business Logic
- Beskyttelse af database og Credentials
- Authoritative Game Server
- Client → API → Business Logic → Repository → Database

### 12. Opsummering og faglig refleksion

- Sammenlign ADO.NET og EF Core ud fra, hvad udvikleren selv håndterer
- Spørg, hvordan ændrede behov påvirker et databasevalg, fx mange gentagne opslag eller deling af data mellem flere brugere
- Brug velkendte eksempler til at sætte de nye begreber i sammenhæng

## Kvalitetssikring

- Kontrollér faglig konsistens mellem undervisningsdagene.
- Kontrollér Overflow.
- Kontrollér Code Highlighting.
- Kontrollér Animationer.
- Kontrollér Slidev Build.
- Kontrollér PDF Export.
- Fjern midlertidige TODO-slides inden publicering.

## Pædagogisk progression og undervisningsflow

Slides skal være undervisningsmateriale og ikke blot teknisk dokumentation af en færdig implementation.

Ved introduktion af et nyt koncept skal følgende progression som udgangspunkt anvendes:

1. Genbesøg en kendt situation eller implementation.
2. Identificer og visualiser et konkret problem.
3. Forklar konsekvenserne af problemet.
4. Introducer det nye koncept som en løsning.
5. Visualiser, hvordan løsningen fungerer.
6. Implementer løsningen gradvist.
7. Sammenlign før og efter.
8. Opsummer, hvad konceptet giver os.

Undgå at introducere en løsning, før de studerende forstår problemet, den løser.

Undgå at introducere fagtermer, Interfaces, arkitekturmønstre eller klasser, før deres relevans er forklaret.

### Introduktion af flere relaterede koncepter

Når flere koncepter bygger oven på hinanden, skal de introduceres separat.

Eksempelvis:

- Introducer Repository Pattern som løsning på blandede ansvarsområder.
- Implementer først et konkret Repository uden Interface.
- Vis derefter problemet ved afhængighed af en konkret implementation.
- Introducer Interfaces som løsning på dette problem.
- Introducer Dependency Injection som en måde at håndtere afhængigheder på.
- Demonstrer derefter, hvordan dette understøtter Testability.

Undgå at præsentere den endelige arkitektur, inden de enkelte koncepter er introduceret.

### Genbrug af tidligere undervisningsindhold

De studerende har allerede gennemgået CRUD, SQL Parameters, Data Mapping, Transactions og Connection Management.

Når tidligere kode genbruges, skal fokus være på det nye læringsmål.

Gentag ikke detaljerede forklaringer af tidligere gennemgået kode, medmindre det er nødvendigt for at forstå det nye koncept.

Ved Refactoring skal det fremgå tydeligt:

- Hvilken kode der eksisterede før.
- Hvilken kode der flyttes eller ændres.
- Hvilken funktionalitet der bevares.
- Hvilket arkitektonisk problem ændringen løser.

### Visuel formidling

Det er ikke tilstrækkeligt at efterligne eksisterende farver, bokse og layouts.

Anvend aktivt visuelle modeller til at forklare faglige sammenhænge:

- Arkitekturdiagrammer til ansvarsområder og afhængigheder.
- Data Flow til sammenhænge mellem applikation, objekter og database.
- Magic Move til Refactoring og ændringer af kode.
- V-mark til at forbinde kode med konkrete data eller komponenter.
- V-motion til relevante bevægelser og processer.
- Code Highlighting synkroniseret med forklaringer.
- Før/efter-sammenligninger til arkitektoniske forbedringer.

Animationer skal understøtte forståelsen og må ikke blot være dekorative.

Variér mellem konceptuelle slides, diagrammer, kodeeksempler, sammenligninger og opsummeringer. Undgå lange sekvenser af slides med identiske kode- og tekstlayouts.

### Planlægning af undervisningssektioner

Inden en ny sektion implementeres, skal der udarbejdes en slideplan, som beskriver:

- Slidets titel.
- Slidets læringsformål.
- Sammenhængen med det foregående slide.
- Hvilket nyt koncept der introduceres.
- Eventuelle visualiseringer og animationer.
- Hvordan slidet forbereder det næste slide.

Afvent underviserens godkendelse af progressionen, inden sektionen implementeres.

Læs tidligere godkendte undervisningssektioner som reference for både visuel stil og pædagogisk progression. Transactions-afsnittet på dag 2 er et godt eksempel på den ønskede problemorienterede undervisningsform.

# Dag 3 – ORM, Entity Framework Core og perspektivering

## 1. Kontekst og undervisningsramme

Undervisningen er en del af databaseforløbet på Datamatikeruddannelsens 2. semester ved Erhvervsakademi Dania.

De studerende arbejder primært med C# og MonoGame, men undervisningens kodeeksempler anvender hovedsageligt Console Applications for at holde fokus på databaseprogrammering og applikationsarkitektur.

Databaseprogrammeringen er fordelt over tre undervisningsdage:

- Dag 1: Grundlæggende databaseprogrammering med ADO.NET.
- Dag 2: Relational Data Mapping, Transactions og applikationsarkitektur.
- Dag 3: ORM, Entity Framework Core og perspektivering.

Efter databaseforløbet følger undervisning i IT og forretningsudvikling, påskeferien og derefter semesterprojektet.

De studerende må selv vælge, om de vil anvende ADO.NET eller EF Core i semesterprojektet. Begge teknologier betragtes som fagligt acceptable valg.

Formålet er ikke at erstatte ADO.NET med EF Core, men at give de studerende forståelse for forskellige abstraktionsniveauer inden for databaseprogrammering og gøre dem i stand til at træffe et begrundet teknologivalg.

## 2. Forudsætninger fra dag 1 og 2

De studerende har allerede arbejdet med:

### Databaser og SQL

- Conceptual Data Models og ER-diagrammer.
- Logical Data Models.
- Relationelle databaser.
- Primary Keys og Foreign Keys.
- Constraints.
- Normalisering.
- SQL DDL og DML.
- CRUD.
- JOINs.
- SQLite.

### ADO.NET

- Microsoft.Data.Sqlite.
- Connection Strings.
- Connections og Commands.
- Parameterized Queries.
- ExecuteReader, ExecuteScalar og ExecuteNonQuery.
- Data Mapping.
- Resource Management med using.
- Error Handling.
- Connection Lifetime.
- Connection Ownership.
- Connection Pooling.

### Relational Data Mapping

- Object Models og Object Graphs.
- Navigation Properties.
- One-to-Many-relationer.
- Many-to-Many-relationer.
- Separate Queries kontra JOINs.
- Gentagne værdier i Result Sets.
- Objektidentitet.
- Håndtering af manglende relationer og NULL.
- Manuel mapping af relationelle data til C#-objekter.
- Object-Relational Impedance Mismatch.

### Transactions

- Sammenhængende databaseoperationer.
- Commit og Rollback.
- ACID.
- Transactions i SQL.
- Transactions gennem ADO.NET.
- Kontrol af affected rows.
- Koordinering af flere Commands.
- Implementering af SellItem i RealmQuest.

### Applikationsarkitektur

- Repository Pattern.
- Separation of Concerns.
- Single Responsibility Principle.
- Encapsulation.
- Abstraction.
- Interfaces.
- Udskiftelige implementations.
- InMemoryRepository.
- Reference Types og kopiering af objekter.
- Service Layer.
- Dependency Injection.
- Constructor Injection.
- Dependency Inversion Principle.
- Testability.
- Unit Tests kontra Integration Tests.
- Integration med MonoGame.

Disse emner skal genbruges aktivt på dag 3, men skal ikke gennemgås fra begyndelsen igen.

Læs de eksisterende slides fra dag 1 og 2, inden der implementeres nye slides. Kontrollér de konkrete klassenavne, metodesignaturer, datamodeller og kodeeksempler.

## 3. Overordnede læringsmål for dag 3

Efter undervisningen skal de studerende kunne:

- Forklare formålet med Object-Relational Mapping.
- Forklare forskellen mellem ADO.NET, Micro-ORMs og ORMs.
- Forklare centrale koncepter i EF Core.
- Konfigurere EF Core med SQLite.
- Oprette en database ud fra en eksisterende logisk datamodel.
- Forklare forskellen mellem Code First og Database First.
- Anvende Migrations til at oprette og ændre et Database Schema.
- Anvende grundlæggende LINQ og Lambda Expressions.
- Udføre CRUD-operationer med EF Core.
- Forklare Change Tracking og SaveChanges.
- Indlæse relationelle data gennem EF Core.
- Forklare, hvordan LINQ Queries oversættes til SQL.
- Forklare grundlæggende performanceforskelle mellem ADO.NET og EF Core.
- Forklare implicitte og eksplicitte Transactions i EF Core.
- Implementere et eksisterende Repository Interface med EF Core.
- Genbruge eksisterende Business Logic og applikationsarkitektur.
- Træffe et begrundet valg mellem ADO.NET og EF Core.
- Perspektivere til andre databasefunktioner, databasetyper og systemarkitekturer.

## 4. Centrale faglige beslutninger

### 4.1 RealmQuest som gennemgående case

RealmQuest genbruges gennem hele undervisningsdagen.

De studerende kender allerede datamodellen, domænet, databaseoperationerne og applikationsarkitekturen.

Anvend derfor eksisterende koncepter såsom:

- Player.
- Character.
- ItemType.
- CharacterItem.
- Inventory.
- Gold.
- SellItem.
- PlayerEmailService.
- IPlayerRepository.

Kontrollér de præcise navne og strukturer i det eksisterende undervisningsmateriale.

Undgå at introducere en ny case alene for at demonstrere EF Core.

### 4.2 EF Core som alternativ Repository-implementation

Den gennemgående arkitektoniske fortælling på dag 3 er, at vi tilføjer en ny Data Access-implementation til den arkitektur, vi etablerede på dag 2.

Vi har allerede arbejdet med:

- En konkret Repository-implementation med ADO.NET.
- Et Repository Interface.
- En InMemory-implementation.
- Business Logic, der afhænger af interfacet.
- Dependency Injection.

Vi tilføjer nu en EF Core-implementation af det eksisterende Interface.

Den ønskede arkitektur er:

    Application / MonoGame
              |
        Business Logic
              |
       IPlayerRepository
              |
       -------------------
       |        |        |
    ADO.NET  EF Core  InMemory

ADO.NET og EF Core anvender SQLite som database.

InMemory anvender objekter og samlinger i hukommelsen.

Den centrale pointe er, at vi kan ændre vores Data Access-teknologi uden nødvendigvis at ændre vores Business Logic.

Dette skal demonstreres konkret gennem kode og ikke blot beskrives teoretisk.

EF Core introduceres dog først gennem direkte anvendelse af DbContext og DbSet. De studerende skal forstå selve teknologien, inden den placeres bag et Repository Interface.

### 4.3 Code First som primær tilgang

Vi genbruger RealmQuests eksisterende logiske datamodel, men ikke nødvendigvis den eksisterende fysiske SQLite-database.

Den primære implementation på dag 3 anvender Code First.

Vi tager udgangspunkt i den kendte datamodel og implementerer den gennem:

- Entity Classes.
- DbContext.
- Conventions.
- Data Annotations.
- Fluent API.
- Migrations.

EF Core anvendes derefter til at oprette en ny SQLite-database.

Det skal fremgå tydeligt, at EF Core ikke erstatter databasemodellering.

Den overordnede udviklingsproces er fortsat:

    Requirements
         |
    Conceptual Data Model
         |
    Logical Data Model
         |
    Entity Classes og EF Core Configuration
         |
    Migrations
         |
    Physical Database

De studerende skal kunne genkende sammenhængen med deres tidligere arbejde med ER-diagrammer, logiske datamodeller og SQL DDL.

### 4.4 Database First skal også demonstreres

Database First er en relevant alternativ tilgang, når der allerede eksisterer en database.

Demonstrer forskellen mellem:

- At oprette en database ud fra en EF Core-model.
- At generere en EF Core-model ud fra et eksisterende databaseskema.

Introducer Reverse Engineering og Scaffolding.

Vis gerne, hvordan den eksisterende RealmQuest-database kan anvendes som udgangspunkt for Scaffolding af Entity Classes og DbContext.

Den genererede implementation behøver ikke anvendes i resten af undervisningen.

Det er vigtigt at forklare, at valget mellem Code First og Database First primært handler om, hvad der er udgangspunktet, og hvordan databaseskemaet og modellen vedligeholdes.

Det er ikke et krav, at man anvender Scaffolding, blot fordi en database allerede eksisterer. En eksisterende database kan også mappes manuelt.

### 4.5 LINQ skal introduceres som et selvstændigt koncept

Det må ikke antages, at de studerende allerede kender LINQ.

LINQ skal derfor introduceres gennem almindelige C#-samlinger, inden det anvendes med EF Core.

Gennemgå:

- Formålet med LINQ.
- Lambda Expressions.
- Parameteren i en Lambda Expression.
- Returnering af en værdi eller betingelse.
- Method Syntax.
- Chaining af operationer.
- Filtrering.
- Sortering.
- Projection.
- Materialization.

Tag udgangspunkt i kendte C#-konstruktioner såsom foreach, if og List.

Vis eksempelvis, hvordan manuel filtrering af en List<Player> kan omskrives til LINQ.

Anvend relevante animationer og Magic Move til at demonstrere omskrivningen.

Centrale LINQ-metoder:

- Where.
- FirstOrDefault.
- ToList.
- Select.
- OrderBy.
- OrderByDescending.
- Any.
- Count.

Method Syntax anvendes som den primære tilgang.

Query Syntax kan nævnes som et alternativ, men skal ikke gennemgås i samme detaljeringsgrad.

Efter introduktionen til LINQ to Objects vises tilsvarende queries gennem EF Core.

Forklar forskellen mellem:

- LINQ-operationer på objekter i hukommelsen.
- LINQ Queries, der oversættes til SQL.
- IEnumerable<T>.
- IQueryable<T>.
- Deferred Execution.
- Tidspunktet for udførelse af en databasequery.

IEnumerable og IQueryable skal forklares på et niveau, der understøtter praktisk anvendelse. Undgå en omfattende gennemgang af Expression Trees og LINQ-providerens interne implementation.

### 4.6 Performance og tradeoffs

EF Core må ikke fremstilles som en entydig forbedring af ADO.NET.

EF Core kan reducere mængden af kode og udviklingsarbejde betydeligt, men introducerer også yderligere framework-overhead.

ADO.NET med direkte SQL kan i nogle situationer udføre den samme operation hurtigere.

Gennemgå forskellen mellem:

- Udviklingsproduktivitet.
- Vedligeholdelse.
- Abstraktionsniveau.
- Kontrol over SQL.
- Runtime Performance.
- Hukommelsesforbrug.

Forklar relevante kilder til overhead:

- Oversættelse af LINQ til SQL.
- Materialization af Entities.
- Change Tracking.
- Identity Resolution.
- Indlæsning af relationelle data.
- Unødvendige databasequeries.
- Unødvendig indlæsning af kolonner og rækker.

Introducer relevante optimeringsmuligheder:

- AsNoTracking.
- Projection gennem Select.
- Filtrering i databasen frem for i hukommelsen.
- Begrænsning af indlæste data.
- Undgåelse af N+1 Query Problem.
- Inspektion af genereret SQL.

Vis gerne ToQueryString og eventuelt logging af udførte SQL-kommandoer.

Det skal fremgå, at en effektiv EF Core-query kan være hurtigere end en dårligt implementeret ADO.NET-query.

Performance afhænger blandt andet af queryens udformning, datamængden, databaseindekser, tracking og antallet af databaseoperationer.

En mindre performance-demonstration kan anvendes, hvis den har et klart pædagogisk formål. Undgå opdigtede benchmarkresultater eller universelle påstande om, hvor meget langsommere EF Core er.

## 5. Undervisningsstruktur

Undervisningsdagen opdeles i tre blokke:

1. Grundlæggende ORM og EF Core.
2. Relational Data Mapping, Transactions og applikationsarkitektur med EF Core.
3. Perspektivering og projektforberedelse.

Der placeres en praktisk øvelse efter hver af de første to blokke.

Der placeres ikke en øvelse efter perspektiveringen.

---

# Blok 1 – Grundlæggende ORM og EF Core

## 6. Introduktion og repetition

Genbesøg de centrale resultater fra dag 1 og 2.

Vis den eksisterende RealmQuest-arkitektur.

Genbesøg:

- Manuel SQL.
- Parameter Binding.
- Data Mapping.
- Relational Data Mapping.
- Repository Pattern.
- Udskiftelige implementations.

Introducer dagens mål om at tilføje en ny Repository-implementation med en anden Data Access-teknologi.

Vis gerne den eksisterende arkitektur, hvor pladsen til den nye implementation endnu ikke er udfyldt.

## 7. Motivation for ORM

Start med problemer, de studerende allerede har oplevet.

Genbesøg eksempelvis:

- Manuel mapping af Player.
- Manuel mapping af Player og Characters.
- Gentagne SQL Statements.
- Gentagen Parameter Binding.
- Håndtering af NULL.
- Håndtering af objektidentitet.
- Mængden af databasekode i Repository-klasserne.

Forklar Object-Relational Impedance Mismatch.

Introducer derefter Object-Relational Mapping som en måde at håndtere forskellene mellem relationelle data og objektorienterede modeller.

Forklar, hvilke opgaver et ORM kan automatisere, og hvilke opgaver udvikleren fortsat har ansvar for.

## 8. Abstraktionsniveauer inden for databaseprogrammering

Sammenlign:

- Direkte SQL og ADO.NET.
- Micro-ORM.
- ORM.

Anvend ADO.NET, Dapper og EF Core som konkrete eksempler.

Dapper skal kun introduceres som perspektivering. Der skal ikke gennemføres et selvstændigt Dapper-forløb.

Visualiser forskellene i:

- SQL-kontrol.
- Data Mapping.
- Change Tracking.
- Relationer.
- Abstraktionsniveau.
- Mængden af kode.
- Udviklingsproduktivitet.
- Potentiel runtime-overhead.

## 9. Introduktion til Entity Framework Core

Gennemgå:

- Hvad EF Core er.
- Database Providers.
- SQLite Provider.
- Installation af relevante NuGet Packages.
- Entity Classes.
- DbContext.
- DbSet.
- Connection String.
- Konfiguration.

Anvend den relevante EF Core-version til projektets eksisterende .NET-version. Kontrollér versionskompatibilitet og de nødvendige værktøjer.

Visualiser sammenhængen mellem:

    Application
         |
      DbContext
         |
       EF Core
         |
    SQLite Provider
         |
      Database

Det skal være tydeligt, at EF Core stadig arbejder med en relationel database og genererer SQL.

Forklar DbContext som en arbejdsramme for databaseoperationer og håndtering af Entities.

Forklar DbSet som adgang til en samling af Entities af en bestemt type, som blandt andet kan anvendes til Queries, Add og Remove.

## 10. Code First og Database First

Introducer de to tilgange som løsninger på forskellige udgangspunkter.

Vis den eksisterende RealmQuest-datamodel.

Demonstrer, hvordan datamodellen repræsenteres gennem Entity Classes og EF Core Configuration.

Gennemgå:

- Conventions.
- Data Annotations.
- Fluent API.
- Primary Keys.
- Foreign Keys.
- Table Names.
- Column Names.
- Constraints.
- Required og Optional Properties.

Anvend Conventions, hvor de giver mening, og vis eksplicit konfiguration, hvor den eksisterende datamodel kræver det.

Undgå at lade EF Core generere et skema, som utilsigtet afviger fra de faglige regler i RealmQuest.

Vis Database First og Scaffolding som alternativ tilgang.

## 11. Migrations og Database Schema

Introducer problemet med at oprette og vedligeholde databaseskemaet.

Genbesøg den manuelle SQL DDL fra tidligere undervisning.

Forklar:

- Initial Migration.
- Oprettelse af database.
- Ændring af Entity Classes og konfiguration.
- Oprettelse af en ny Migration.
- Opdatering af databasen.
- Migration History.
- Genererede databaseændringer.

Vis de relevante dotnet ef-kommandoer.

Visualiser eksempelvis:

    Entity Model v1
          |
      Migration 1
          |
      Database v1

    Entity Model v2
          |
      Migration 2
          |
      Database v2

Det skal fremgå, at ændringer i en C#-klasse ikke automatisk ændrer en eksisterende database.

Forklar også, at genererede Migrations bør gennemgås, inden de anvendes på eksisterende data.

Undgå en omfattende gennemgang af produktionsdeployment, komplekse migrationsstrategier og databaseadministration.

## 12. Introduktion til LINQ

Start med almindelige C#-samlinger.

Anvend Player-objekter fra RealmQuest.

Vis eksempelvis:

- Filtrering gennem foreach og if.
- Omskrivning til Where.
- Lambda Expressions.
- Sortering gennem OrderBy.
- Kombination af flere LINQ-metoder.
- Projection gennem Select.
- Materialization gennem ToList.
- FirstOrDefault.
- Any og Count.

Visualiser, hvordan en samling af objekter ændres gennem de enkelte operationer.

Anvend gerne progressive visualiseringer, hvor objekter filtreres, sorteres eller transformeres.

Overgå derefter til LINQ Queries gennem EF Core.

Vis, at næsten identisk C#-syntaks kan medføre forskellige former for udførelse.

## 13. CRUD med EF Core

Genbrug CRUD-operationerne fra dag 1.

Sammenlign ADO.NET og EF Core.

### Create

- Oprettelse af Entity.
- Add.
- SaveChanges.
- Generering og håndtering af Primary Key.

### Read

- DbSet.
- LINQ Queries.
- FirstOrDefault.
- Where.
- ToList.

### Update

- Indlæsning af Entity.
- Ændring af properties.
- Change Tracking.
- SaveChanges.

### Delete

- Indlæsning af Entity.
- Remove.
- SaveChanges.

### Change Tracking

Introducer Entity States på et passende niveau:

- Detached.
- Unchanged.
- Added.
- Modified.
- Deleted.

Visualiser forskellen mellem:

- Ændring af et objekt i hukommelsen.
- Registrering af ændringen i DbContext.
- Udførelse af SQL ved SaveChanges.
- Persistente ændringer i databasen.

Genbesøg diskussionen om eksplicit Update fra dag 2.

Det skal være tydeligt, at Change Tracking ikke betyder, at alle ændringer automatisk gemmes i databasen.

## 14. Øvelse 1 – Fra datamodel til EF Core

Formålet med øvelsen er at forstå EF Core isoleret, inden teknologien integreres i den eksisterende Repository-arkitektur.

De studerende skal som udgangspunkt:

1. Oprette et nyt Console Application-projekt.
2. Installere relevante EF Core Packages.
3. Genbruge relevante dele af RealmQuests kendte datamodel.
4. Implementere Player og Character som Entities.
5. Implementere og konfigurere DbContext.
6. Oprette en SQLite-database gennem Migrations.
7. Oprette og indlæse Players.
8. Opdatere og slette Players.
9. Anvende LINQ til filtrering og sortering.
10. Kontrollere ændringerne i databasen.

Afgræns øvelsen, så de studerende ikke skal implementere hele RealmQuest-datamodellen, inden de kan komme videre.

Avanceret relationel mapping og integration med Repository Pattern kommer i næste blok.

Overvej udvidelsesopgaver med yderligere LINQ Queries eller ændring af databaseskemaet gennem en ny Migration.

---

# Blok 2 – Relational Data Mapping og applikationsarkitektur

## 15. Relationships i EF Core

Genbesøg Relational Data Mapping fra dag 2.

Vis, hvordan de relationer, vi tidligere håndterede manuelt, repræsenteres og indlæses gennem EF Core.

Gennemgå:

- Navigation Properties.
- Foreign Key Properties.
- One-to-Many.
- Many-to-Many.
- Join Entities med yderligere attributter.
- Include.
- ThenInclude.
- Eager Loading.
- Explicit Loading.
- Lazy Loading som kort perspektivering.
- Identity Resolution.

RealmQuests Inventory er et relevant eksempel på en Many-to-Many-relation med yderligere attributter såsom Quantity.

Anvend derfor en eksplicit Join Entity, hvor det er nødvendigt.

Sammenlign den manuelle implementation af GetPlayerWithCharacters fra dag 2 med den tilsvarende EF Core-implementation.

Det skal fremgå, at EF Core ikke nødvendigvis indlæser alle relationer automatisk.

Forklar, hvordan den ønskede Object Graph bestemmer, hvilke data der skal indlæses.

## 16. Query Execution

Forklar, hvad der sker, når en LINQ Query anvendes gennem EF Core.

Visualiser eksempelvis:

    LINQ Query
         |
    Query Translation
         |
    SQL Query
         |
      Database
         |
      Result Set
         |
    Materialization
         |
       Entities

Gennemgå:

- IQueryable.
- Deferred Execution.
- Materialization.
- Hvornår en query udføres.
- Gentagen udførelse af samme query.
- Filtrering i databasen kontra i hukommelsen.
- Genereret SQL.

Vis relevante eksempler med ToQueryString.

Undgå at introducere komplekse interne detaljer, som ikke understøtter de praktiske læringsmål.

## 17. Performance

Introducer EF Core Performance som et selvstændigt undervisningsafsnit.

Start med konkrete problemer:

- Indlæsning af alle rækker, inden der filtreres.
- Indlæsning af flere kolonner end nødvendigt.
- Unødvendig Change Tracking.
- Gentagne databasequeries.
- Unødvendig indlæsning af relationer.

Gennemgå derefter relevante løsninger:

- Where før ToList.
- Select og Projection.
- AsNoTracking.
- Bevidst anvendelse af Include.
- Undgåelse af N+1 Queries.

Sammenlign ADO.NET og EF Core med hensyn til:

- Runtime-overhead.
- Kontrol over SQL.
- Data Mapping.
- Change Tracking.
- Udviklingstid.
- Vedligeholdelse.

Forklar, at EF Core generelt introducerer mere frameworkarbejde end en tilsvarende direkte ADO.NET-implementation, men at den faktiske performance afhænger af implementationen og databasen.

De studerende skal ikke vælge teknologi ud fra en antagelse om, at den ene altid er hurtigere eller bedre end den anden.

## 18. Transactions i EF Core

Genbesøg SellItem fra dag 2.

Genbesøg behovet for at gennemføre flere sammenhængende ændringer som én samlet operation.

Gennemgå:

- SaveChanges.
- Implicitte Transactions.
- Eksplicitte Transactions.
- Commit.
- Rollback.
- Flere SaveChanges-kald.
- Sammenhængen mellem Change Tracking og databaseændringer.

Vis, hvordan en samlet ændring af Inventory og Gold kan implementeres med EF Core.

Forklar, hvornår et enkelt SaveChanges-kald er tilstrækkeligt, og hvornår en eksplicit Transaction kan være relevant.

Det skal fremgå, at EF Core ikke automatisk sikrer korrekt Business Logic.

Kontrol af gyldige operationer, salgsværdier, Quantity og andre domæneregler er fortsat udviklerens ansvar.

Genbrug så vidt muligt samme forretningsregler som SellItem-eksemplet fra dag 2.

## 19. DbContext Lifetime og ressourcer

Genbesøg Connection Management fra dag 2.

Forklar forskellen mellem levetiden for en DbContext og levetiden for en fysisk databaseforbindelse.

Gennemgå:

- Oprettelse og frigivelse af DbContext.
- using.
- Kortlivede DbContext-instanser.
- Change Tracking og ophobning af Entities.
- Sammenhængende databaseoperationer.
- Ressourcehåndtering.

Undgå at anbefale én permanent DbContext, der lever gennem hele applikationens eller spillets levetid.

Forklar, at DbContext ikke er thread-safe, uden at introducere praktisk multithreading eller asynkron programmering.

## 20. Repository Pattern med EF Core

Genbesøg den eksisterende Repository-arkitektur fra dag 2.

Implementer en ny Repository-klasse med EF Core, eksempelvis:

    EfCorePlayerRepository : IPlayerRepository

Det eksisterende Interface skal som udgangspunkt bevares.

Kontrollér de faktiske metodesignaturer fra dag 2.

Implementer relevante operationer såsom:

- GetPlayerById.
- GetAllPlayers.
- CreatePlayer.
- UpdatePlayer.
- DeletePlayer.
- Eventuelle eksisterende relationelle opslag.

Genbrug tidligere kode og vis, hvordan ADO.NET-operationerne erstattes af EF Core-operationer.

Anvend gerne Magic Move og før/efter-sammenligninger.

Fokus skal være på forskellen i implementation og ikke på at genintroducere Repository Pattern fra begyndelsen.

Det skal fremgå, at Repository-implementationen har ansvar for DbContext Lifetime og databaseoperationer.

Vær særligt opmærksom på kontrakten for UpdatePlayer. Hvis den eksisterende arkitektur anvender eksplicit Update, skal EF Core-implementationen bevare den forventede adfærd.

Entities, der returneres fra en kortlivet DbContext, kan ikke uden videre forventes fortsat at være tracked.

Undgå at ændre eksisterende Business Logic alene for at tilpasse den til EF Core.

## 21. DbContext kontra Repository Pattern

Forklar, at DbContext og DbSet allerede tilbyder abstraktioner, som minder om Unit of Work og Repository Pattern.

Et yderligere Repository Layer er derfor ikke et universelt krav ved anvendelse af EF Core.

Sammenlign:

- Direkte anvendelse af DbContext.
- Anvendelse af EF Core bag et Repository Interface.

Forklar, hvorfor Repository Pattern giver mening i vores eksisterende RealmQuest-arkitektur:

- Vi har allerede et fælles Interface.
- Vi ønsker udskiftelige implementations.
- Vi ønsker at skjule Data Access-teknologien.
- Vi ønsker at genbruge Business Logic.
- Vi ønsker at bevare eksisterende Testability.

Undgå at præsentere Repository Pattern oven på EF Core som en obligatorisk best practice i alle projekter.

## 22. Udskiftning af Repository-implementation

Vis konkret, hvordan applikationen kan skifte mellem:

- ADO.NET.
- EF Core.
- InMemory.

Visualiser den samlede arkitektur.

Vis, at eksisterende Services fortsat afhænger af IPlayerRepository.

Vis, hvordan valget af implementation kan foretages ved applikationens opstart.

Genbesøg:

- Abstraction.
- Interfaces.
- Dependency Injection.
- Dependency Inversion.
- Separation of Concerns.

Dette er den praktiske demonstration af værdien af det arkitekturarbejde, vi gennemførte på dag 2.

## 23. Testability og MonoGame

Genbesøg de eksisterende tests og MonoGame-eksempler fra dag 2.

Forklar, at Business Logic fortsat kan testes gennem InMemoryRepository.

Forklar forskellen mellem:

- Unit Tests af Business Logic.
- Integration Tests af ADO.NET-implementationen.
- Integration Tests af EF Core-implementationen.

Et fælles Interface betyder ikke automatisk, at alle implementations har identisk adfærd. Databaseconstraints, Transactions og andre egenskaber skal fortsat verificeres.

EF Core-implementationen skal kunne anvendes i MonoGame på samme måde som den eksisterende ADO.NET-implementation.

Genbesøg kort:

- Game State.
- Persistent State.
- Indlæsning og lagring ved relevante spilhandlinger.
- Undgåelse af unødvendige databaseoperationer i hvert frame.

Undgå at genintroducere hele MonoGame-afsnittet fra dag 2.

## 24. Øvelse 2 – Udskiftning af Data Access-teknologi

Formålet er at demonstrere den praktiske værdi af Repository Pattern, Interfaces og Dependency Injection.

De studerende tager udgangspunkt i deres eksisterende arkitektur fra dag 2 og deres EF Core-erfaring fra øvelse 1.

De skal:

1. Genbruge det eksisterende Repository Interface.
2. Implementere EfCorePlayerRepository.
3. Implementere relevante CRUD-operationer gennem EF Core.
4. Bevare den eksisterende Repository-kontrakt.
5. Integrere implementationen i den eksisterende applikation.
6. Skifte mellem ADO.NET, EF Core og InMemory.
7. Kontrollere, at eksisterende Business Logic fortsat fungerer.
8. Reflektere over forskellene mellem de tre implementations.

Det skal være tydeligt, hvilken database den enkelte implementation anvender. Hvis ADO.NET og EF Core anvender forskellige databasefiler, skal de studerende ikke forvente identiske data.

### Mulige udvidelsesopgaver

- Implementer relationelle opslag med Include.
- Implementer Inventory med EF Core.
- Genimplementer SellItem.
- Anvend Transactions.
- Undersøg genereret SQL.
- Undersøg forskellen mellem Tracking og No Tracking.
- Integrer EF Core-implementationen i MonoGame.

De grundlæggende opgaver skal kunne gennemføres uden alle udvidelserne.

---

# Blok 3 – Perspektivering og projektforberedelse

## 25. Formålet med perspektiveringen

Perspektiveringen afslutter hele databaseforløbet.

Emnerne skal primært gennemgås på videns- og forståelsesniveau.

De studerende skal kende mulighederne og forstå, hvornår de kan være relevante, men skal ikke nødvendigvis kunne implementere dem efter undervisningen.

Der kommer ikke en praktisk øvelse efter perspektiveringen.

## 26. Views

Forklar:

- Hvad et View er.
- Hvordan et View kan repræsentere en gemt Query.
- Genbrug af komplekse Queries.
- Abstraction.
- Forskellen mellem et almindeligt View og en fysisk tabel.

Anvend gerne et RealmQuest-eksempel med Player, Character eller Inventory.

Undgå at give indtryk af, at almindelige Views automatisk forbedrer performance.

## 27. Triggers

Forklar:

- Hvad en Trigger er.
- Automatisk udførelse ved databasehændelser.
- INSERT, UPDATE og DELETE.
- Mulige anvendelser.
- Fordele og ulemper ved implicit databaseadfærd.

Perspektiver til Business Logic og vedligeholdelse.

## 28. Stored Procedures

Forklar:

- Hvad en Stored Procedure er.
- Placering af programlogik i databasen.
- Genbrug af databaseoperationer.
- Parameters.
- Mulige fordele og ulemper.

Det skal fremgå, at SQLite ikke understøtter traditionelle Stored Procedures på samme måde som eksempelvis SQL Server.

Stored Procedures perspektiveres derfor til andre DBMS'er.

## 29. Indexes og Query Performance

Introducer problemet med opslag i større datamængder.

Visualiser forskellen mellem:

- Gennemgang af mange rækker.
- Opslag gennem et Index.

Forklar:

- Formålet med Indexes.
- Hurtigere opslag.
- Tradeoffs ved INSERT, UPDATE og DELETE.
- Ekstra lagerforbrug.
- Betydningen af queryens udformning.

Forklar, at både ADO.NET og EF Core er afhængige af databasens underliggende performance.

Undgå en omfattende gennemgang af databaseinternals og avanceret queryoptimering.

## 30. NoSQL

Introducer NoSQL som en samlebetegnelse for alternative databasemodeller.

Giv kort kendskab til eksempelvis:

- Document Databases.
- Key-Value Stores.
- Graph Databases.

Sammenlign relationelle databaser med alternative datamodeller.

Anvend relevante eksempler fra spiludvikling, såsom:

- Player Profiles.
- Game State.
- Leaderboards.
- Fleksible datastrukturer.
- Relationer mellem objekter.

Undgå at fremstille NoSQL som en universel erstatning for relationelle databaser.

Der skal ikke implementeres en NoSQL-database.

## 31. SQLite kontra databaseservere

Genbesøg SQLite som en lokal, embedded database.

Perspektiver til eksempelvis:

- PostgreSQL.
- SQL Server.

Forklar forskellen mellem:

- En lokal databasefil.
- Et DBMS, der kører som en separat serverproces.
- Lokal databaseadgang.
- Databaseadgang over netværk.
- Flere samtidige klienter.
- Centraliseret data.

Genbesøg Connection Pooling, hvor det er relevant.

Forklar, at EF Core understøtter forskellige Database Providers, men at skift af provider ikke nødvendigvis kan gennemføres uden ændringer.

SQL-dialekter, datatyper, funktionalitet og Migrations kan variere.

## 32. Client-Server Architecture

Introducer problemet med flere klienter, der skal arbejde med fælles data.

Anvend et multiplayer-eksempel fra RealmQuest.

Sammenlign:

- Lokal database i klienten.
- Direkte adgang til en central databaseserver.
- Databaseadgang gennem en API eller Game Server.

Visualiser den ønskede arkitektur:

    MonoGame Client
           |
       API / Server
           |
      Business Logic
           |
       Repository
           |
        Database

Forklar, hvorfor klienter normalt ikke bør have direkte adgang til en central produktionsdatabase.

## 33. Sikkerhed

Introducer kort:

- Database Credentials.
- Authentication.
- Authorization.
- Validering af klientinput.
- Server-side Business Logic.
- Beskyttelse af databaseadgang.

Anvend konkrete eksempler på, hvorfor klienten ikke selv bør kunne bestemme:

- Mængden af Gold.
- Inventory.
- Quest Rewards.
- Andre spilleres data.

Undgå at implementere Authentication, Authorization eller REST API'er som en del af databaseforløbet.

## 34. Multiplayer og Authoritative Game Server

Perspektiver til multiplayer-spil.

Forklar:

- Fælles Game State.
- Client kontra Server.
- Server-side validering.
- Authoritative Game Server.
- Persistent State på serveren.

Visualiser forskellen mellem en klient, der anmoder om en handling, og en klient, der selv bestemmer resultatet af handlingen.

Eksempel:

En klient anmoder om at sælge en Health Potion.

Serveren kontrollerer Inventory, salgsværdi og øvrige regler.

Serveren udfører den nødvendige Transaction og returnerer resultatet.

Genbrug dermed SellItem fra dag 2 og 3 som afsluttende perspektivering.

De studerende skal forstå arkitekturen, men skal ikke implementere den.

## 35. Teknologivalg til semesterprojektet

Afslut med en samlet sammenligning af ADO.NET og EF Core.

Sammenlign:

| Område | ADO.NET | EF Core |
|---|---|---|
| SQL | Skrives manuelt | Genereres typisk gennem LINQ |
| Data Mapping | Manuel | Automatiseret |
| Relationer | Manuel håndtering | ORM-funktionalitet |
| Change Tracking | Håndteres af udvikleren | Indbygget |
| Transactions | Eksplicit håndtering ved sammensatte operationer | Implicitte og eksplicitte muligheder |
| Schema Management | Typisk manuel SQL | Migrations |
| SQL-kontrol | Direkte | Mere abstraheret |
| Framework-overhead | Typisk mindre | Typisk større |
| Mængde kode | Typisk større | Typisk mindre |
| Abstraktionsniveau | Lavere | Højere |
| Vedligeholdelse | Mere manuel databasekode | Mere frameworkkonfiguration |

Forklar, at begge teknologier kan anvendes til semesterprojektet.

Valget afhænger blandt andet af:

- Projektets kompleksitet.
- Datamodellen.
- Behovet for direkte SQL-kontrol.
- Performancekrav.
- Udviklingstid.
- Gruppens erfaring.
- Vedligeholdelse.
- Applikationsarkitektur.

Undgå at udpege én teknologi som det korrekte valg for alle projekter.

## 36. Afsluttende opsummering

Opsummer hele databaseforløbet:

- Fra krav til datamodel.
- Fra datamodel til database.
- SQL og relationelle data.
- Databaseprogrammering med ADO.NET.
- Relational Data Mapping.
- Transactions.
- Repository Pattern.
- Interfaces og Dependency Injection.
- ORM og EF Core.
- Integration med større applikationer.
- Perspektivering til andre databaser og systemarkitekturer.

De studerende skal efter forløbet have et grundlag for selvstændigt at arbejde med persistente data i deres kommende semesterprojekt.

---

# Pædagogiske og visuelle retningslinjer

## 37. Pædagogisk progression

Følg de eksisterende instruktioner i AGENTS.md.

Anvend samme undervisningsform som de godkendte slides fra dag 1 og 2.

Ved introduktion af et nyt koncept anvendes som udgangspunkt følgende progression:

1. Genbesøg en kendt situation.
2. Identificer et konkret problem.
3. Forklar konsekvenserne.
4. Introducer det nye koncept som løsning.
5. Visualiser, hvordan løsningen fungerer.
6. Implementer løsningen gradvist.
7. Sammenlign før og efter.
8. Opsummer den faglige pointe.

Undgå at introducere løsninger, før de studerende forstår problemet.

Undgå at præsentere den færdige arkitektur eller implementation for tidligt.

Slides skal fungere som undervisningsmateriale og ikke blot som dokumentation af en færdig implementation.

## 38. Genbrug af tidligere undervisningsindhold

Dag 3 skal løbende referere til dag 1 og 2.

Anvend eksisterende kodeeksempler, når EF Core skal sammenlignes med ADO.NET.

Genbrug blandt andet:

- Manuel Data Mapping.
- GetPlayerWithCharacters.
- SellItem.
- Repository Pattern.
- IPlayerRepository.
- PlayerEmailService.
- InMemoryRepository.
- MonoGame-integration.

Undgå at gentage længere gennemgange af allerede kendt SQL eller arkitektur.

Fokus skal være på, hvad EF Core ændrer, hvad teknologien automatiserer, og hvad udvikleren fortsat har ansvar for.

## 39. Visuel formidling

Følg den eksisterende visuelle stil.

Anvend:

- Danske forklaringer og etablerede engelske fagtermer.
- Eksisterende farvekonventioner.
- Arkitekturdiagrammer.
- Object Graphs.
- Tabeller.
- Data Flow.
- Før/efter-sammenligninger.
- Progressive visualiseringer.
- Code Highlighting.
- Magic Move.
- v-click.
- v-mark.
- v-motion.

Anvend virkemidlerne med et fagligt formål.

Eksempelvis:

- Magic Move til omskrivning fra foreach til LINQ.
- Magic Move til omskrivning fra ADO.NET til EF Core.
- v-mark til sammenhænge mellem Entity Properties og databasekolonner.
- v-motion til visualisering af Materialization og Object Graphs.
- Progressive visualiseringer af Change Tracking.
- Data Flow til oversættelse af LINQ til SQL.
- Arkitekturdiagrammer til udskiftning af Repository-implementation.

Undgå dekorative animationer uden faglig funktion.

Variér mellem konceptuelle slides, diagrammer, kodeeksempler, sammenligninger og opsummeringer.

## 40. Selvstændigt læsemateriale

Slides skal kunne anvendes som selvstændigt læsemateriale efter undervisningen.

De centrale faglige pointer skal fremgå af slides og må ikke alene afhænge af underviserens mundtlige forklaring.

Anvend forklarende sætninger frem for isolerede stikord.

Sørg for, at relevante forklaringer også er synlige ved PDF-eksport.

## 41. Tekniske retningslinjer

- Følg eksisterende Slidev-struktur og komponenter.
- Genbrug eksisterende styling.
- Undgå unødvendige ID-attributter på kodeblokke.
- Kontrollér Code Highlighting og linjenumre.
- Synkroniser animationer med forklaringer.
- Undgå Overflow.
- Undgå unødvendigt små skrifttyper.
- Opdel større kodeeksempler over flere slides.
- Kontrollér konsistens mellem kodeeksempler.
- Kontrollér både initial og afsluttende animationstilstand.
- Kontrollér relevante SQL- og C#-eksempler.
- Undgå at ændre tidligere godkendte slides uden aftale.

## 42. Afgrænsning

Dag 3 skal ikke udvikle sig til et komplet EF Core-kursus.

Undgå omfattende gennemgang af:

- Expression Trees.
- Interne LINQ Providers.
- Avancerede EF Core-interceptors.
- Compiled Queries.
- Avanceret Change Tracker-konfiguration.
- Komplekse produktionsmigrationsstrategier.
- DI Containers.
- Multithreading.
- Asynkron programmering.
- Implementering af REST API'er.
- Implementering af Authentication og Authorization.
- Implementering af multiplayer-servere.
- Praktisk NoSQL-programmering.

Emner kan nævnes kort, hvis de understøtter forståelsen, men skal ikke udvikle sig til selvstændige undervisningsafsnit.

## 43. Omfang og tidsprioritering

Der er én undervisningsdag til rådighed.

Der skal være tid til to praktiske øvelser.

Den samlede præsentation kan forventeligt ende omkring 80–95 slides, men dette er alene et vejledende estimat.

Antallet af slides er ikke et mål i sig selv.

Prioriter:

1. Faglig forståelse.
2. Pædagogisk progression.
3. Praktisk anvendelse af EF Core.
4. LINQ-forståelse.
5. Integration med den eksisterende arkitektur.
6. Tid til øvelser.
7. Perspektivering.

Perspektiveringen skal være forholdsvis kompakt.

Hvis undervisningen afsluttes før tid, er det acceptabelt.

Der skal ikke tilføjes ekstra kompleksitet alene for at udfylde undervisningsdagen.

---

# Arbejdsproces med Codex

## 44. Iterativ udvikling

Implementer ikke hele undervisningsdagen på én gang.

Arbejd med mindre, sammenhængende grupper af slides, typisk 3–6 slides ad gangen.

For hver gruppe:

1. Identificer det næste relevante undervisningsemne.
2. Foreslå en konkret slideprogression.
3. Beskriv læringsformålet for hvert slide.
4. Beskriv relevante visualiseringer og animationer.
5. Forklar sammenhængen med tidligere slides.
6. Afvent underviserens godkendelse.
7. Implementer de godkendte slides direkte i Slidev-projektet.
8. Kontrollér teknisk funktionalitet og konsistens.
9. Afvent gennemgang og eventuelle rettelser.
10. Fortsæt derefter til næste gruppe.

Underviseren skal kunne diskutere både faglige og pædagogiske beslutninger, inden de implementeres.

## 45. Håndtering af ændringer

Når underviseren foreslår ændringer:

- Bevar tidligere godkendte slides.
- Ændr kun de relevante slides.
- Forklar eventuelle nødvendige følgeændringer.
- Undgå omfattende refactoring uden aftale.
- Kontrollér, at ændringerne ikke bryder eksisterende animationer.
- Kontrollér, at progressionen fortsat fungerer.

Hvis der opstår faglige uklarheder, skal de diskuteres, inden der træffes større beslutninger.

## 46. Status og kontinuitet

Ved afslutningen af en arbejdssektion opdateres projektets TODO.md eller tilsvarende statusdokument med:

- Færdige undervisningssektioner.
- Godkendte faglige beslutninger.
- Eventuelle åbne spørgsmål.
- Næste planlagte slides.
- Kendte tekniske problemer.

Formålet er, at arbejdet kan genoptages efter længere pauser uden at miste kontekst.

## 47. Første arbejdsopgave

Læs:

- AGENTS.md.
- DAY3_PLAN.md.
- TODO.md.
- De færdige slides fra dag 1.
- De færdige slides fra dag 2.
- Eksisterende Slidev-komponenter og styling.

Identificer derefter de konkrete kodeeksempler og arkitekturdiagrammer fra dag 2, som skal genbruges på dag 3.

Udarbejd som første opgave et forslag til de første 3–6 slides om:

- Introduktion til dag 3.
- Genbesøg af den eksisterende RealmQuest-arkitektur.
- Motivation for ORM.
- Problemet med manuel Data Mapping.
- Overgangen til Object-Relational Mapping.

Implementer ikke slides, før progressionen er godkendt.
