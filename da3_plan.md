# Dag 3 – ORM og Entity Framework Core

## Formål

De studerende har gennem dag 1 og 2 implementeret databaseadgang med ADO.NET, manuel Data Mapping, Relational Mapping, Transactions og Repository Pattern.

På dag 3 undersøger vi, hvordan EF Core kan automatisere dele af dette arbejde.

Undervisningen skal demonstrere, hvad EF Core giver os sammenlignet med ADO.NET, hvordan frameworket fungerer, og hvilke fordele og ulemper det medfører.

Vi anvender eksisterende RealmQuest-løsningsprojekter som udgangspunkt.

## Del 1 – Databaseprogrammering med EF Core

### ORM

Tag udgangspunkt i eksisterende ADO.NET-implementationer.

Identificér det arbejde, udvikleren selv udfører:

- SQL og Parameters.
- Connection og Command Management.
- Data Mapping.
- Relational Mapping.

Introducér Object-Relational Mapping som en måde at automatisere dele af dette arbejde.

Forklar forskellen på ADO.NET, Micro-ORM og ORM. Anvend Dapper og EF Core som eksempler.

### Introduktion til EF Core

Anvend .NET 10 og EF Core 10 med SQLite.

Introducér:

- Database Provider.
- Entity Classes.
- DbContext.
- DbSet.
- Connection String.

Anvend den eksisterende RealmQuest-database. Start med en simpel model og et konkret opslag.

Vi opretter ikke en ny database på dette tidspunkt.

### Entity Mapping

Forklar, hvordan EF Core kender sammenhængen mellem C#-klasser og databaseskemaet.

Introducér:

- Conventions.
- Data Annotations.
- Fluent API.
- Table og Column Mapping.
- Primary Keys.

Anvend eksisterende modelklasser, hvor det er hensigtsmæssigt.

Undersøg eventuelle nødvendige ændringer af modellerne ud fra de faktiske løsningsprojekter.

### Relationships

Byg videre på Relational Mapping fra dag 2.

Anvend Player og Character til at demonstrere One-to-Many.

Introducér:

- Foreign Keys.
- Navigation Properties.
- Relationship Configuration.
- Include.
- ThenInclude.

Anvend CharacterQuest og Quest til at demonstrere Many-to-Many med en forbindelsesmodel. Introducér den LINQ-syntaks, der er nødvendig til det konkrete opslag.

Sammenlign EF Cores håndtering af relaterede objekter med den tidligere manuelle mapping af SQL-resultater.

### CRUD og Change Tracking

Demonstrér de samme operationer, som tidligere blev implementeret med ADO.NET.

Introducér:

- Add.
- Read.
- Update.
- Remove.
- SaveChanges.
- Change Tracking.
- Entity States.

Forklar forskellen mellem at ændre et objekt i hukommelsen og at gemme ændringen i databasen.

Sammenlign konkrete implementationer med ADO.NET.

### LINQ

Introducér LINQ som en måde at formulere forespørgsler i C#.

De studerende forventes ikke at kende LINQ eller lambda expressions på forhånd.

Start med almindelige C#-samlinger, inden LINQ anvendes på DbSet.

Gennemgå relevante operationer:

- Where.
- FirstOrDefault.
- Select.
- OrderBy og OrderByDescending.
- Any.
- Count.
- ToList.

Forklar forskellen på behandling af objekter i hukommelsen og forespørgsler, som EF Core oversætter til SQL.

Anvend ToQueryString til at vise sammenhængen med SQL.

### Context Lifetime

Forklar DbContext som en kortlivet enhed til databasearbejde.

Introducér:

- IDisposable og using.
- Tracking og AsNoTracking.
- Tracked og Detached Entities.
- SaveChanges inden for en contexts levetid.

Forklar, hvorfor ændringer af et objekt ikke automatisk gemmes af en anden DbContext.

### Repository Pattern

Genbesøg arkitekturen fra dag 2.

Demonstrér, hvordan EF Core kan anvendes som en alternativ implementation af et eksisterende repository-interface.

Forklar forskellen mellem de to abstraktioner:

- Repository Pattern afkobler applikationen fra den konkrete dataadgang.
- ORM automatiserer dele af implementationen af dataadgangen.

Forklar kort, at DbSet og DbContext allerede tilbyder funktionalitet, der minder om Repository og Unit of Work.

Et separat Repository Pattern er derfor et arkitektonisk valg, ikke et krav for at anvende EF Core.

## Øvelse 1 – RealmQuest med EF Core

Fortsæt med repository-løsningen fra øvelse 2 på dag 2. Genbrug RealmQuest.db og de fælles Player- og Character-modeller. Tilføj Character.PlayerID og genbrug RealmQuestContext fra præsentationen.

- Implementér alle seks metoder fra IPlayerRepository i EfPlayerRepository. Bevar resultater og returværdier fra ADO.NET-versionen.
- Kontrollér relationsopslag på ID 1, 5 og -1, og test oprettelse og sletning med en testspiller.
- Kontrollér opdatering med et nyt opslag før og efter SaveChanges. Forklar, hvilket objekt EF Core tracker.
- Skift mellem ADO.NET og EF Core i Program.cs, og kør samme scenarier gennem IPlayerRepository.

## Del 2 – Yderligere automatisering og EF Core-funktionalitet

### Scaffolding

Vi har hidtil selv defineret og konfigureret EF Core-modellen.

Undersøg nu, hvor meget af denne information der allerede findes i databaseskemaet.

Introducér Reverse Engineering og Scaffolding.

Anvend hele RealmQuest-databasen i et separat projekt.

Undersøg den genererede kode:

- Entity Classes.
- DbContext.
- DbSets.
- Primary Keys og Composite Keys.
- Foreign Keys.
- Navigation Properties.
- Relationship Configuration.
- Fluent API.

Sammenlign med den manuelt konfigurerede model.

Forklar, at scaffolding genererer en Persistence Model ud fra databaseskemaet. Det genererer ikke Business Logic, Repository Interfaces eller en færdig applikationsarkitektur.

Diskutér kort, hvorfor den genererede model kan være forskellig fra applikationens eksisterende model.

### Code First og Database First

Sammenlign udviklingsprocesserne:

- Eksisterende database med manuel Entity Mapping.
- Eksisterende database med Scaffolding.
- Entity Model med Migrations.

Demonstrér Code First i et separat, mindre eksempel.

Introducér oprettelse og ændring af databaseskema gennem Migrations.

Undlad at anvende migrations direkte på den eksisterende RealmQuest-database uden at håndtere dens eksisterende schema korrekt.

### Transactions

Genbesøg Transactions fra dag 2.

Forklar, hvordan SaveChanges som udgangspunkt anvender en Transaction, når provideren understøtter det.

Demonstrér en eksplicit Transaction ved behov for koordinering af flere databaseoperationer.

Anvend et kendt eksempel fra RealmQuest, eksempelvis SellItem.

### Performance

Undersøg, hvad der sker bag EF Cores abstraktion.

Demonstrér relevante eksempler på:

- Genereret SQL.
- Change Tracking og AsNoTracking.
- Projection.
- Indlæsning af relationer.
- N+1-problemet.
- Sammenligning af udviklingstid, SQL-kontrol og arbejde ved kørsel med ADO.NET og EF Core.

Forklar, at EF Core kan medføre overhead sammenlignet med en tilsvarende håndskrevet ADO.NET-operation.

Performance afhænger dog også af SQL, datamængde, indlæsning af objekter og antallet af databaseoperationer.

EF Core er ikke nødvendigvis det bedste valg i alle situationer.

## Øvelse 2 – Selvstændig anvendelse af EF Core

Øvelsen fastlægges efter udvikling og afprøvning af undervisningseksemplerne.

Mulige elementer:

- Scaffold den eksisterende RealmQuest-database.
- Undersøg den genererede model.
- Udfør forespørgsler på relaterede data.
- Implementér en databaseoperation med EF Core.
- Undersøg den genererede SQL.

Øvelsen skal have et konkret formål og må ikke blot være en gentagelse af øvelse 1.

## Del 3 – Perspektivering

Kort introduktion til:

- Indexes.
- Views.
- Triggers.
- Stored Procedures og forskelle mellem DBMS'er.
- NoSQL.
- SQLite kontra serverbaserede databaser.
- Client-Server Architecture.
- Databaseadgang gennem en API.
- Databaseadgang i multiplayer-spil.

Afslut med at diskutere valg af databaseadgang i de kommende projekter.

De studerende skal kunne vælge mellem ADO.NET og EF Core ud fra projektets behov.

Der planlægges ikke en yderligere øvelse efter perspektiveringen.

## Afgrænsning

Antallet af slides fastlægges ikke på forhånd.

Prioritér fungerende eksempler, faglig progression og tid til øvelser frem for at gennemgå flest mulige features.

Det er acceptabelt at afslutte undervisningen tidligere, hvis læringsmålene er opfyldt.
