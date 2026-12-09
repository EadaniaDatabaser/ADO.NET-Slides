---
theme: default
colorSchema: dark
aspectRatio: 16/9
layout: cover
transition: fade
---

<div class="text-blue-300">

# Databaseprogrammering

</div>

<div class="text-teal-300">

## ADO.NET og Repository Pattern

</div>

<div class="text-gray-400 mt-6">
Datamatiker · Databaser
</div>

---
layout: default
---

<div class="text-blue-300">

# Databaseprogrammering intro

</div>

I den foregående uge har vi arbejdet med:

- Modellering og implementering af relationelle databaser.
- SQL til at oprette, hente, ændre og slette data.
- Manuel databaseadgang gennem DB Browser for SQLite.

I en applikation skal disse operationer i stedet kunne udføres **programmatisk**.

<SectionTitle class="text-teal-300 mt-3">Eksempler fra computerspil</SectionTitle>

<CardGrid class="grid-cols-2 gap-3 mt-2">

<InfoBox class="p-3">

<strong class="text-purple-300">
Character Selection
</strong>

Hente en spillers karakterer.

</InfoBox>

<InfoBox class="p-3">

<strong class="text-purple-300">
Character Progression
</strong>

Gemme en karakters level og XP.

</InfoBox>

<InfoBox class="p-3">

<strong class="text-purple-300">
Quest System
</strong>

Registrere gennemførte quests.

</InfoBox>

<InfoBox class="p-3">

<strong class="text-purple-300">
Inventory System
</strong>

Tilføje og fjerne genstande.

</InfoBox>

</CardGrid>

---
layout: default
---

<div class="text-blue-300">

# Manuel og programmatisk databaseadgang

</div>

<CardGrid class="grid-cols-2 gap-4 mt-2">

<InfoBox class="p-3">

<SectionTitle class="text-teal-300">Manuel databaseadgang</SectionTitle>

- Brugeren skriver SQL.
- SQL udføres gennem et databaseværktøj.
- Brugeren aflæser resultatet.

</InfoBox>

<InfoBox class="p-3">

<SectionTitle class="text-teal-300">Programmatisk databaseadgang</SectionTitle>

- Applikationen udfører SQL.
- Operationer initieres af applikationen.
- Resultatet anvendes i programmets logik.

</InfoBox>

</CardGrid>

<div class="flex justify-center mt-2">

```mermaid {scale: 0.75}
flowchart LR
    U[User] --> B[DB Browser for SQLite]
    P[Player] --> A[C# Application]
    B -->|SQL| D1[SQLite]
    A -->|SQL| D2[SQLite]
    D1 --> DB[(RealmQuest.db)]
    D2 --> DB

    classDef actor fill:#31243f,stroke:#a78bfa,color:#e9d5ff
    classDef application fill:#1e3448,stroke:#76b9ee,color:#dbeafe
    classDef engine fill:#163b38,stroke:#48c6b2,color:#ccfbf1
    classDef database fill:#40351e,stroke:#eab308,color:#fef3c7

    class U,P actor
    class B,A application
    class D1,D2 engine
    class DB database
```

</div>

<Callout class="mt-2 bg-teal-900/20 border-teal-400 px-4 py-2">

**Samme database og SQL-operationer** – forskellig måde at initiere operationerne og anvende resultaterne på.

</Callout>

---
layout: default
---

<div class="text-blue-300">

# Eksempel på databaseprogrammering

</div>

En spiller logger ind i RealmQuest og skal vælge en af sine karakterer.

<CardGrid class="grid-cols-[1.2fr_1fr_1fr] gap-3 mt-4 items-start">

<InfoBox class="p-3">

<SectionTitle class="text-teal-300 mb-2">1. Database</SectionTitle>

<div class="text-purple-300 text-sm">
Character
</div>

<div class="text-sm">

| ID | PlayerID | Name | Level |
|---|---|---|---|
| 1 | 1 | Arin | 1 |
| 2 | 1 | Bera | 2 |
| 3 | 2 | Cato | 3 |

</div>

</InfoBox>

<Stack class="gap-3">

<InfoBox v-click class="p-3">

<SectionTitle class="text-teal-300 mb-2">2. SQL-statement</SectionTitle>

```sql
SELECT Name, Level
FROM Character
WHERE PlayerID = 1;
```

</InfoBox>

<InfoBox v-click class="p-3">

<SectionTitle class="text-teal-300">3. Result Set</SectionTitle>

<div class="text-sm">

| Name | Level |
|---|---|
| Arin | 1 |
| Bera | 2 |

</div>

</InfoBox>

</Stack>

<InfoBox v-click class="p-3">

<SectionTitle class="text-purple-300 mb-3">4. Character Selection</SectionTitle>

<Stack class="gap-2">

<div class="bg-slate-700 border border-blue-400 rounded p-2">

**Arin**

<span class="text-gray-400 text-sm">Level 1</span>

</div>

<div class="bg-slate-700 rounded p-2">

**Bera**

<span class="text-gray-400 text-sm">Level 2</span>

</div>

<div class="bg-blue-800 rounded text-center py-1 text-sm">
Enter Game
</div>

</Stack>

</InfoBox>

</CardGrid>

<Callout v-click class="mt-4 bg-teal-900/20 border-teal-400 px-4 py-2">

Applikationen udfører SQL, behandler resultatet og anvender data i brugergrænsefladen.

</Callout>

---
layout: default
---

<div class="text-blue-300">

# Kommunikation med databasen

</div>

For at udføre databaseoperationer skal applikationen kunne kommunikere med et **Database Management System (DBMS)**.

<CardGrid class="grid-cols-2 gap-3 mt-4">

<InfoBox v-click class="p-3">

<SectionTitle class="text-teal-300">Connection</SectionTitle>

- Etablere en forbindelse til databasen.
- Angive, hvilken database der skal anvendes.

</InfoBox>

<InfoBox v-click class="p-3">

<SectionTitle class="text-teal-300">Command</SectionTitle>

- Udføre SQL-statements.
- Overføre værdier til databasen.

</InfoBox>

<InfoBox v-click class="p-3">

<SectionTitle class="text-teal-300">Result</SectionTitle>

- Modtage resultater fra databasen.
- Behandle de returnerede data i applikationen.

</InfoBox>

<InfoBox v-click class="p-3">

<SectionTitle class="text-teal-300">Resource Management</SectionTitle>

- Håndtere fejl ved databaseoperationer.
- Lukke forbindelser og frigive ressourcer.

</InfoBox>

</CardGrid>

<Callout v-click class="mt-3 bg-teal-900/20 border-teal-400 px-4 py-2">

I .NET kan disse operationer udføres gennem **ADO.NET**.

</Callout>

---
layout: default
---

<div class="text-blue-300">

# ADO.NET

</div>

- ADO.NET er en samling af klasser og API'er til dataadgang i .NET.
- Giver fælles abstraktioner til kommunikation med relationelle databaser.
- Den konkrete kommunikation med et DBMS håndteres af en **Data Provider**.

<div class="flex justify-center mt-3">

```mermaid {scale: 0.85}
flowchart TD
    APP[C# Application]
    ADO[ADO.NET Abstractions]

    APP --> ADO

    ADO --> P1[Microsoft.Data.Sqlite]
    ADO --> P2[Microsoft.Data.SqlClient]
    ADO --> P3[Npgsql]

    P1 --> DB1[(SQLite)]
    P2 --> DB2[(SQL Server)]
    P3 --> DB3[(PostgreSQL)]

    classDef application fill:#31243f,stroke:#a78bfa,color:#e9d5ff
    classDef abstraction fill:#1e3448,stroke:#76b9ee,color:#dbeafe
    classDef provider fill:#163b38,stroke:#48c6b2,color:#ccfbf1
    classDef database fill:#40351e,stroke:#eab308,color:#fef3c7

    class APP application
    class ADO abstraction
    class P1,P2,P3 provider
    class DB1,DB2,DB3 database
```

</div>

<Callout v-click class="mt-2 bg-teal-900/20 border-teal-400 px-4 py-2">

Vi anvender **Microsoft.Data.Sqlite** til at kommunikere med vores RealmQuest-database.

</Callout>

---
layout: default
---

<div class="text-blue-300">

# ADO.NET – centrale komponenter

</div>

ADO.NET indeholder en række centrale komponenter til udførelse af databaseoperationer.

<CardGrid class="grid-cols-2 gap-3 mt-4">

<InfoBox class="p-3">

<SectionTitle class="text-teal-300">Connection</SectionTitle>

- Repræsenterer en forbindelse til databasen.
- Anvendes til at etablere og lukke forbindelsen.

</InfoBox>

<InfoBox class="p-3">

<SectionTitle class="text-teal-300">Command</SectionTitle>

- Repræsenterer en databaseoperation.
- Indeholder SQL og eventuelle parametre.

</InfoBox>

<InfoBox class="p-3">

<SectionTitle class="text-teal-300">DataReader</SectionTitle>

- Giver adgang til resultatet af en forespørgsel.
- Aflæser data én række ad gangen.

</InfoBox>

<InfoBox class="p-3">

<SectionTitle class="text-teal-300">Parameter</SectionTitle>

- Repræsenterer en værdi i et SQL-statement.
- Adskiller værdier fra selve SQL-koden.

</InfoBox>

</CardGrid>

---
layout: default
---

<div class="text-blue-300">

# Opsætning af C#-projekt

</div>

Vi anvender en almindelig C# Console Application til at arbejde med databaseprogrammering.

<CardGrid class="grid-cols-2 gap-4 mt-4">

<div>

<SectionTitle class="text-teal-300">Oprettelse af projekt</SectionTitle>

- Opret et nyt Console Application-projekt.
- Anvend .NET 10.
- Tilføj en Data Provider til SQLite.

<div class="mt-4">

```bash
dotnet new console -n RealmQuest
cd RealmQuest
```

</div>

</div>

<div>

<SectionTitle class="text-teal-300">Installation af Data Provider</SectionTitle>

- Microsoft.Data.Sqlite distribueres som en NuGet-pakke.
- Pakken indeholder de nødvendige klasser til databaseadgang.

<div class="mt-4">

```bash
dotnet add package Microsoft.Data.Sqlite
```

</div>

</div>

</CardGrid>

<Callout class="mt-4 bg-teal-900/20 border-teal-400 px-4 py-2">

Microsoft.Data.Sqlite kan anvendes i forskellige typer .NET-applikationer, herunder Console Applications og MonoGame.

</Callout>

---
layout: default
---

<div class="text-blue-300">

# SQLite og databasefilen

</div>

<CardGrid class="grid-cols-[1.3fr_1fr] gap-6 mt-4">

<div>

- En SQLite-database lagres normalt i en lokal fil.
- Databasefilen indeholder tabeller, relationer og data.
- Applikationen tilgår filen gennem SQLite.
- Der kræves ikke en separat databaseserver.

<SectionTitle class="text-teal-300 mt-4">RealmQuest</SectionTitle>

Vi anvender databasefilen fra den foregående uges arbejde med SQL.

</div>

<InfoBox class="p-4">

<SectionTitle class="text-purple-300 mb-3">Projektstruktur</SectionTitle>

```text
RealmQuest/
├── Program.cs
├── RealmQuest.csproj
└── RealmQuest.db
```

<div class="mt-3 text-sm text-gray-300">

Databasefilen placeres i projektmappen.

</div>

</InfoBox>

</CardGrid>

<Callout class="mt-4 bg-teal-900/20 border-teal-400 px-4 py-2">

Applikationen skal kende placeringen af databasefilen for at kunne etablere en forbindelse.

</Callout>

---
layout: default
---

<div class="text-blue-300">

# Connection String

</div>

- En **Connection String** indeholder de oplysninger, som en Data Provider skal bruge til at etablere en databaseforbindelse.

<InfoBox class="p-3 mt-3">

```csharp
string connectionString = "Data Source=RealmQuest.db";
```

</InfoBox>

<CardGrid class="grid-cols-2 gap-4 mt-4">

<div>

<SectionTitle class="text-teal-300">SQLite</SectionTitle>

- Placering af databasefilen.
- Adgangstilstand.
- Eventuelle yderligere indstillinger.

</div>

<div>

<SectionTitle class="text-teal-300">Serverbaserede DBMS'er</SectionTitle>

- Serveradresse og port.
- Databasens navn.
- Autentificeringsoplysninger.
- Eventuelle sikkerhedsindstillinger.

</div>

</CardGrid>

<Callout class="mt-3 bg-teal-900/20 border-teal-400 px-4 py-2">

Indholdet af en Connection String afhænger af den anvendte Data Provider.

</Callout>

---
layout: default
---

<div class="text-blue-300">

# Etablering af en databaseforbindelse

</div>

- En forbindelse til SQLite repræsenteres af klassen **SqliteConnection**.

```csharp {all|1|3|5|6|all}
using Microsoft.Data.Sqlite;

string connectionString = "Data Source=RealmQuest.db";

using var connection = new SqliteConnection(connectionString);
connection.Open();

Console.WriteLine("Connected to database");
```

<CardGrid class="grid-cols-2 gap-3 mt-3">

<InfoBox v-click="1" class="p-2">

<SectionTitle class="text-teal-300">Microsoft.Data.Sqlite</SectionTitle>

- Giver adgang til SQLite-specifikke klasser.

</InfoBox>

<InfoBox v-click="2" class="p-2">

<SectionTitle class="text-teal-300">Connection String</SectionTitle>

- Angiver, hvilken database der skal anvendes.

</InfoBox>

<InfoBox v-click="3" class="p-2">

<SectionTitle class="text-teal-300">SqliteConnection</SectionTitle>

- Opretter et forbindelsesobjekt.

</InfoBox>

<InfoBox v-click="4" class="p-2">

<SectionTitle class="text-teal-300">Open()</SectionTitle>

- Åbner forbindelsen til databasen.

</InfoBox>

</CardGrid>

---
layout: default
---

<div class="text-blue-300">

# Håndtering af forbindelser og ressourcer

</div>

- En databaseforbindelse anvender ressourcer, som skal frigives efter brug.
- Forbindelsen bør kun holdes åben, så længe den er nødvendig.

<SectionTitle class="text-teal-300 mt-3">Forbindelsens livscyklus</SectionTitle>

<div class="flex justify-center mt-2">

```mermaid {scale: 0.9}
flowchart LR
    A[Create Connection]
    B[Open Connection]
    C[Execute Operations]
    D[Dispose Connection]

    A --> B --> C --> D

    classDef normal fill:#1e3448,stroke:#76b9ee,color:#dbeafe
    classDef operation fill:#163b38,stroke:#48c6b2,color:#ccfbf1

    class A,B,D normal
    class C operation
```

</div>

<InfoBox class="p-3 mt-3">

<SectionTitle class="text-purple-300 mb-2">using declaration</SectionTitle>

```csharp
using var connection = new SqliteConnection(connectionString);
connection.Open();
```

- Kalder automatisk `Dispose()` ved afslutning af det aktuelle scope.
- Frigiver også forbindelsen, hvis en exception afbryder udførelsen.

</InfoBox>

---
layout: default
---

<div class="text-blue-300">

# Automatisk frigivelse af ressourcer

</div>

- Klasser, der implementerer `IDisposable`, kan frigive ressourcer gennem `Dispose()`.
- C# understøtter en **using statement**, som automatiserer frigivelsen.

<CardGrid class="grid-cols-2 gap-4 mt-3 [&_.slidev-code]:text-[13px] [&_.slidev-code]:leading-relaxed">

<div class="min-w-0">

<SectionTitle class="text-teal-300 mb-2">Manuel frigivelse</SectionTitle>

```csharp
var connection =
    new SqliteConnection(connectionString);

connection.Open();

// Database operations

connection.Dispose();
```

<Callout class="bg-red-900/20 border-red-400 p-2 mt-2 text-sm">

- Programmøren skal selv kalde `Dispose()`.
- En exception kan forhindre kaldet.

</Callout>

</div>

<div class="min-w-0">

<SectionTitle class="text-teal-300 mb-2">Using statement</SectionTitle>

```csharp
using (var connection =
    new SqliteConnection(connectionString))
{
    connection.Open();

    // Database operations
}
```

<Callout class="bg-teal-900/20 border-teal-400 p-2 mt-2 text-sm">

- Kodeblokken afgrænser ressourcens levetid.
- `Dispose()` kaldes automatisk, når blokken forlades, også ved en exception.

</Callout>

</div>

</CardGrid>

---
layout: default
---

<div class="text-blue-300">

# Using statement og using declaration

</div>

C# understøtter to syntakser til automatisk frigivelse af ressourcer.

<CardGrid class="grid-cols-2 gap-4 mt-3 [&_.slidev-code]:text-[13px] [&_.slidev-code]:leading-relaxed">

<div class="min-w-0">

<SectionTitle class="text-teal-300 mb-2">Using statement</SectionTitle>

```csharp
void LoadCharacters()
{
    using (var connection =
        new SqliteConnection(cs))
    {
        connection.Open();
        // Database operations
    } // Dispose()

    Console.WriteLine("Finished");
}
```

- Opretter en eksplicit kodeblok.
- Ressourcen frigives, når denne blok forlades.

</div>

<div class="min-w-0">

<SectionTitle class="text-teal-300 mb-2">Using declaration</SectionTitle>

```csharp
void LoadCharacters()
{
    using var connection =
        new SqliteConnection(cs);

    connection.Open();
    // Database operations

    Console.WriteLine("Finished");
} // Dispose()
```

- Anvender det eksisterende scope.
- Ressourcen frigives, når dette scope forlades.

</div>

</CardGrid>

<Callout class="mt-2 bg-teal-900/20 border-teal-400 px-3 py-2 text-sm">

Vi anvender primært **using declarations** i vores databaseprogrammering.

</Callout>

---
layout: default
---

<div class="text-blue-300">

# Placering af databasefilen

</div>

Når vi angiver et filnavn i vores connection string, anvender vi en relativ sti.

```csharp
string connectionString = "Data Source=RealmQuest.db";
```

<CardGrid class="grid-cols-2 gap-4 mt-3">

<InfoBox class="p-3">

<SectionTitle class="text-teal-300 mb-2">Relative Path</SectionTitle>

- Filens placering fortolkes relativt til programmets aktuelle working directory.
- Working directory kan variere afhængigt af, hvordan programmet startes.

</InfoBox>

<InfoBox class="p-3">

<SectionTitle class="text-teal-300 mb-2">Absolute Path</SectionTitle>

- Angiver den fulde placering af databasefilen.
- Er uafhængig af programmets aktuelle working directory.

</InfoBox>

</CardGrid>

<Callout class="mt-4 bg-amber-900/20 border-amber-400 px-4 py-2">

Hvis SQLite ikke finder databasefilen, kan den som standard oprette en ny, tom database. En forkert sti resulterer derfor ikke nødvendigvis i en fejl, når forbindelsen åbnes.

</Callout>

---
layout: default
---

<div class="text-blue-300">

# Databasefilen som en del af projektet

</div>

Vi kan inkludere databasefilen i vores C#-projekt og konfigurere den til at blive kopieret til programmets output directory.

<CardGrid class="grid-cols-2 gap-4 mt-3">

<div>

<SectionTitle class="text-teal-300 mb-2">Project Directory</SectionTitle>

```text
RealmQuest/
├── Program.cs
├── RealmQuest.csproj
└── RealmQuest.db
```

</div>

<div v-click="1">

<SectionTitle class="text-teal-300 mb-2">Output Directory</SectionTitle>

```text
bin/Debug/net10.0/
├── RealmQuest.exe
├── RealmQuest.dll
├── RealmQuest.db
└── ...
```

</div>

</CardGrid>

<div v-click="1" class="flex justify-center mt-2">

```mermaid {scale: 0.85}
flowchart LR
    A[(Project Database)] -->|Build / Copy| B[(Runtime Database)]
    B --- C[C# Application]

    classDef db fill:#45391e,stroke:#e5b95c,color:#fef3c7
    classDef app fill:#1e3448,stroke:#76b9ee,color:#dbeafe

    class A,B db
    class C app
```

</div>

<Callout v-click="2" class="mt-2 bg-amber-900/20 border-amber-400 px-4 py-2">

Programmet arbejder på kopien i outputmappen. Ændringer i denne database påvirker ikke automatisk den oprindelige databasefil i projektmappen.

</Callout>

---
layout: default
---

<div class="text-blue-300">

# Konfiguration af databasefilen

</div>

Visual Studio kan automatisk kopiere databasefilen til outputmappen ved build.

<CardGrid class="grid-cols-2 gap-4 mt-2 items-start">

<div>

<SectionTitle class="text-teal-300 mb-1">Visual Studio</SectionTitle>

<img
  src="/public/images/copyIfNewer.png"
  class="max-h-[200px] w-auto object-contain mx-auto rounded"
/>

<div class="mt-1">

<span class="text-purple-300 font-semibold">Copy if newer:</span>
Filen kopieres, hvis den mangler i outputmappen, eller kildefilen er nyere.

</div>

</div>

<CodeColumn>

<SectionTitle class="text-teal-300 mb-1">Project File (.csproj)</SectionTitle>

```xml
<ItemGroup>
  <None Update="RealmQuest.db">
    <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
  </None>
</ItemGroup>
```

Indstillingen gemmes i projektfilen og anvendes af .NETs build-system.

</CodeColumn>

</CardGrid>

<Callout class="mt-2 bg-amber-900/20 border-amber-400 px-3 py-1">

**Bemærk:** Copy always kan overskrive runtime-databasen ved hvert build. Copy if newer garanterer heller ikke permanent datalagring.

</Callout>

---
layout: default
---

<div class="text-blue-300">

# En pålidelig sti til databasen

</div>

Vi kan konstruere en absolut sti til databasefilen med udgangspunkt i programmets base directory.

```csharp {all|1-4|6-7|all}
string databasePath = Path.Combine(
    AppContext.BaseDirectory,
    "RealmQuest.db"
);

string connectionString =
    $"Data Source={databasePath}";
```

<CardGrid class="grid-cols-2 gap-3 mt-3">

<InfoBox v-click="1" class="p-3">

<SectionTitle class="text-teal-300">AppContext.BaseDirectory</SectionTitle>

- Angiver programmets base directory.
- `Path.Combine()` kombinerer mappen og filnavnet til en samlet sti.

</InfoBox>

<InfoBox v-click="2" class="p-3">

<SectionTitle class="text-teal-300">Connection String</SectionTitle>

- Den konstruerede sti anvendes som Data Source.
- SQLite får dermed den fulde placering af databasefilen.

</InfoBox>

</CardGrid>

<Callout v-click="3" class="mt-3 bg-teal-900/20 border-teal-400 px-4 py-2">

Programmet kan nu finde databasefilen i outputmappen uafhængigt af det aktuelle working directory.

</Callout>

---
layout: default
---

<div class="text-blue-300">

# Konfiguration af en SQLite-forbindelse

</div>

`SqliteConnectionStringBuilder` gør det muligt at konstruere en connection string gennem properties frem for manuel sammensætning af tekst.

<CardGrid class="grid-cols-[1.1fr_1fr] gap-4 mt-4 items-start">

<CodeColumn>

```csharp {all|3|4|5|all}
var builder = new SqliteConnectionStringBuilder
{
    DataSource = databasePath,
    Mode = SqliteOpenMode.ReadWrite,
    ForeignKeys = true
};
```

</CodeColumn>

<InfoBox class="p-3">

<div v-click="1">

<SectionTitle class="text-teal-300">DataSource</SectionTitle>

Angiver placeringen af databasefilen.

</div>

<div v-click="2" class="mt-3">

<SectionTitle class="text-teal-300">Mode</SectionTitle>

Tillader læsning og skrivning, men kræver, at databasefilen eksisterer.

</div>

<div v-click="3" class="mt-3">

<SectionTitle class="text-teal-300">ForeignKeys</SectionTitle>

Aktiverer håndhævelse af foreign key constraints på forbindelsen.

</div>

</InfoBox>

</CardGrid>

---
layout: default
---

<div class="text-blue-300">

# Den samlede databaseforbindelse

</div>

<CardGrid class="grid-cols-[1.4fr_1fr] gap-4 mt-2 items-start">

<CodeColumn>

```csharp {all|1|3-4|6-11|13-15|all}
using Microsoft.Data.Sqlite;

string databasePath = Path.Combine(
    AppContext.BaseDirectory, "RealmQuest.db");

var builder = new SqliteConnectionStringBuilder
{
    DataSource = databasePath,
    Mode = SqliteOpenMode.ReadWrite,
    ForeignKeys = true
};

using var connection =
    new SqliteConnection(builder.ToString());
connection.Open();

// Database operations
```

</CodeColumn>

<InfoBox class="p-3">

<div v-click="1">

<SectionTitle class="text-teal-300">Data Provider</SectionTitle>

Giver adgang til SQLite-specifikke klasser.

</div>

<div v-click="2" class="mt-2">

<SectionTitle class="text-teal-300">Database Path</SectionTitle>

Konstruerer en absolut sti til databasefilen.

</div>

<div v-click="3" class="mt-2">

<SectionTitle class="text-teal-300">Connection String</SectionTitle>

Konfigurerer placering, adgangstilstand og foreign keys.

</div>

<div v-click="4" class="mt-2">

<SectionTitle class="text-teal-300">Connection</SectionTitle>

Opretter og åbner forbindelsen med automatisk frigivelse.

</div>

</InfoBox>

</CardGrid>

---
layout: default
---

<div class="text-blue-300">

# Udførelse af SQL-kommandoer

</div>

- En åben databaseforbindelse gør det muligt at kommunikere med databasen.
- En **Command** repræsenterer en SQL-kommando, der skal udføres gennem forbindelsen.
- I Microsoft.Data.Sqlite anvendes klassen `SqliteCommand`.

<div class="flex items-center justify-center gap-3 my-5 text-sm">

<div class="bg-blue-900/40 border border-blue-400 rounded-lg px-4 py-3 text-center">
C# Application
</div>

<div class="text-slate-400">→</div>

<div class="bg-teal-900/40 border border-teal-400 rounded-lg px-4 py-3 text-center">
SqliteCommand
</div>

<div class="text-slate-400">→</div>

<div class="bg-teal-900/40 border border-teal-400 rounded-lg px-4 py-3 text-center">
SqliteConnection
</div>

<div class="text-slate-400">→</div>

<div class="bg-amber-900/40 border border-amber-400 rounded-lg px-4 py-3 text-center">
SQLite Database
</div>

</div>

<CardGrid class="grid-cols-2 gap-3">

<InfoBox class="p-3">

<SectionTitle class="text-teal-300">Connection</SectionTitle>

Bestemmer, hvilken database vi kommunikerer med.

</InfoBox>

<InfoBox class="p-3">

<SectionTitle class="text-teal-300">Command</SectionTitle>

Bestemmer, hvilken SQL-kommando der skal udføres.

</InfoBox>

</CardGrid>

---

<div class="text-blue-300">

# Oprettelse af en Command

</div>

En `SqliteCommand` kan oprettes direkte gennem en eksisterende databaseforbindelse.

```csharp {all|1|3-4|all}
using var command = connection.CreateCommand();

command.CommandText =
    "SELECT Name, Level FROM Character";
```

<CardGrid class="grid-cols-2 gap-3 mt-4">

<InfoBox v-click="1" class="p-3">

<SectionTitle class="text-teal-300">CreateCommand()</SectionTitle>

- Opretter et Command-objekt.
- Kommandoen er tilknyttet den eksisterende forbindelse.

</InfoBox>

<InfoBox v-click="2" class="p-3">

<SectionTitle class="text-teal-300">CommandText</SectionTitle>

- Indeholder den SQL-kommando, der skal udføres.
- SQL angives som en almindelig C#-string.

</InfoBox>

</CardGrid>

<Callout v-click="3" class="mt-3 bg-amber-900/20 border-amber-400 px-4 py-2">

SQL-kommandoen er endnu ikke udført. Vi har kun oprettet og konfigureret et Command-objekt.

</Callout>

---
layout: default
---

<div class="text-blue-300">

# Metoder til udførelse af SQL

</div>

ADO.NET tilbyder forskellige metoder til udførelse af SQL, afhængigt af hvilken type resultat vi ønsker at behandle.

<Stack class="gap-3 mt-4">

<InfoBox class="p-3">

<CardGrid class="grid-cols-[1fr_2fr] gap-3 items-center">

<div>

<SectionTitle class="text-teal-300">ExecuteReader()</SectionTitle>

<div class="text-purple-300 text-sm">
Result Set
</div>

</div>

Returnerer en DataReader, som giver adgang til et resultatsæt med rækker og kolonner.

</CardGrid>

</InfoBox>

<InfoBox class="p-3">

<CardGrid class="grid-cols-[1fr_2fr] gap-3 items-center">

<div>

<SectionTitle class="text-teal-300">ExecuteNonQuery()</SectionTitle>

<div class="text-purple-300 text-sm">
Affected Rows
</div>

</div>

Anvendes typisk til INSERT, UPDATE og DELETE og returnerer antallet af påvirkede rækker.

</CardGrid>

</InfoBox>

<InfoBox class="p-3">

<CardGrid class="grid-cols-[1fr_2fr] gap-3 items-center">

<div>

<SectionTitle class="text-teal-300">ExecuteScalar()</SectionTitle>

<div class="text-purple-300 text-sm">
Single Value
</div>

</div>

Returnerer værdien fra den første kolonne i den første række af et resultatsæt.

</CardGrid>

</InfoBox>

</Stack>

---
layout: default
---

<div class="text-blue-300">

# Læsning af data med ExecuteReader

</div>

`ExecuteReader()` udfører SQL-kommandoen og returnerer en `SqliteDataReader`.

<SectionTitle class="text-purple-300 text-sm mb-1">Database Table — Character</SectionTitle>

<div class="grid grid-cols-[1.2fr_0.8fr_1fr_0.6fr_0.6fr_0.6fr_0.9fr_0.9fr_1.1fr] gap-px text-center text-xs">

<div class="bg-slate-700 p-1">CharacterID</div>
<div class="bg-slate-700 p-1">PlayerID</div>
<div class="bg-teal-900/80 p-1 text-teal-300">Name</div>
<div class="bg-teal-900/80 p-1 text-teal-300">Level</div>
<div class="bg-slate-700 p-1">XP</div>
<div class="bg-slate-700 p-1">Gold</div>
<div class="bg-slate-700 p-1">Strength</div>
<div class="bg-slate-700 p-1">Dexterity</div>
<div class="bg-slate-700 p-1">Intelligence</div>

<div class="bg-slate-800 p-1">1</div>
<div class="bg-slate-800 p-1">1</div>
<div class="bg-teal-900/30 p-1">Arin</div>
<div class="bg-teal-900/30 p-1">1</div>
<div class="bg-slate-800 p-1">0</div>
<div class="bg-slate-800 p-1">100</div>
<div class="bg-slate-800 p-1">10</div>
<div class="bg-slate-800 p-1">8</div>
<div class="bg-slate-800 p-1">6</div>

<div class="bg-slate-800 p-1">2</div>
<div class="bg-slate-800 p-1">1</div>
<div class="bg-teal-900/30 p-1">Bera</div>
<div class="bg-teal-900/30 p-1">2</div>
<div class="bg-slate-800 p-1">150</div>
<div class="bg-slate-800 p-1">250</div>
<div class="bg-slate-800 p-1">6</div>
<div class="bg-slate-800 p-1">12</div>
<div class="bg-slate-800 p-1">8</div>

<div class="bg-slate-800 p-1">3</div>
<div class="bg-slate-800 p-1">2</div>
<div class="bg-teal-900/30 p-1">Cato</div>
<div class="bg-teal-900/30 p-1">3</div>
<div class="bg-slate-800 p-1">350</div>
<div class="bg-slate-800 p-1">400</div>
<div class="bg-slate-800 p-1">8</div>
<div class="bg-slate-800 p-1">6</div>
<div class="bg-slate-800 p-1">14</div>

</div>

<CardGrid class="grid-cols-[1.5fr_1fr] gap-4 mt-2 items-start">

<CodeColumn>

<SectionTitle class="text-teal-300 text-sm mb-1">C# Application</SectionTitle>

```csharp {all|3-4|5|all}
using var command = connection.CreateCommand();

command.CommandText = "SELECT Name, Level FROM Character "
                    + "ORDER BY CharacterID";
using var reader = command.ExecuteReader();
```

</CodeColumn>

<div v-click="2">

<SectionTitle class="text-purple-300 text-sm mb-1">Result Set</SectionTitle>

<div class="grid grid-cols-[24px_1fr_1fr] gap-px text-center text-xs">

<div></div>
<div class="bg-teal-900/80 p-1 text-teal-300">Name</div>
<div class="bg-teal-900/80 p-1 text-teal-300">Level</div>

<div class="text-teal-300">➜</div>
<div class="col-span-2 border border-dashed border-slate-600 text-slate-400 p-1">
Before first row
</div>

<div></div>
<div class="bg-slate-800 p-1">Arin</div>
<div class="bg-slate-800 p-1">1</div>

<div></div>
<div class="bg-slate-800 p-1">Bera</div>
<div class="bg-slate-800 p-1">2</div>

<div></div>
<div class="bg-slate-800 p-1">Cato</div>
<div class="bg-slate-800 p-1">3</div>

</div>

</div>

</CardGrid>

<Callout v-click="2" class="mt-2 bg-teal-900/20 border-teal-400 px-3 py-1 text-sm leading-tight">

DataReaderen giver adgang til SQL-kommandoens resultatsæt, ikke hele databasetabellen. Den starter før den første række.

</Callout>

---
layout: default
---

<div class="text-blue-300">

# Navigation i et resultatsæt

</div>

`Read()` forsøger at flytte DataReaderen til næste række og returnerer `true`, hvis en række er tilgængelig.

<CardGrid class="grid-cols-2 gap-5 mt-3 items-start">

<div>

<SectionTitle class="text-purple-300 text-sm mb-2">Result Set</SectionTitle>

<div class="grid grid-cols-[24px_1fr_1fr] gap-1 text-center text-sm">

<div></div>
<div class="bg-teal-900/60 p-1 font-semibold">Name</div>
<div class="bg-teal-900/60 p-1 font-semibold">Level</div>

<div v-click.hide="1" class="text-teal-300">➜</div>
<div class="col-span-2 border border-dashed border-slate-600 text-slate-400 p-1">
Before first row
</div>

<div v-click="[1, 2]" class="text-teal-300">➜</div>
<div class="bg-slate-800 p-1">Arin</div>
<div class="bg-slate-800 p-1">1</div>

<div v-click="[2, 3]" class="text-teal-300">➜</div>
<div class="bg-slate-800 p-1">Bera</div>
<div class="bg-slate-800 p-1">2</div>

<div v-click="[3, 4]" class="text-teal-300">➜</div>
<div class="bg-slate-800 p-1">Cato</div>
<div class="bg-slate-800 p-1">3</div>

<div v-click="4" class="text-red-400">➜</div>
<div class="col-span-2 border border-dashed border-slate-600 text-slate-400 p-1">
End of result set
</div>

</div>

<div class="mt-1 text-teal-300 text-xs">
➜ DataReader position
</div>

</div>

<div>

<SectionTitle class="text-teal-300 text-sm mb-2">Method Calls</SectionTitle>

<div class="grid grid-cols-[1.3fr_0.7fr_1fr] gap-1 text-xs">

<div class="bg-slate-700 p-2 font-semibold">Method</div>
<div class="bg-slate-700 p-2 font-semibold">Return</div>
<div class="bg-slate-700 p-2 font-semibold">Current Row</div>

<div v-click="1" class="bg-slate-800 p-2">Read()</div>
<div v-click="1" class="bg-slate-800 p-2 text-green-400">true</div>
<div v-click="1" class="bg-slate-800 p-2">Arin, 1</div>

<div v-click="2" class="bg-slate-800 p-2">Read()</div>
<div v-click="2" class="bg-slate-800 p-2 text-green-400">true</div>
<div v-click="2" class="bg-slate-800 p-2">Bera, 2</div>

<div v-click="3" class="bg-slate-800 p-2">Read()</div>
<div v-click="3" class="bg-slate-800 p-2 text-green-400">true</div>
<div v-click="3" class="bg-slate-800 p-2">Cato, 3</div>

<div v-click="4" class="bg-slate-800 p-2">Read()</div>
<div v-click="4" class="bg-slate-800 p-2 text-red-400">false</div>
<div v-click="4" class="bg-slate-800 p-2 text-slate-400">None</div>

</div>

</div>

</CardGrid>

<Callout class="mt-3 bg-teal-900/20 border-teal-400 px-3 py-2 text-sm">

- Kun kolonneværdierne i den aktuelle række kan aflæses.
- DataReaderen er forward-only og kan ikke navigere tilbage.

</Callout>

---
layout: default
---

<div class="text-blue-300">

# Aflæsning af kolonner

</div>

Når DataReaderen er placeret på en række, kan vi tilgå de enkelte kolonneværdier.

<CardGrid class="grid-cols-[1fr_1.2fr] gap-4 mt-3 items-start">

<div>

<SectionTitle class="text-purple-300 mb-2">Current Row</SectionTitle>

| Column Index | 0 | 1 |
|---|---|---|
| Column Name | Name | Level |
| Value | Arin | 1 |

<div class="mt-3 bg-slate-800/60 border border-slate-600 rounded-lg p-3 text-sm">

<SectionTitle class="text-teal-300">Column Index</SectionTitle>

Kolonneindekset starter ved 0 og følger kolonnernes rækkefølge i resultatsættet.

</div>

</div>

<CodeColumn>

<SectionTitle class="text-teal-300 mb-1">Indexer</SectionTitle>

```csharp
object name = reader[0];
object level = reader[1];
```

<div class="text-sm">

Returnerer kolonneværdierne som `object`.

</div>

<div v-click="1" class="mt-3">

<SectionTitle class="text-teal-300 mb-1">Typed Getters</SectionTitle>

```csharp
string name = reader.GetString(0);
int level = reader.GetInt32(1);
```

<div class="text-sm">

Returnerer værdierne som specifikke C#-datatyper.

</div>

</div>

</CodeColumn>

</CardGrid>

<Callout v-click="1" class="mt-3 bg-teal-900/20 border-teal-400 px-3 py-2 text-sm">

Med typespecifikke metoder kan vi anvende værdierne direkte i programmet uden selv at skulle konvertere dem fra object.

</Callout>

---
layout: default
---

<div class="text-blue-300">

# Datatyper i SQLite og C#

</div>

Databasens værdier skal repræsenteres med passende datatyper i C#. SQLite arbejder med fem grundlæggende Storage Classes.

<div class="grid grid-cols-[1fr_1.2fr_1.8fr] gap-px text-sm mt-3">

<div class="bg-slate-700 p-2 font-semibold">SQLite</div>
<div class="bg-slate-700 p-2 font-semibold">C# / ADO.NET</div>
<div class="bg-slate-700 p-2 font-semibold">Eksempel</div>

<div class="bg-slate-800 p-2 text-teal-300">INTEGER</div>
<div class="bg-slate-800 p-2">long (Int64)</div>
<div class="bg-slate-800 p-2">CharacterID, XP, Gold</div>

<div class="bg-slate-800 p-2 text-teal-300">REAL</div>
<div class="bg-slate-800 p-2">double</div>
<div class="bg-slate-800 p-2">Decimaltal</div>

<div class="bg-slate-800 p-2 text-teal-300">TEXT</div>
<div class="bg-slate-800 p-2">string</div>
<div class="bg-slate-800 p-2">Name, Username</div>

<div class="bg-slate-800 p-2 text-teal-300">BLOB</div>
<div class="bg-slate-800 p-2">byte[]</div>
<div class="bg-slate-800 p-2">Binære data</div>

<div class="bg-slate-800 p-2 text-teal-300">NULL</div>
<div class="bg-slate-800 p-2">DBNull.Value</div>
<div class="bg-slate-800 p-2">CompletionDate før gennemførelse</div>

</div>

<div class="text-sm mt-3">

- **Heltal:** Vi kan anvende `int`, når værdien ligger inden for Int32's interval.
- **Datoer:** SQLite har ingen selvstændig datatype til datoer. I RealmQuest anvender vi TEXT i ISO-format.

</div>


---
layout: default
---

<div class="text-blue-300">

# Aflæsning af kolonner ved navn

</div>

Typed Getters modtager et Column Index. Med `GetOrdinal()` kan vi finde dette indeks ud fra kolonnens navn.

<div class="grid grid-cols-2 gap-4 mt-3 items-start [&_.slidev-code]:text-[13px]">

<div class="min-w-0">

<div class="text-teal-300 font-semibold mb-1">
Hardcoded Column Index
</div>

```csharp
while (reader.Read())
{
    string name = reader.GetString(0);
    int level = reader.GetInt32(1);
}
```

<div class="text-sm mt-2">

- Afhænger af kolonnernes rækkefølge.
- Indeks skal tilpasses, hvis rækkefølgen ændres.

</div>

</div>

<div class="min-w-0">

<div class="text-teal-300 font-semibold mb-1">
GetOrdinal
</div>

```csharp
int nameIndex = reader.GetOrdinal("Name");
int levelIndex = reader.GetOrdinal("Level");

while (reader.Read())
{
    string name = reader.GetString(nameIndex);
    int level = reader.GetInt32(levelIndex);
}
```

<div class="text-sm mt-2">

- Finder indeks ud fra kolonnenavne.
- Afhænger ikke af kolonnernes rækkefølge.

</div>

</div>

</div>

<div class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

GetOrdinal kan kaldes før iterationen, da kolonnernes placering er den samme for alle rækker i resultatsættet.

</div>


---
layout: default
---

<div class="text-blue-300">

# Iteration gennem et resultatsæt

</div>

Ved at kombinere `Read()` med et while-loop kan vi aflæse og behandle alle rækker i resultatsættet.

<CardGrid class="grid-cols-[1.3fr_1fr] gap-4 mt-2 items-start">

<CodeColumn>

<SectionTitle class="text-teal-300 text-sm mb-1">C# Application</SectionTitle>

```csharp
while (reader.Read())
{
    string name = reader.GetString(0);
    int level = reader.GetInt32(1);

    Console.WriteLine($"{name}: {level}");
}
```

</CodeColumn>

<div>

<SectionTitle class="text-purple-300 text-sm mb-1">Result Set</SectionTitle>

<div class="grid grid-cols-[24px_1fr_1fr] gap-1 text-center text-xs">

<div></div>
<div class="bg-teal-900/60 p-1 font-semibold">Name</div>
<div class="bg-teal-900/60 p-1 font-semibold">Level</div>

<div v-click="[1, 2]" class="text-teal-300">➜</div>
<div class="bg-slate-800 p-1">Arin</div>
<div class="bg-slate-800 p-1">1</div>

<div v-click="[2, 3]" class="text-teal-300">➜</div>
<div class="bg-slate-800 p-1">Bera</div>
<div class="bg-slate-800 p-1">2</div>

<div v-click="[3, 4]" class="text-teal-300">➜</div>
<div class="bg-slate-800 p-1">Cato</div>
<div class="bg-slate-800 p-1">3</div>

</div>

<SectionTitle class="text-purple-300 text-sm mt-2">Console Output</SectionTitle>

<div class="bg-black/40 rounded-lg px-3 py-1 font-mono text-xs">

<div v-click="1">Arin: 1</div>
<div v-click="2">Bera: 2</div>
<div v-click="3">Cato: 3</div>

</div>

</div>

</CardGrid>

<SectionTitle class="text-teal-300 text-sm mt-2 mb-1">Execution Trace</SectionTitle>

<div class="grid grid-cols-[0.7fr_1fr_1fr_1fr_1.5fr] gap-1 text-center text-xs">

<div class="bg-slate-700 p-1 font-semibold">Iteration</div>
<div class="bg-slate-700 p-1 font-semibold">Read()</div>
<div class="bg-slate-700 p-1 font-semibold">name</div>
<div class="bg-slate-700 p-1 font-semibold">level</div>
<div class="bg-slate-700 p-1 font-semibold">Operation</div>

<div v-click="1" class="bg-slate-800 p-1">1</div>
<div v-click="1" class="bg-slate-800 p-1 text-green-400">true</div>
<div v-click="1" class="bg-slate-800 p-1 text-purple-300">"Arin"</div>
<div v-click="1" class="bg-slate-800 p-1 text-blue-300">1</div>
<div v-click="1" class="bg-slate-800 p-1">WriteLine()</div>

<div v-click="2" class="bg-slate-800 p-1">2</div>
<div v-click="2" class="bg-slate-800 p-1 text-green-400">true</div>
<div v-click="2" class="bg-slate-800 p-1 text-purple-300">"Bera"</div>
<div v-click="2" class="bg-slate-800 p-1 text-blue-300">2</div>
<div v-click="2" class="bg-slate-800 p-1">WriteLine()</div>

<div v-click="3" class="bg-slate-800 p-1">3</div>
<div v-click="3" class="bg-slate-800 p-1 text-green-400">true</div>
<div v-click="3" class="bg-slate-800 p-1 text-purple-300">"Cato"</div>
<div v-click="3" class="bg-slate-800 p-1 text-blue-300">3</div>
<div v-click="3" class="bg-slate-800 p-1">WriteLine()</div>

<div v-click="4" class="bg-slate-800 p-1">—</div>
<div v-click="4" class="bg-slate-800 p-1 text-red-400">false</div>
<div v-click="4" class="bg-slate-800 p-1">—</div>
<div v-click="4" class="bg-slate-800 p-1">—</div>
<div v-click="4" class="bg-slate-800 p-1 text-red-400">Exit loop</div>

</div>

<Callout v-click="4" class="mt-2 bg-teal-900/20 border-teal-400 px-3 py-1 text-sm">

Variablerne oprettes i hver iteration. Hvis værdierne skal bevares efter loopet, skal programmet selv gemme dem.

</Callout>

---
layout: default
---

<div class="text-blue-300">

# Opslag af en enkelt række

</div>

Ved opslag på en Primary Key forventer vi højst én række. Vi kan derfor anvende en if-statement frem for et while-loop.

<div class="grid grid-cols-[1.3fr_1fr] gap-4 mt-2 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|2-3|7-11|12-13|all}
using var command = connection.CreateCommand();
command.CommandText = "SELECT Name, Level FROM Character "
                    + "WHERE CharacterID = 1;";

using var reader = command.ExecuteReader();

if (reader.Read())
{
    string name = reader.GetString(0);
    int level = reader.GetInt32(1);
}
else
    Console.WriteLine("Character not found");
```

</div>

<div>

<div class="text-purple-300 font-semibold mb-1">
Result Set
</div>

<div class="grid grid-cols-2 gap-px text-center text-sm">

<div class="bg-slate-700 p-1">Name</div>
<div class="bg-slate-700 p-1">Level</div>

<div class="bg-teal-900/60 p-1">Arin</div>
<div class="bg-teal-900/60 p-1">1</div>

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mt-2 text-sm">

<div v-click="2">

<div class="text-green-400 font-semibold">
Read() == true
</div>

En række findes, og værdierne kan aflæses.

</div>

<div v-click="3" class="mt-2">

<div class="text-amber-300 font-semibold">
Read() == false
</div>

Ingen matchende række blev fundet.

</div>

</div>

</div>

</div>

<div class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

**if:** Opslag af en enkelt række.  
**while:** Iteration gennem et resultatsæt.

</div>

---
layout: default
---

<div class="text-blue-300">

# Samlet eksempel: Læsning fra databasen

</div>

<CardGrid class="grid-cols-2 gap-4 items-start">

<CodeColumn>

<SectionTitle class="text-teal-300 text-sm mb-1">1. Establish Connection</SectionTitle>

```csharp
using Microsoft.Data.Sqlite;

string databasePath = Path.Combine(
    AppContext.BaseDirectory, "RealmQuest.db");

var builder = new SqliteConnectionStringBuilder
{
    DataSource = databasePath,
    Mode = SqliteOpenMode.ReadWrite,
    ForeignKeys = true
};

using var connection =
    new SqliteConnection(builder.ToString());
connection.Open();
```

</CodeColumn>

<CodeColumn>

<SectionTitle class="text-teal-300 text-sm mb-1">2. Execute and Process</SectionTitle>

```csharp
using var command = connection.CreateCommand();

command.CommandText =
    "SELECT Name, Level FROM Character " +
    "ORDER BY CharacterID";

using var reader = command.ExecuteReader();

while (reader.Read())
{
    string name = reader.GetString(0);
    int level = reader.GetInt32(1);
    Console.WriteLine($"{name}: {level}");
}
```

</CodeColumn>

</CardGrid>

<CardGrid class="grid-cols-[1fr_2fr] gap-4 mt-2 items-start">

<InfoBox class="px-3 py-2">

<SectionTitle class="text-purple-300 text-sm">Console Output</SectionTitle>

<div class="font-mono text-xs leading-tight mt-1">

<div>Arin: 1</div>
<div>Bera: 2</div>
<div>Cato: 3</div>

</div>

</InfoBox>

<Callout class="bg-teal-900/20 border-teal-400 px-3 py-2 text-sm">

De to kodeblokke udgør tilsammen et komplet Program.cs. Using declarations sikrer automatisk frigivelse af reader, command og connection.

</Callout>

</CardGrid>

---
layout: default
---

<div class="text-blue-300">

# Ændring af data med ExecuteNonQuery

</div>

- `ExecuteNonQuery()` anvendes typisk til SQL-kommandoer, der ændrer data frem for at returnere et resultatsæt.

- Arin gennemfører en quest og modtager 100 XP.

<div class="grid grid-cols-[1.3fr_1fr] gap-4 mt-3 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-teal-300 font-semibold mb-2">
C# Application
</div>

```csharp {all|1|3-7|9|all}
using var command = connection.CreateCommand();

command.CommandText = """
    UPDATE Character
    SET XP = XP + 100
    WHERE CharacterID = 1;
    """;

int affectedRows = command.ExecuteNonQuery();
```

</div>

<div>

<div class="text-purple-300 font-semibold mb-2">
Database — Character
</div>

<div class="text-sm text-slate-400">
Before
</div>

| CharacterID | Name | XP |
|---|---|---|
| 1 | Arin | 0 |
| 2 | Bera | 150 |

<div v-click="3">

<div class="text-sm text-slate-400 mt-2">
After
</div>

| CharacterID | Name | XP |
|---|---|---|
| 1 | Arin | <span class="text-green-400 font-semibold">100</span> |
| 2 | Bera | 150 |

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mt-2 text-sm">

Return value: <span class="text-green-400 font-semibold">1</span>

</div>

</div>

</div>

</div>

<div v-click="3" class="mt-3 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-4 py-2">

`ExecuteNonQuery()` udfører SQL-kommandoen og returnerer antallet af påvirkede rækker som en `int`.

</div>




---
layout: default
---

<div class="text-blue-300">

# Håndtering af påvirkede rækker

</div>

Returværdien fra `ExecuteNonQuery()` gør det muligt for applikationen at reagere på resultatet af en databaseoperation.

<div class="grid grid-cols-[1.2fr_1fr] gap-4 mt-3 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-teal-300 font-semibold mb-1">
C# Application
</div>

```csharp {all|3-4|5-6|7-8|all}
int affectedRows = command.ExecuteNonQuery();

if (affectedRows == 1)
    Console.WriteLine("Character updated");
else if (affectedRows == 0)
    Console.WriteLine("Character not found");
else
    Console.WriteLine("Multiple rows updated");
```

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3 text-sm">

<div v-click="1">

<div class="text-green-400 font-semibold">
affectedRows == 1
</div>

Én række er blevet opdateret.

</div>

<div v-click="2" class="mt-2">

<div class="text-amber-300 font-semibold">
affectedRows == 0
</div>

Ingen rækker matchede WHERE-betingelsen.

</div>

<div v-click="3" class="mt-2">

<div class="text-purple-300 font-semibold">
affectedRows > 1
</div>

Flere rækker er blevet opdateret.

</div>

</div>

</div>

<div class="mt-3 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-2 text-sm">

- Ved UPDATE på en Primary Key forventer vi højst én påvirket række.
- 0 påvirkede rækker er ikke i sig selv en exception.

</div>






---
layout: default
---

<div class="text-blue-300">

# Oprettelse og sletning af data

</div>

INSERT og DELETE udføres også med `ExecuteNonQuery()`, som returnerer antallet af påvirkede rækker.

<div class="grid grid-cols-2 gap-4 mt-2 items-start [&_.slidev-code]:text-[13px]">

<div class="min-w-0">

<div class="text-teal-300 font-semibold mb-1">
INSERT
</div>

```csharp
using var command = connection.CreateCommand();
command.CommandText = """
    INSERT INTO Player
    (Username, Email, CreatedDate)
    VALUES ('Nova', 'nova@example.com',
            '2026-04-01');
    """;
int inserted = command.ExecuteNonQuery();
```

<div class="text-sm">

- `0`: Ingen rækker blev indsat.
- `1`: Én række blev indsat.
- `> 1`: Flere rækker blev indsat.

</div>

</div>

<div class="min-w-0">

<div class="text-teal-300 font-semibold mb-1">
DELETE
</div>

```csharp
using var command = connection.CreateCommand();
command.CommandText = """
    DELETE FROM Player
    WHERE Username = 'Nova';
    """;
int deleted = command.ExecuteNonQuery();
```

<div class="text-sm">

- `0`: Ingen rækker blev slettet.
- `1`: Én række blev slettet.
- `> 1`: Flere rækker blev slettet.

</div>

</div>

</div>

<div class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

Returværdien afhænger af SQL-kommandoen. Ved INSERT returneres antallet af indsatte rækker, ikke den genererede Primary Key.

</div>



---
layout: default
---

<div class="text-blue-300">

# Hentning af en enkelt værdi med ExecuteScalar

</div>

`ExecuteScalar()` anvendes, når applikationen kun har brug for en enkelt værdi fra et resultatsæt.

<div class="grid grid-cols-[1.3fr_1fr] gap-4 mt-2 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-teal-300 font-semibold mb-1">
C# Application
</div>

```csharp {all|3-4|6|7|all}
using var command = connection.CreateCommand();

command.CommandText =
    "SELECT COUNT(*) FROM Character";

object? result = command.ExecuteScalar();
long count = (long)result!;

Console.WriteLine(count);
```

</div>

<div>

<div class="text-purple-300 font-semibold mb-1">
Result Set
</div>

<div class="grid grid-cols-1 gap-px text-center text-sm">

<div class="bg-slate-700 p-1 font-semibold">
COUNT(*)
</div>

<div class="bg-teal-900/60 text-teal-300 p-1">
10
</div>

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mt-2 text-sm">

<div v-click="2">

<div class="text-teal-300 font-semibold">
Return Value
</div>

Værdien 10 returneres som `object`.

</div>

<div v-click="3" class="mt-2">

<div class="text-teal-300 font-semibold">
Type Conversion
</div>

SQLite returnerer COUNT som `long`.

</div>

</div>

</div>

</div>

<div class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

Vi behøver ikke en DataReader eller et while-loop for at hente en enkelt værdi.

</div>



---
layout: default
---

<div class="text-blue-300">

# Hvordan ExecuteScalar aflæser et resultatsæt

</div>

`ExecuteScalar()` returnerer værdien fra den første kolonne i den første række, uanset hvor mange rækker og kolonner resultatsættet indeholder.

<div class="grid grid-cols-2 gap-4 mt-3 items-start">

<div>

<div class="text-teal-300 font-semibold mb-1">
SQL Statement
</div>

```sql
SELECT Name, Level
FROM Character
ORDER BY CharacterID;
```

<div class="text-teal-300 font-semibold mt-3 mb-1">
C# Application
</div>

```csharp
object? result = command.ExecuteScalar();
```

<div v-click="1" class="bg-black/40 rounded-lg px-3 py-2 font-mono text-sm mt-2">

result = "Arin"

</div>

</div>

<div>

<div class="text-purple-300 font-semibold mb-2">
Result Set
</div>

<div class="grid grid-cols-2 gap-1 text-center">

<div class="bg-slate-700 p-2 font-semibold">Name</div>
<div class="bg-slate-700 p-2 font-semibold">Level</div>

<div class="bg-teal-900/60 border border-teal-400 p-2 text-teal-300 font-semibold">Arin</div>
<div class="bg-slate-800 p-2 text-slate-400">1</div>

<div class="bg-slate-800 p-2 text-slate-400">Bera</div>
<div class="bg-slate-800 p-2 text-slate-400">2</div>

<div class="bg-slate-800 p-2 text-slate-400">Cato</div>
<div class="bg-slate-800 p-2 text-slate-400">3</div>

</div>

<div v-click="1" class="text-teal-300 text-sm mt-2">

↑ Kun den fremhævede værdi returneres.

</div>

</div>

</div>

<div class="mt-3 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-2 text-sm">

Valget mellem ExecuteReader og ExecuteScalar afhænger af, hvilke værdier applikationen har brug for fra resultatsættet.

</div>


---
layout: default
---

<div class="text-blue-300">

# Håndtering af returværdien fra ExecuteScalar

</div>

Returværdien fra `ExecuteScalar()` afhænger både af, om forespørgslen finder en række, og hvilken værdi rækken indeholder.

<div class="grid grid-cols-[1.2fr_1fr] gap-4 mt-3 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-teal-300 font-semibold mb-1">
C# Application
</div>

```csharp {all|3-4|5-6|7-8|all}
object? result = command.ExecuteScalar();

if (result is null)
    Console.WriteLine("No matching row");
else if (result is DBNull)
    Console.WriteLine("SQL NULL");
else
    Console.WriteLine(result);
```

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3 text-sm">

<div v-click="1">

<div class="text-amber-300 font-semibold">
null
</div>

Resultatsættet indeholder ingen rækker.

</div>

<div v-click="2" class="mt-2">

<div class="text-purple-300 font-semibold">
DBNull.Value
</div>

En række findes, men kolonnen indeholder SQL NULL.

</div>

<div v-click="3" class="mt-2">

<div class="text-green-400 font-semibold">
Value
</div>

En konkret værdi, eksempelvis en string eller long.

</div>

</div>

</div>

<div class="mt-3 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-2 text-sm">

En forespørgsel uden match og en række med SQL NULL er to forskellige situationer. Ingen af dem er nødvendigvis en fejl.

</div>
