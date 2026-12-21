---
theme: default
colorSchema: dark
aspectRatio: 16/9
layout: cover
transition: fade
selectable: true
---

<div class="text-blue-300">

# Databaseprogrammering

</div>

<div class="text-teal-300">

## ADO.net Databaseadgang, SQL Parameters, CRUD og Data Mapping.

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

- I den foregående uge har vi arbejdet med:
  - Modellering og implementering af relationelle databaser.
  - SQL til at oprette, hente, ændre og slette data.
  - Manuel databaseadgang gennem DB Browser for SQLite.

- I en applikation skal disse operationer i stedet kunne udføres **programmatisk**.

<SectionTitle class="text-teal-300 mt-3">Eksempler fra computerspil:</SectionTitle>

<CardGrid class="grid-cols-2 gap-1 mt-1">

<InfoBox class="p-3">

<strong class="text-purple-300">
Character Selection
</strong>

- Hente en spillers karakterer.

</InfoBox>

<InfoBox class="p-3">

<strong class="text-purple-300">
Character Progression
</strong>

- Gemme en karakters level og XP.

</InfoBox>

<InfoBox class="p-3">

<strong class="text-purple-300">
Quest System
</strong>

- Registrere gennemførte quests.

</InfoBox>

<InfoBox class="p-3">

<strong class="text-purple-300">
Inventory System
</strong>

- Tilføje og fjerne genstande.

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

- **Samme database og SQL-operationer** – forskellig måde at initiere operationerne og anvende resultaterne på.

</Callout>

---
layout: default
---

<div class="text-blue-300">

# Eksempel på databaseprogrammering

</div>

- En spiller logger ind i RealmQuest og skal vælge en af sine karakterer.

<CardGrid class="grid-cols-[1.2fr_1fr_1fr] gap-3 mt-4 items-start">

<InfoBox class="p-3">

<SectionTitle class="text-teal-300 mb-2">1. Database</SectionTitle>

<div class="text-purple-300 text-sm">
Character
</div>

<div class="text-sm">

| ID | PlayerID | Name | Level |
|---|---|---|---|
| 1 | <span v-mark.circle.teal="1">1</span> | <span v-mark.underline.teal="2">Arin</span> | 1 |
| 2 | <span v-mark.circle.teal="1">1</span> | <span v-mark.underline.purple="2">Bera</span> | 2 |
| 3 | 2 | Cato | 3 |

</div>

</InfoBox>

<Stack class="gap-3">

<InfoBox v-click="1" class="p-3">

<SectionTitle class="text-teal-300 mb-2">2. SQL-statement</SectionTitle>

```sql {3}
SELECT Name, Level
FROM Character
WHERE PlayerID = 1;
```

</InfoBox>

<InfoBox v-click="2" class="p-3">

<SectionTitle class="text-teal-300">3. Result Set</SectionTitle>

<div class="text-sm">

| Name | Level |
|---|---|
| <span v-mark.underline.teal="2">Arin</span> | 1 |
| <span v-mark.underline.purple="2">Bera</span> | 2 |

</div>

</InfoBox>

</Stack>

<InfoBox v-click="3" class="p-3">

<SectionTitle class="text-purple-300 mb-3">4. Character Selection</SectionTitle>

<Stack class="gap-2">

<div class="bg-slate-700 border border-blue-400 rounded p-2">

**<span v-mark.underline.teal="3">Arin</span>**

<span class="text-gray-400 text-sm">Level 1</span>

</div>

<div class="bg-slate-700 rounded p-2">

**<span v-mark.underline.purple="3">Bera</span>**

<span class="text-gray-400 text-sm">Level 2</span>

</div>

<div class="bg-blue-800 rounded text-center py-1 text-sm">
Enter Game
</div>

</Stack>

</InfoBox>

</CardGrid>

<Callout v-click="4" class="mt-1 bg-teal-900/20 border-teal-400 px-4 py-1">

- Applikationen udfører SQL, behandler resultatet og anvender data i brugergrænsefladen.

</Callout>


---
layout: default
---

<div class="text-blue-300">

# Kommunikation med databasen

</div>

- For at udføre databaseoperationer skal applikationen kunne kommunikere med et **Database Management System (DBMS)**.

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

- ADO.NET indeholder en række centrale komponenter til udførelse af databaseoperationer.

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

- Vi anvender en almindelig C# Console Application til at arbejde med databaseprogrammering.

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

- Microsoft.Data.Sqlite kan anvendes i forskellige typer .NET-applikationer, herunder Console Applications og MonoGame.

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

- Vi anvender databasefilen fra den foregående uges arbejde med SQL.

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

- Indholdet af en Connection String afhænger af den anvendte Data Provider.

</Callout>

---
layout: default
---

<div class="text-blue-300">

# Etablering af en databaseforbindelse

</div>

- En forbindelse til SQLite repræsenteres af klassen **SqliteConnection**.

```csharp {all|1|3|5|6}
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

- C# understøtter to syntakser til automatisk frigivelse af ressourcer.

<CardGrid class="grid-cols-2 gap-4 mt-3 [&_.slidev-code]:text-[13px] [&_.slidev-code]:leading-relaxed">

<div class="min-w-0">

<SectionTitle class="text-teal-300 mb-2">Using statement</SectionTitle>

```csharp 
void LoadCharacters()
{
    using (var connection = new SqliteConnection(cs))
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
    using var connection = new SqliteConnection(cs);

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

- Vi anvender primært **using declarations** i vores databaseprogrammering.

</Callout>

---
layout: default
---

<div class="text-blue-300">

# Placering af databasefilen

</div>

- Når vi angiver et filnavn i vores connection string, anvender vi en relativ sti.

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

- Vi kan inkludere databasefilen i vores C#-projekt og konfigurere den til at blive kopieret til programmets output directory.

<CardGrid class="grid-cols-2 gap-4 mt-3">

<div>

<SectionTitle class="text-teal-300 mb-2">Project Directory</SectionTitle>

```text
📂RealmQuest/
├── Program.cs
├── RealmQuest.csproj
└── RealmQuest.db
```

</div>

<div
    v-motion
    :initial="{ opacity: 0, y: 8 }"
    :click-1="{ opacity: 1, y: 0, transition: { delay: 350, duration: 350 } }"
>

<SectionTitle class="text-teal-300 mb-2">Output Directory</SectionTitle>

```text
📂bin/Debug/net10.0/
├── RealmQuest.exe
├── RealmQuest.dll
├── RealmQuest.db
└── ...
```

</div>

</CardGrid>

<div class="relative w-[720px] h-[105px] mx-auto mt-3 text-sm">

<div class="absolute left-0 top-[30px] w-[180px] bg-amber-900/30 border border-amber-400 rounded-lg p-2 text-center">

<div class="text-amber-300 font-semibold">Project Database</div>
RealmQuest.db

</div>

<div
    v-motion
    :initial="{ opacity: 0 }"
    :click-1="{ opacity: 1, transition: { duration: 200 } }"
    class="absolute left-[180px] top-[48px] w-[180px] text-center text-slate-400"
>

<div class="text-xs">Build / Copy</div>
<div>──────────→</div>

</div>

<div
    v-motion
    :initial="{ x: 0, opacity: 0 }"
    :click-1="{ x: 360, opacity: 1, transition: { duration: 700 } }"
    class="absolute left-0 top-[30px] w-[180px] bg-amber-900/30 border border-amber-400 rounded-lg p-2 text-center"
>

<div class="text-amber-300 font-semibold">Runtime Database</div>
RealmQuest.db

</div>

<div
    v-motion
    :initial="{ opacity: 0 }"
    :click-1="{ opacity: 1, transition: { delay: 700, duration: 200 } }"
    class="absolute left-[540px] top-[48px] w-[30px] text-center text-slate-400"
>
→
</div>

<div
    v-motion
    :initial="{ opacity: 0, x: 10 }"
    :click-1="{ opacity: 1, x: 0, transition: { delay: 800, duration: 300 } }"
    class="absolute left-[570px] top-[30px] w-[150px] bg-blue-900/30 border border-blue-400 rounded-lg p-2 text-center"
>

<div class="text-blue-300 font-semibold">C# Application</div>
Database Access

</div>

</div>

<Callout v-click="2" class="mt-2 bg-amber-900/20 border-amber-400 px-4 py-2">

- Programmet arbejder på kopien i outputmappen.
- Ændringer i denne database påvirker ikke automatisk den oprindelige databasefil i projektmappen.

</Callout>



---
layout: default
---

<div class="text-blue-300">

# Konfiguration af databasefilen

</div>

- Visual Studio kan automatisk kopiere databasefilen til outputmappen ved build.

<CardGrid class="grid-cols-2 gap-4 mt-2 items-start">

<div>

<SectionTitle class="text-teal-300 mb-1">Visual Studio</SectionTitle>

<img
  src="./images/copyIfNewer.png"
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

- Indstillingen gemmes i projektfilen og anvendes af .NETs build-system.

</CodeColumn>

</CardGrid>

<Callout class="mt-2 bg-amber-900/20 border-amber-400 px-3 py-1">

**Bemærk:** Copy always kan overskrive runtime-databasen ved build. Copy if newer kan overskrive den, hvis kildefilen er nyere. Clean og Rebuild kan desuden fjerne outputfilen.

</Callout>

---
layout: default
---

<div class="text-blue-300">

# En pålidelig sti til databasen

</div>

- Vi kan konstruere en absolut sti til databasefilen med udgangspunkt i programmets base directory.

```csharp {all|1-4|6-7}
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

- `SqliteConnectionStringBuilder` gør det muligt at konstruere en connection string gennem properties frem for manuel sammensætning af tekst.

<CardGrid class="grid-cols-[1.1fr_1fr] gap-4 mt-4 items-start">

<CodeColumn>

```csharp {all|3|4|5}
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

- Angiver placeringen af databasefilen.

</div>

<div v-click="2" class="mt-3">

<SectionTitle class="text-teal-300">Mode</SectionTitle>

- Tillader læsning og skrivning, men kræver, at databasefilen eksisterer.

</div>

<div v-click="3" class="mt-3">

<SectionTitle class="text-teal-300">ForeignKeys</SectionTitle>

- Aktiverer håndhævelse af foreign key constraints på forbindelsen.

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

```csharp {all|1|3-4|6-11|13-15}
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

- Giver adgang til SQLite-specifikke klasser.

</div>

<div v-click="2" class="mt-2">

<SectionTitle class="text-teal-300">Database Path</SectionTitle>

- Konstruerer en absolut sti til databasefilen.

</div>

<div v-click="3" class="mt-2">

<SectionTitle class="text-teal-300">Connection String</SectionTitle>

- Konfigurerer placering, adgangstilstand og foreign keys.

</div>

<div v-click="4" class="mt-2">

<SectionTitle class="text-teal-300">Connection</SectionTitle>

- Opretter og åbner forbindelsen med automatisk frigivelse.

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

- En `SqliteCommand` kan oprettes direkte gennem en eksisterende databaseforbindelse.

```csharp {all|1|3-4}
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

- ADO.NET tilbyder forskellige metoder til udførelse af SQL, afhængigt af hvilken type resultat vi ønsker at behandle.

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

- `ExecuteReader()` udfører SQL-kommandoen og returnerer en `SqliteDataReader`.

<SectionTitle class="text-purple-300 text-sm mb-1">Database Table — Character</SectionTitle>

<div class="grid grid-cols-[1.2fr_0.8fr_1fr_0.6fr_0.6fr_0.6fr_0.9fr_0.9fr_1.1fr] gap-px text-center text-xs">

<div class="bg-slate-700 p-1">CharacterID</div>
<div class="bg-slate-700 p-1">PlayerID</div>
<div v-mark.teal="1" class="bg-slate-700 p-1">Name</div>
<div v-mark.teal="1" class="bg-slate-700 p-1">Level</div>
<div class="bg-slate-700 p-1">XP</div>
<div class="bg-slate-700 p-1">Gold</div>
<div class="bg-slate-700 p-1">Strength</div>
<div class="bg-slate-700 p-1">Dexterity</div>
<div class="bg-slate-700 p-1">Intelligence</div>

<div class="bg-slate-800 p-1">1</div>
<div class="bg-slate-800 p-1">1</div>
<div class="bg-slate-800 p-1">Arin</div>
<div class="bg-slate-800 p-1">1</div>
<div class="bg-slate-800 p-1">0</div>
<div class="bg-slate-800 p-1">100</div>
<div class="bg-slate-800 p-1">10</div>
<div class="bg-slate-800 p-1">8</div>
<div class="bg-slate-800 p-1">6</div>

<div class="bg-slate-800 p-1">2</div>
<div class="bg-slate-800 p-1">1</div>
<div class="bg-slate-800 p-1">Bera</div>
<div class="bg-slate-800 p-1">2</div>
<div class="bg-slate-800 p-1">150</div>
<div class="bg-slate-800 p-1">250</div>
<div class="bg-slate-800 p-1">6</div>
<div class="bg-slate-800 p-1">12</div>
<div class="bg-slate-800 p-1">8</div>

<div class="bg-slate-800 p-1">3</div>
<div class="bg-slate-800 p-1">2</div>
<div class="bg-slate-800 p-1">Cato</div>
<div class="bg-slate-800 p-1">3</div>
<div class="bg-slate-800 p-1">350</div>
<div class="bg-slate-800 p-1">400</div>
<div class="bg-slate-800 p-1">8</div>
<div class="bg-slate-800 p-1">6</div>
<div class="bg-slate-800 p-1">14</div>

</div>

<CardGrid class="grid-cols-[1.5fr_1fr] gap-4 mt-2 items-start">

<CodeColumn>

<SectionTitle class="text-teal-300 text-sm mb-1">C# Application</SectionTitle>

```csharp {all|3-4|5}
using var command = connection.CreateCommand();

command.CommandText = "SELECT Name, Level FROM Character "
                    + "ORDER BY CharacterID";
using var reader = command.ExecuteReader();
```

<div v-click="1" class="text-sm mt-2">

- SELECT angiver, hvilke kolonner resultatsættet skal indeholde.

</div>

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

- DataReaderen giver adgang til SQL-kommandoens resultatsæt, ikke hele databasetabellen.
- DataReaderen starter før den første række.

</Callout>



---
layout: default
---

<div class="text-blue-300">

# Navigation i et resultatsæt

</div>

- `Read()` forsøger at flytte DataReaderen til næste række og returnerer `true`, hvis en række er tilgængelig.

<CardGrid class="grid-cols-2 gap-5 mt-3 items-start">

<div>

<SectionTitle class="text-purple-300 text-sm mb-2">Result Set</SectionTitle>

<div class="relative pl-[28px]">

<div
    v-motion
    :initial="{ y: 0 }"
    :click-1="{ y: 32 }"
    :click-2="{ y: 64 }"
    :click-3="{ y: 96 }"
    :click-4="{ y: 128 }"
    class="absolute left-0 top-[32px] h-[32px] flex items-center text-teal-300"
>
    ➜
</div>

<div class="grid grid-cols-2 text-center text-sm">

<div class="h-[32px] flex items-center justify-center bg-teal-900/60 border border-slate-900 font-semibold">Name</div>
<div class="h-[32px] flex items-center justify-center bg-teal-900/60 border border-slate-900 font-semibold">Level</div>

<div class="col-span-2 h-[32px] flex items-center justify-center border border-dashed border-slate-600 text-slate-400">
Before first row
</div>

<div class="h-[32px] flex items-center justify-center bg-slate-800 border border-slate-900">Arin</div>
<div class="h-[32px] flex items-center justify-center bg-slate-800 border border-slate-900">1</div>

<div class="h-[32px] flex items-center justify-center bg-slate-800 border border-slate-900">Bera</div>
<div class="h-[32px] flex items-center justify-center bg-slate-800 border border-slate-900">2</div>

<div class="h-[32px] flex items-center justify-center bg-slate-800 border border-slate-900">Cato</div>
<div class="h-[32px] flex items-center justify-center bg-slate-800 border border-slate-900">3</div>

<div class="col-span-2 h-[32px] flex items-center justify-center border border-dashed border-slate-600 text-slate-400">
End of result set
</div>

</div>

</div>

<div class="mt-1 text-teal-300 text-xs">
➜ DataReader position
</div>

</div>

<div>

<SectionTitle class="text-teal-300 text-sm mb-2">Method Calls</SectionTitle>

<div class="grid grid-cols-[1.3fr_0.7fr_1fr] gap-px text-xs">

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

- Når DataReaderen er placeret på en række, kan vi tilgå de enkelte kolonneværdier.

<CardGrid class="grid-cols-[1fr_1.2fr] gap-4 mt-3 items-start">

<div>

<SectionTitle class="text-purple-300 mb-2">Current Row</SectionTitle>

| Column Index | <span v-mark.circle.teal="1">0</span> | <span v-mark.circle.purple="2">1</span> |
|---|---|---|
| Column Name | Name | Level |
| Value | <span v-mark.underline.teal="1">Arin</span> | <span v-mark.underline.purple="2">1</span> |

<div class="mt-3 bg-slate-800/60 border border-slate-600 rounded-lg p-3 text-sm">

<SectionTitle class="text-teal-300">Column Index</SectionTitle>

- Kolonneindekset starter ved 0.
- Indekset følger kolonnernes rækkefølge i resultatsættet.

</div>

</div>

<CodeColumn>

<SectionTitle class="text-teal-300 mb-1">Indexer</SectionTitle>

```csharp {all|1|2|all}
object name = reader[0];
object level = reader[1];
```

<div class="text-sm">

- Returnerer kolonneværdierne som `object`.

</div>

<div v-click="3" class="mt-3">

<SectionTitle class="text-teal-300 mb-1">Typed Getters</SectionTitle>

```csharp
string name = reader.GetString(0);
int level = reader.GetInt32(1);
```

<div class="text-sm">

- Returnerer værdierne som specifikke C#-datatyper.

</div>

</div>

</CodeColumn>

</CardGrid>

<Callout v-click="3" class="mt-2 bg-teal-900/20 border-teal-400 px-3 py-2 text-sm">

- Indexer og Typed Getters er alternative måder at aflæse kolonneværdier på.
- Typed Getters returnerer værdierne med den ønskede C#-datatype.

</Callout>


---
layout: default
---

<div class="text-blue-300">

# Datatyper i SQLite og C#

</div>

- Databasens værdier skal repræsenteres med passende datatyper i C#. SQLite arbejder med fem grundlæggende Storage Classes.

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

# Iteration gennem et resultatsæt

</div>

- Ved at kombinere `Read()` med et while-loop kan vi aflæse og behandle alle rækker i resultatsættet.

<CardGrid class="grid-cols-[1.3fr_1fr] gap-3 mt-2 items-start">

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

<div v-click="4" class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm leading-tight">

- Variablerne oprettes i hver iteration.
- Skal værdierne bevares efter loopet, skal programmet selv gemme dem.

</div>

</CodeColumn>

<div>

<SectionTitle class="text-purple-300 text-sm mb-1">Result Set</SectionTitle>

<div class="grid grid-cols-[24px_1fr_1fr] gap-px text-center text-xs">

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

<SectionTitle class="text-purple-300 text-sm mt-2 mb-1">Console Output</SectionTitle>

<div class="bg-black/40 rounded-lg px-3 py-1 font-mono text-xs">

<div v-click="1">Arin: 1</div>
<div v-click="2">Bera: 2</div>
<div v-click="3">Cato: 3</div>

</div>

</div>

</CardGrid>

<SectionTitle class="text-teal-300 text-sm mt-2 mb-1">Execution Trace</SectionTitle>

<div class="grid grid-cols-[0.7fr_1fr_1fr_1fr_1.5fr] gap-px text-center text-xs">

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
<div v-click="4" v-mark.red="4" class="bg-slate-800 p-1 text-red-400">false</div>
<div v-click="4" class="bg-slate-800 p-1">—</div>
<div v-click="4" class="bg-slate-800 p-1">—</div>
<div v-click="4" class="bg-slate-800 p-1 text-red-400">Exit loop</div>

</div>


---
layout: default
---

<div class="text-blue-300">

# Iteration gennem et resultatsæt

</div>

- Ved at kombinere `Read()` med et while-loop kan vi aflæse og behandle alle rækker i resultatsættet.

<CardGrid class="grid-cols-[1.3fr_1fr] gap-3 mt-2 items-start">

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

<div v-click="4" class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm leading-tight">

- Variablerne oprettes i hver iteration.
- Skal værdierne bevares efter loopet, skal programmet selv gemme dem.

</div>

</CodeColumn>

<div>

<SectionTitle class="text-purple-300 text-sm mb-1">Result Set</SectionTitle>

<div class="relative pl-[24px]">

<div
    v-motion
    :initial="{ y: 0 }"
    :click-1="{ y: 24 }"
    :click-2="{ y: 48 }"
    :click-3="{ y: 72 }"
    :click-4="{ y: 96 }"
    class="absolute left-0 top-[24px] h-[24px] flex items-center text-teal-300"
>
    ➜
</div>

<div class="grid grid-cols-2 text-center text-xs">

<div class="h-[24px] flex items-center justify-center bg-teal-900/60 border border-slate-900 font-semibold">Name</div>
<div class="h-[24px] flex items-center justify-center bg-teal-900/60 border border-slate-900 font-semibold">Level</div>

<div class="col-span-2 h-[24px] flex items-center justify-center border border-dashed border-slate-600 text-slate-400">
Before first row
</div>

<div class="h-[24px] flex items-center justify-center bg-slate-800 border border-slate-900">Arin</div>
<div class="h-[24px] flex items-center justify-center bg-slate-800 border border-slate-900">1</div>

<div class="h-[24px] flex items-center justify-center bg-slate-800 border border-slate-900">Bera</div>
<div class="h-[24px] flex items-center justify-center bg-slate-800 border border-slate-900">2</div>

<div class="h-[24px] flex items-center justify-center bg-slate-800 border border-slate-900">Cato</div>
<div class="h-[24px] flex items-center justify-center bg-slate-800 border border-slate-900">3</div>

<div class="col-span-2 h-[24px] flex items-center justify-center border border-dashed border-slate-600 text-slate-400">
End of result set
</div>

</div>

</div>

<SectionTitle class="text-purple-300 text-sm mt-2 mb-1">Console Output</SectionTitle>

<div class="bg-black/40 rounded-lg px-3 py-1 font-mono text-xs">

<div v-click="1">Arin: 1</div>
<div v-click="2">Bera: 2</div>
<div v-click="3">Cato: 3</div>

</div>

</div>

</CardGrid>

<SectionTitle class="text-teal-300 text-sm mt-2 mb-1">Execution Trace</SectionTitle>

<div class="grid grid-cols-[0.7fr_1fr_1fr_1fr_1.5fr] gap-px text-center text-xs">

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
<div v-click="4" v-mark.red="4" class="bg-slate-800 p-1 text-red-400">false</div>
<div v-click="4" class="bg-slate-800 p-1">—</div>
<div v-click="4" class="bg-slate-800 p-1">—</div>
<div v-click="4" class="bg-slate-800 p-1 text-red-400">Exit loop</div>

</div>


---
layout: default
---

<div class="text-blue-300">

# Opslag af en enkelt række

</div>

- Ved opslag på en Primary Key forventer vi højst én række. Vi kan derfor anvende en if-statement frem for et while-loop.

<div class="grid grid-cols-[1.3fr_1fr] gap-4 mt-2 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|2-3|7-11|12-13}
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

```csharp {all|4,6|5|9}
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
| <span v-mark.circle.teal="1">1</span> | Arin | <span v-mark.circle.amber="2">0</span> |
| 2 | Bera | 150 |

<div v-click="3">

<div class="text-sm text-slate-400 mt-2">
After
</div>

| CharacterID | Name | XP |
|---|---|---|
| 1 | Arin | <span v-mark.circle.green="3" class="text-green-400 font-semibold">100</span> |
| 2 | Bera | 150 |

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mt-2 text-sm">

Return value: <span v-mark.circle.purple="3" class="text-green-400 font-semibold">1</span>

</div>

</div>

</div>

</div>

<div v-click="3" class="mt-3 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-4 py-2">

- `ExecuteNonQuery()` udfører SQL-kommandoen og returnerer antallet af påvirkede rækker som en `int`.

</div>

---
layout: default
---

<div class="text-blue-300">

# Håndtering af påvirkede rækker

</div>

- Returværdien fra `ExecuteNonQuery()` gør det muligt for applikationen at reagere på resultatet af en databaseoperation.

<div class="grid grid-cols-[1.2fr_1fr] gap-4 mt-3 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-teal-300 font-semibold mb-1">
C# Application
</div>

```csharp {all|3-4|5-6|7-8}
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

- INSERT og DELETE udføres også med `ExecuteNonQuery()`, som returnerer antallet af påvirkede rækker.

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

- `ExecuteScalar()` anvendes, når applikationen kun har brug for en enkelt værdi fra et resultatsæt.

<div class="grid grid-cols-[1.3fr_1fr] gap-4 mt-2 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-teal-300 font-semibold mb-1">
C# Application
</div>

```csharp {all|3-4|6|7}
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

- `ExecuteScalar()` returnerer værdien fra den første kolonne i den første række, uanset hvor mange rækker og kolonner resultatsættet indeholder.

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

<div
    v-motion
    :initial="{ opacity: 0, x: 25 }"
    :click-1="{ opacity: 1, x: 0, transition: { delay: 350, duration: 400 } }"
    class="bg-black/40 rounded-lg px-3 py-2 font-mono text-sm mt-2"
>

result = <span class="text-teal-300">"Arin"</span>

</div>

</div>

<div>

<div class="text-purple-300 font-semibold mb-2">
Result Set
</div>

<div class="grid grid-cols-2 gap-1 text-center">

<div class="bg-slate-700 p-2 font-semibold">Name</div>
<div class="bg-slate-700 p-2 font-semibold">Level</div>

<div
    class="p-2 font-semibold transition-colors duration-300"
    :class="$clicks >= 1 ? 'bg-teal-900/60 text-teal-300' : 'bg-slate-800'"
>
<span v-mark.circle.teal="1">Arin</span>
</div>

<div class="bg-slate-800 p-2">1</div>

<div class="bg-slate-800 p-2">Bera</div>
<div class="bg-slate-800 p-2">2</div>

<div class="bg-slate-800 p-2">Cato</div>
<div class="bg-slate-800 p-2">3</div>

</div>

<div
    v-motion
    :initial="{ opacity: 0 }"
    :click-1="{ opacity: 1, transition: { delay: 750, duration: 250 } }"
    class="text-teal-300 text-sm mt-2"
>

- Kun den fremhævede værdi returneres.

</div>

</div>

</div>

<div class="mt-3 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-2 text-sm">

- Valget mellem ExecuteReader og ExecuteScalar afhænger af, hvilke værdier applikationen har brug for fra resultatsættet.

</div>

---
layout: default
---

<div class="text-blue-300">

# Håndtering af returværdien fra ExecuteScalar

</div>

- Returværdien fra `ExecuteScalar()` afhænger både af, om forespørgslen finder en række, og hvilken værdi rækken indeholder.

<div class="grid grid-cols-[1.2fr_1fr] gap-4 mt-3 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-teal-300 font-semibold mb-1">
C# Application
</div>

```csharp {all|3-4|5-6|7-8}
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


---
layout: default
---

<div class="text-blue-300">

# Oprettelse af en databasefil

</div>

- Ved konfiguration af en SQLite-forbindelse bestemmer `Mode`, hvordan databasefilen åbnes, og om den må oprettes.

<div class="grid grid-cols-[1.1fr_1fr] gap-3 mt-2 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-teal-300 font-semibold mb-1">
Connection Configuration
</div>

```csharp {4}
var builder = new SqliteConnectionStringBuilder
{
    DataSource = "SaveGame.db",
    Mode = SqliteOpenMode.ReadWriteCreate,
    ForeignKeys = true
};

using var connection =
    new SqliteConnection(builder.ToString());
connection.Open();
```

<div class="text-sm mt-2">

- Databasefilen oprettes ved `Open()`, hvis den mangler.
- Tabellerne skal efterfølgende oprettes med DDL.

</div>

</div>

<div class="grid gap-2 text-sm">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold mb-1">
ReadWrite
</div>

- Åbner en eksisterende database.
- Tillader læsning og ændring.
- Kaster en exception, hvis filen mangler.

<div class="text-purple-300 mt-1">

- Eksempel: RealmQuest.

</div>

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold mb-1">
ReadWriteCreate
</div>

- Samme funktionalitet som ReadWrite.
- Opretter databasefilen, hvis den mangler.
- Standard i Microsoft.Data.Sqlite.

<div class="text-purple-300 mt-1">

- Eksempel: Savegame-system.

</div>

</div>

</div>

</div>

<div class="mt-2 bg-amber-900/20 border-l-4 border-amber-400 rounded-r-lg px-3 py-1 text-sm leading-tight">

- Med ReadWriteCreate kan en forkert filsti resultere i en ny, tom database.
- Med ReadWrite opdages fejlen ved `Open()`, hvis filen ikke eksisterer.

</div>



---
layout: default
---

<div class="text-blue-300">

# Oprettelse af tabeller

</div>

- SQL-kommandoer til definition af databasestrukturen (DDL) kan også udføres programmatisk ved hjælp af `ExecuteNonQuery()`.

<div class="grid grid-cols-[1.3fr_1fr] gap-4 mt-3 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|1-5|7-8|10-18|19}
var builder = new SqliteConnectionStringBuilder
{
    DataSource = "SaveGame.db",
    Mode = SqliteOpenMode.ReadWriteCreate
};

using var connection = new SqliteConnection(builder.ToString());
connection.Open();

using var command = connection.CreateCommand();
command.CommandText = """
    CREATE TABLE SaveGame (
        SaveID INTEGER PRIMARY KEY,
        CharacterName TEXT NOT NULL,
        Level INTEGER NOT NULL,
        PlayTime INTEGER NOT NULL
    );
    """;
command.ExecuteNonQuery();
```

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3 text-sm">

<div v-click="1">

<div class="text-teal-300 font-semibold">
Connection String
</div>

Tillader oprettelse af SaveGame.db.

</div>

<div v-click="2" class="mt-2">

<div class="text-teal-300 font-semibold">
Connection
</div>

Åbner forbindelsen og opretter databasefilen, hvis den mangler.

</div>

<div v-click="3" class="mt-2">

<div class="text-teal-300 font-semibold">
DDL Command
</div>

Definerer tabellens kolonner, datatyper og constraints.

</div>

<div v-click="4" class="mt-2">

<div class="text-teal-300 font-semibold">
ExecuteNonQuery
</div>

Udfører kommandoen og opretter tabellen.

</div>

</div>

</div>

<div class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Ved DDL anvendes ExecuteNonQuery til at udføre kommandoen. Returværdien er providerafhængig og anvendes ikke til at afgøre, om tabellen blev oprettet.
</div>


---
layout: default
---

<div class="text-blue-300">

# Initialisering af databasestrukturen

</div>

- Hvis applikationen forsøger at oprette den samme tabel ved hver opstart, vil `CREATE TABLE` fejle, når tabellen allerede eksisterer.

<div class="grid grid-cols-2 gap-3 mt-1 items-start">

<div class="min-w-0">

<div class="text-red-300 font-semibold mb-1">
CREATE TABLE
</div>

```sql
CREATE TABLE SaveGame (
    SaveID INTEGER PRIMARY KEY,
    CharacterName TEXT NOT NULL,
    Level INTEGER NOT NULL,
    PlayTime INTEGER NOT NULL
);
```

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mt-1 text-sm">

- Tabellen oprettes ved første opstart.
- Efterfølgende forsøg resulterer i en exception.

</div>

</div>

<div class="min-w-0">

<div class="text-teal-300 font-semibold mb-1">
CREATE TABLE <span v-mark.underline.teal="1">IF NOT EXISTS</span>
</div>

```sql {all|1}
CREATE TABLE IF NOT EXISTS SaveGame (
    SaveID INTEGER PRIMARY KEY,
    CharacterName TEXT NOT NULL,
    Level INTEGER NOT NULL,
    PlayTime INTEGER NOT NULL
);
```

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mt-1 text-sm">

- Tabellen oprettes, hvis den ikke eksisterer.
- Ellers udføres ingen ændringer.

</div>

</div>

</div>

<div v-click="1" class="mt-2 bg-amber-900/20 border-l-4 border-amber-400 rounded-r-lg px-3 py-1 text-sm leading-tight">

- IF NOT EXISTS kontrollerer <span v-mark.underline.amber="1">tabellens navn</span>, ikke dens struktur.
- Kolonner, datatyper og constraints sammenlignes ikke.
- Strukturændringer kræver eksempelvis ALTER TABLE eller en database migration.

</div>

---
layout: default
---

<div class="text-blue-300">

# Initialisering af data (Seed Data)

</div>

- Seed Data er foruddefinerede startdata, som indsættes for at gøre databasen klar til brug.

<div class="grid grid-cols-[1.3fr_1fr] gap-4 mt-2 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|3-6|7|10}
using var command = connection.CreateCommand();

command.CommandText = """
    INSERT INTO SaveGame
    (SaveID, CharacterName, Level, PlayTime)
    VALUES (1, 'Arin', 1, 0)
    ON CONFLICT(SaveID) DO NOTHING;
    """;

int inserted = command.ExecuteNonQuery();
```

<div class="text-purple-300 font-semibold text-sm mt-2">
Resultat
</div>

<div class="grid grid-cols-[0.8fr_1.5fr_0.8fr_1fr] gap-px text-center text-xs mt-1">

<div class="bg-slate-700 p-1">SaveID</div>
<div class="bg-slate-700 p-1">CharacterName</div>
<div class="bg-slate-700 p-1">Level</div>
<div class="bg-slate-700 p-1">PlayTime</div>

<div class="bg-slate-800 p-1">1</div>
<div class="bg-slate-800 p-1">Arin</div>
<div class="bg-slate-800 p-1">1</div>
<div class="bg-slate-800 p-1">0</div>

</div>

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3 text-sm">

<div class="text-purple-300 font-semibold mb-1">
Eksempler fra computerspil
</div>

- Standardindstillinger.
- Startkarakterer.
- Tilgængelige items.
- Foruddefinerede quests.

<div v-click="2" class="mt-2">

<div class="text-teal-300 font-semibold">
ON CONFLICT
</div>

Springer INSERT over, hvis SaveID allerede eksisterer.

</div>

<div v-click="3" class="mt-2">

<div class="text-teal-300 font-semibold">
Return Value
</div>

- `1`: Startdata blev indsat.
- `0`: Rækken eksisterede allerede.

</div>

</div>

</div>

<div class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

Initialisering bør kunne gentages uden at overskrive eksisterende brugerdata eller oprette dubletter.

</div>


---
layout: default
---

<div class="text-blue-300">

# Opsummering – ADO.NET Fundamentals

</div>

- ADO.NET gør det muligt at etablere databaseforbindelser, udføre SQL-kommandoer og behandle resultater direkte fra en C#-applikation.

<div class="flex items-center justify-between gap-2 mt-3 text-sm text-center">

<div class="flex-1 bg-blue-900/30 border border-blue-400 rounded-lg p-2">
Connection String
</div>

<div class="text-slate-400">→</div>

<div class="flex-1 bg-blue-900/30 border border-blue-400 rounded-lg p-2">
Connection
</div>

<div class="text-slate-400">→</div>

<div class="flex-1 bg-teal-900/30 border border-teal-400 rounded-lg p-2">
Command
</div>

<div class="text-slate-400">→</div>

<div class="flex-1 bg-purple-900/30 border border-purple-400 rounded-lg p-2">
Execute
</div>

<div class="text-slate-400">→</div>

<div class="flex-1 bg-purple-900/30 border border-purple-400 rounded-lg p-2">
Process Result
</div>

</div>

<div class="text-sm mt-3">

| Metode | Anvendelse | Returværdi |
|---|---|---|
| `ExecuteReader()` | Hentning af rækker og kolonner | DataReader |
| `ExecuteNonQuery()` | INSERT, UPDATE, DELETE og DDL | Antal påvirkede rækker / -1 ved DDL |
| `ExecuteScalar()` | Hentning af en enkelt værdi | Første kolonne i første række |

</div>

<div class="grid grid-cols-2 gap-3 mt-2 text-sm items-start">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold mb-1">
Database Initialization
</div>

- ReadWriteCreate kan oprette databasefilen.
- CREATE TABLE opretter databasestrukturen.
- Seed Data initialiserer databasens indhold.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold mb-1">
Resource & Result Management
</div>

- Using sikrer automatisk frigivelse af ressourcer.
- Read() navigerer gennem et resultatsæt.
- Returværdier anvendes til at vurdere resultatet.

</div>

</div>

---
layout: default
---

<div class="text-blue-300">

# Øvelse 1 – Databaseprogrammering

</div>

Formålet med øvelsen er at etablere databaseforbindelser og udføre SQL-kommandoer fra en C#-applikation ved hjælp af ADO.NET.

<div class="grid grid-cols-[1.3fr_1fr] gap-4 mt-2 items-start">

<div>

<div class="text-teal-300 font-semibold mb-1">
Del 1 – Database Initialization
</div>

1. Opret et Console Application-projekt, og installér Microsoft.Data.Sqlite.
2. Konfigurér en forbindelse til `SaveGame.db`, så databasefilen oprettes, hvis den mangler.
3. Opret tabellen SaveGame programmatisk.
4. Indsæt mindst to rækker med startdata.
5. Sørg for, at initialiseringen kan gentages uden at oprette dubletter eller overskrive eksisterende data.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-purple-300 font-semibold mb-1">
SaveGame
</div>

| Column | Data Type |
|---|---|
| SaveID (PK) | INTEGER |
| CharacterName | TEXT |
| Level | INTEGER |
| PlayTime | INTEGER |

Alle attributter skal have en værdi. PlayTime angives i sekunder.

</div>

</div>

<div class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-2 text-sm">

**Verifikation:** Åbn databasen i DB Browser for SQLite, og kontrollér tabellens struktur og indhold. Kør derefter applikationen igen, og kontrollér, at data ikke duplikeres.

</div>

---
layout: default
---

<div class="text-blue-300">

# Øvelse 1 – Databaseprogrammering

</div>

Arbejd videre i konsolprojektet. Brug en kopi af den udleverede RealmQuest-database til del 2. `SaveGame.db` bruges i del 1.

<div class="grid grid-cols-[1.4fr_1fr] gap-4 mt-2 items-start">

<div>

<div class="text-teal-300 font-semibold mb-1">
Del 2 – Database Operations
</div>

1. Hent og udskriv navn og level for alle Characters.
2. Hent og udskriv antallet af Characters.
3. Vælg et eksisterende CharacterID, og hent navn og level for den Character.
4. Indsæt en ny Player med et ledigt Username. Find og notér det nye PlayerID.
5. Forøg XP for den valgte Character med 100. Kontrollér værdien før og efter.
6. Slet den Player, du oprettede i trin 4, ud fra det noterede PlayerID.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3 text-sm">

<div class="text-purple-300 font-semibold mb-1">
Krav til implementeringen
</div>

- Anvend ExecuteReader, ExecuteScalar og ExecuteNonQuery, hvor det er relevant.
- Håndtér returværdierne fra metoderne.
- Anvend using declarations til frigivelse af ressourcer.
- Anvend ReadWrite ved forbindelse til RealmQuest.

</div>

</div>

<div class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-2 text-sm">

**Verifikation:** Kontrollér resultaterne i konsollen og ændringerne i DB Browser. Overvej, hvilke ændringer der bevares, når applikationen afsluttes.

</div>



---
layout: default
---

<div class="text-blue-300">

# Dynamiske værdier i SQL

</div>

Indtil nu har vi anvendt SQL-kommandoer, hvor værdierne er defineret direkte i SQL-koden.

I en applikation afhænger værdierne ofte af brugerens handlinger eller applikationens aktuelle tilstand.

<div class="grid grid-cols-2 gap-4 mt-2 items-start">

<div class="min-w-0">

<div class="text-teal-300 font-semibold mb-1">
Hardcoded SQL
</div>

```csharp
command.CommandText = """
    SELECT Name, Level
    FROM Character
    WHERE CharacterID = 1;
    """;
```

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3 mt-2 text-sm">

- CharacterID er defineret direkte i SQL-koden.
- Kommandoen henter altid den samme Character.

</div>

</div>

<div class="min-w-0">

<div class="text-teal-300 font-semibold mb-1">
Dynamic SQL Values
</div>

```csharp
long characterId = selectedCharacterId;

command.CommandText = $"""
    SELECT Name, Level
    FROM Character
    WHERE CharacterID = {characterId};
    """;
```

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3 mt-2 text-sm">

- CharacterID bestemmes af applikationen.
- Kommandoen kan hente forskellige Characters.

</div>

</div>

</div>

<div class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

String interpolation gør det muligt at indsætte dynamiske værdier i SQL-koden, men er ikke den anbefalede løsning.

</div>



---
layout: default
---

<div class="text-blue-300">

# Problemer med string interpolation

</div>

- Når værdier indsættes direkte i SQL-koden, bliver applikationens data en del af selve SQL-kommandoen.

<div class="grid grid-cols-2 gap-4 mt-2 items-start">

<div class="min-w-0">

<div class="text-teal-300 font-semibold mb-1">
C# Application
</div>

```csharp {all|1|3-7}
string username = "O'Brien";

command.CommandText = $"""
    SELECT PlayerID
    FROM Player
    WHERE Username = '{username}';
    """;
```

<div v-click="1" class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mt-2 text-sm">

- Brugeren har indtastet navnet <span v-mark.underline.purple="1">O'Brien</span>, som indeholder en apostrof.

</div>

</div>

<div
    v-motion
    :initial="{ opacity: 0, x: -15 }"
    :click-2="{ opacity: 1, x: 0, transition: { duration: 400 } }"
    class="min-w-0"
>

<div class="text-purple-300 font-semibold mb-1">
Generated SQL
</div>

```sql {3}
SELECT PlayerID
FROM Player
WHERE Username = 'O'Brien';
```

<div class="bg-red-900/20 border border-red-400/60 rounded-lg p-2 mt-2 text-sm">

<div class="text-red-300 font-semibold mb-1">
SQL Syntax Error
</div>

<div class="font-mono text-center text-base my-2">

<span class="text-green-300">'O</span><span v-mark.circle.red="2" class="text-red-400">'</span><span class="text-red-300">Brien'</span>

</div>

- Apostroffen afslutter tekstværdien for tidligt.
- SQL-kommandoen er derfor ikke længere gyldig.

</div>

</div>

</div>

<div v-click="2" class="mt-2 bg-amber-900/20 border-l-4 border-amber-400 rounded-r-lg px-3 py-1 text-sm">

- Selv almindelige og gyldige brugerdata kan resultere i ugyldig SQL, når værdier indsættes direkte i kommandoen.

</div>

---
layout: default
---

<div class="text-blue-300">

# SQL Injection

</div>

- SQL Injection opstår, når værdier fra eksempelvis brugerinput fortolkes som SQL-kode og dermed kan ændre kommandoens oprindelige betydning.

<div class="grid grid-cols-2 gap-4 mt-2 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-teal-300 font-semibold mb-1">
C# Application
</div>

```csharp {all|1|3-7}
string username = "' OR 1=1 --";

command.CommandText = $"""
    SELECT PlayerID, Username
    FROM Player
    WHERE Username = '{username}';
    """;
```

<div v-click="1" class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mt-2 text-sm">

- Brugerens input indeholder nu tegn og udtryk, som har en særlig betydning i SQL.

</div>

</div>

<div
    v-motion
    :initial="{ opacity: 0, x: -15 }"
    :click-2="{ opacity: 1, x: 0, transition: { duration: 400 } }"
    class="min-w-0"
>

<div class="text-purple-300 font-semibold mb-1">
Generated SQL
</div>

```sql {3}
SELECT PlayerID, Username
FROM Player
WHERE Username = '' OR 1=1 --';
```

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mt-2 text-sm">

<div class="font-mono text-center text-sm my-2">

<span class="text-slate-300">Username = ''</span>
<span v-mark.underline.red="2" class="text-red-300">OR 1=1</span>
<span v-mark.underline.amber="2" class="text-amber-300">--';</span>

</div>

- <span class="text-red-300">`OR 1=1`</span> gør betingelsen sand for alle rækker.
- <span class="text-amber-300">`--`</span> gør resten af linjen til en kommentar.
- Kommandoen returnerer nu alle Players.

</div>

</div>

</div>

<div v-click="2" class="mt-2 bg-red-900/20 border-l-4 border-red-400 rounded-r-lg px-3 py-1 text-sm">

- Applikationen har mistet kontrollen over SQL-kommandoens betydning, fordi SQL-kode og brugerdata ikke er adskilt.

</div>
---
layout: default
---

<div class="text-blue-300">

# Parameterized Queries

</div>

- En Parameterized Query adskiller SQL-koden fra de værdier, som applikationen ønsker at anvende.
- I stedet for string interpolation anvendes parametre i SQL-kommandoen.

<div class="grid grid-cols-[1.3fr_1fr] gap-4 mt-2 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

````md magic-move
```csharp
string username = "O'Brien";

command.CommandText = $"""
    SELECT PlayerID
    FROM Player
    WHERE Username = '{username}';
    """;
```

```csharp
string username = "O'Brien";

command.CommandText = """
    SELECT PlayerID
    FROM Player
    WHERE Username = @username;
    """;
```

```csharp
string username = "O'Brien";

command.CommandText = """
    SELECT PlayerID
    FROM Player
    WHERE Username = @username;
    """;

command.Parameters.AddWithValue("@username", username);
```

```csharp
string username = "O'Brien";

command.CommandText = """
    SELECT PlayerID
    FROM Player
    WHERE Username = @username;
    """;

command.Parameters.AddWithValue("@username", username);

object? result = command.ExecuteScalar();
```
````

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 text-sm">

<div v-click="1">

<div class="text-teal-300 font-semibold">
Parameter Placeholder
</div>

- <span v-mark.underline.teal="1">`@username`</span> repræsenterer en værdi i SQL-koden.
- String interpolation er fjernet.

</div>

<div v-click="2" class="mt-2">

<div class="text-teal-300 font-semibold">
Parameter Binding
</div>

- AddWithValue tilknytter parameterens navn og værdi til kommandoen.

<div class="grid grid-cols-2 gap-px text-center text-xs mt-1">

<div class="bg-slate-700 p-1">Parameter</div>
<div class="bg-slate-700 p-1">Value</div>

<div class="bg-slate-800 p-1">
<span v-mark.underline.teal="2">@username</span>
</div>

<div class="bg-slate-800 p-1">
<span v-mark.underline.purple="2">O'Brien</span>
</div>

</div>

</div>

<div v-click="3" class="mt-2">

<div class="text-teal-300 font-semibold">
Command Execution
</div>

- Kommandoen udføres med den tilknyttede værdi.

</div>

</div>

</div>

<div v-click="3" class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Parameterværdier behandles som data og fortolkes ikke som en del af SQL-koden.

</div>
---
layout: default
---

<div class="text-blue-300">

# Named Parameters

</div>

- En parameter fungerer som en placeholder for en værdi i en SQL-kommando.
- Tegnet `@` er en del af SQL-parametersyntaksen og ikke en C#-operator.

<div class="grid grid-cols-2 gap-4 mt-2 items-start">

<div class="min-w-0">

<div class="text-teal-300 font-semibold mb-1">
Parameters in SQLite
</div>

<div class="text-sm">

| Syntax | Identification |
|---|---|
| <span v-mark.circle.teal="1">`@username`</span> | Name |
| `:username` | Name |
| `$username` | Name |
| `?` | Position |
| `?1` | Explicit Index |

</div>

</div>

<div class="min-w-0">

<div class="text-purple-300 font-semibold mb-1">
Named Parameter Example
</div>

```sql {all|3}
SELECT PlayerID
FROM Player
WHERE Username = @username;
```

```csharp
command.Parameters.AddWithValue(
    "@username", username);
```

<div class="text-sm">

- Navngivne parametre identificeres ved navn frem for indeks.
- Navnene gør SQL-koden mere læsevenlig.

</div>

</div>

</div>

<div class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Parametersyntaksen varierer mellem databasesystemer og Data Providers.
- Microsoft.Data.Sqlite understøtter navngivne parametre. Vi anvender <span v-mark.circle.teal="1">`@`</span> i vores eksempler.

</div>


---
layout: default
---

<div class="text-blue-300">

# Prepared Statements og Parameter Binding

</div>

- SQLite kompilerer SQL-koden til en intern repræsentation, inden parameterværdierne tilknyttes.
- Den kompilerede SQL-kommando betegnes som et Prepared Statement.

<div class="grid grid-cols-[1fr_1.2fr] gap-4 mt-2 items-start">

<div class="min-w-0">

<div class="text-blue-300 font-semibold mb-1">
SQL Command
</div>

```sql {all|1-3}
SELECT PlayerID
FROM Player
WHERE Username = @username;
```

<div class="text-purple-300 font-semibold mt-2 mb-1">
Parameter Value
</div>

<div
    class="border rounded-lg p-2 text-sm transition-colors duration-300"
    :class="$clicks >= 2
        ? 'bg-purple-900/20 border-purple-400/60'
        : 'bg-slate-800/60 border-slate-600'"
>

- Name: <span v-mark.underline.teal="2">`@username`</span>
- Value: <span v-mark.underline.purple="2">`O'Brien`</span>
- SQLite Type: TEXT

</div>

</div>

<div class="relative pl-7 text-sm">

<div
    v-motion
    :initial="{ opacity: 0, y: 0 }"
    :click-1="{ opacity: 1, y: 0 }"
    :click-2="{ opacity: 1, y: 92, transition: { duration: 400 } }"
    :click-3="{ opacity: 1, y: 184, transition: { duration: 400 } }"
    class="absolute left-0 top-[30px] text-teal-300 text-xl"
>
→
</div>

<div class="h-[80px]">

<div v-click="1" class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2 h-full">

<div class="text-blue-300 font-semibold">
1. Prepare
</div>

- SQL-koden parses og kompileres.
- Kommandoens struktur fastlægges.

</div>

</div>

<div class="h-[12px] text-center text-slate-400 leading-none">
<span v-click="2">↓</span>
</div>

<div class="h-[80px]">

<div v-click="2" class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2 h-full">

<div class="text-purple-300 font-semibold">
2. Bind
</div>

- Typede værdier tilknyttes den kompilerede kommando.

</div>

</div>

<div class="h-[12px] text-center text-slate-400 leading-none">
<span v-click="3">↓</span>
</div>

<div class="h-[80px]">

<div v-click="3" class="bg-teal-900/20 border border-teal-400/60 rounded-lg p-2 h-full">

<div class="text-teal-300 font-semibold">
3. Execute
</div>

- Kommandoen udføres med de tilknyttede værdier.

</div>

</div>

</div>

</div>

<div v-click="3" class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Microsoft.Data.Sqlite håndterer processen automatisk.
- Bundne værdier fortolkes ikke som SQL-kode og kan derfor ikke ændre kommandoens struktur.

</div>

---
layout: default
---

<div class="text-blue-300">

# Parameter Data Types

</div>

- SQL Parameters kan repræsentere tekst, tal og andre understøttede datatyper.
- Værdier overføres som typede data frem for tekstlige repræsentationer i SQL-koden.

<div class="grid grid-cols-[0.9fr_1.2fr] gap-4 mt-2 items-start">

<div class="min-w-0">

<div class="text-teal-300 font-semibold mb-1">
Type Mapping
</div>

<div class="grid grid-cols-2 gap-px text-sm">

<div class="bg-slate-700 p-1 font-semibold">C# Type / Value</div>
<div class="bg-slate-700 p-1 font-semibold">SQLite Type</div>

<div class="bg-slate-800 p-1">string</div>
<div class="bg-slate-800 p-1">TEXT</div>

<div class="bg-slate-800 p-1">int, long</div>
<div class="bg-slate-800 p-1">INTEGER</div>

<div class="bg-slate-800 p-1">double</div>
<div class="bg-slate-800 p-1">REAL</div>

<div class="bg-slate-800 p-1">bool</div>
<div class="bg-slate-800 p-1">INTEGER (0 / 1)</div>

<div class="bg-slate-800 p-1">byte[]</div>
<div class="bg-slate-800 p-1">BLOB</div>

<div class="bg-slate-800 p-1">DBNull.Value</div>
<div class="bg-slate-800 p-1">NULL</div>

</div>

</div>

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-purple-300 font-semibold mb-1">
Parameter Type Declaration
</div>

```csharp
// Automatic type mapping
command.Parameters.AddWithValue("@name", "Arin");
command.Parameters.AddWithValue("@level", 5);

// Alternative: Explicit parameter type
command.Parameters.Add(
    "@level", SqliteType.Integer).Value = 5;
```

<div class="text-sm mt-2">

- AddWithValue bestemmer typen ud fra C#-værdien.
- Add gør det muligt at angive typen eksplicit.

</div>

</div>

</div>

<div class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Vi behøver ikke selv håndtere apostroffer, escaping eller formatering af decimaltal i SQL-koden.
- Vi anvender primært AddWithValue i vores eksempler.

</div>


---
layout: default
---

<div class="text-blue-300">

# Anvendelse af flere SQL Parameters

</div>

- En SQL-kommando kan indeholde flere parametre med forskellige datatyper.
- Hver parameter tilknyttes en værdi, inden kommandoen udføres.

<div class="grid grid-cols-[1.4fr_1fr] gap-4 mt-2 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|4-8|10-11|13}
string username = "Nova";
string email = "nova@example.com";

command.CommandText = """
    UPDATE Player
    SET Email = @email
    WHERE Username = @username;
    """;

command.Parameters.AddWithValue("@email", email);
command.Parameters.AddWithValue("@username", username);

int affectedRows = command.ExecuteNonQuery();
```

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 text-sm min-w-0">

<div v-click="1">

<div class="text-teal-300 font-semibold">
Parameter Placeholders
</div>

- <span class="text-purple-300" v-mark.underline.purple="1">`@email`</span> repræsenterer den nye værdi.
- <span class="text-teal-300" v-mark.underline.teal="1">`@username`</span> identificerer Player.

</div>

<div v-click="2" class="mt-2">

<div class="text-purple-300 font-semibold">
Bound Parameters
</div>

<div class="grid grid-cols-[1fr_1.5fr] gap-px text-center mt-1 text-xs">

<div class="bg-slate-700 p-1">Parameter</div>
<div class="bg-slate-700 p-1">Value</div>

<div class="bg-purple-900/30 text-purple-300 p-1">
<span v-mark.underline.purple="2">@email</span>
</div>

<div class="bg-purple-900/30 text-purple-300 p-1">
<span v-mark.underline.purple="2">nova@example.com</span>
</div>

<div class="bg-teal-900/30 text-teal-300 p-1">
<span v-mark.underline.teal="2">@username</span>
</div>

<div class="bg-teal-900/30 text-teal-300 p-1">
<span v-mark.underline.teal="2">Nova</span>
</div>

</div>

</div>

<div v-click="3" class="mt-2">

<div class="text-teal-300 font-semibold">
Result
</div>

- Email opdateres, hvis Player eksisterer, og ændringen overholder databasens constraints.

</div>

</div>

</div>

<div v-click="2" class="mt-2 bg-amber-900/20 border-l-4 border-amber-400 rounded-r-lg px-3 py-1 text-sm">

- Parameternavnene skal stemme overens med navnene i SQL-koden.
- Rækkefølgen er ikke afgørende for navngivne parametre.

</div>


---
layout: default
---

<div class="text-blue-300">

# SQL Parameters og CRUD

</div>

- SQL Parameters kan anvendes ved alle CRUD-operationer.
- Parameter Binding fungerer uafhængigt af, hvilken Execute-metode der anvendes.

<div class="grid grid-cols-2 gap-3 mt-2 items-start [&_.slidev-code]:text-[13px]">

<div class="min-w-0">

<div class="text-teal-300 font-semibold mb-1">
Create – ExecuteNonQuery
</div>

```sql
INSERT INTO Player (Username, Email, CreatedDate)
VALUES (@username, @email, @createdDate);
```

</div>

<div class="min-w-0">

<div class="text-teal-300 font-semibold mb-1">
Read – ExecuteReader
</div>

```sql
SELECT Name, Level
FROM Character
WHERE PlayerID = @playerId;
```

</div>

<div class="min-w-0">

<div class="text-teal-300 font-semibold mb-1">
Update – ExecuteNonQuery
</div>

```sql
UPDATE Character
SET Level = @level
WHERE CharacterID = @characterId;
```

</div>

<div class="min-w-0">

<div class="text-teal-300 font-semibold mb-1">
Delete – ExecuteNonQuery
</div>

```sql
DELETE FROM Player
WHERE PlayerID = @playerId;
```

</div>

</div>

<div class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Alle anvendte parametre skal have en tilknyttet værdi, inden kommandoen udføres.
- Valget af Execute-metode afhænger fortsat af det forventede resultat.

</div>

---
layout: default
---

<div class="text-blue-300">

# Begrænsninger ved SQL Parameters

</div>

- SQL Parameters kan repræsentere værdier, men ikke elementer i SQL-kommandoens struktur.
- Tabelnavne, kolonnenavne og SQL-nøgleord skal være kendt, når kommandoen kompileres.

<div class="grid grid-cols-2 gap-4 mt-2 items-start">

<div class="min-w-0">

<div class="text-teal-300 font-semibold mb-1">
Valid Parameter Usage
</div>

```sql
SELECT Name, Level
FROM Character
WHERE Level > @minLevel;
```

<div class="bg-teal-900/20 border border-teal-400/60 rounded-lg p-2 mt-2 text-sm">

- Parameteren repræsenterer en værdi, som sammenlignes med Level.

</div>

</div>

<div class="min-w-0">

<div class="text-red-300 font-semibold mb-1">
Invalid Parameter Usage
</div>

```sql
SELECT Name, Level
FROM @tableName
WHERE Level > @minLevel;
```

<div class="bg-red-900/20 border border-red-400/60 rounded-lg p-2 mt-2 text-sm">

- Parameteren forsøger at repræsentere et tabelnavn, som er en del af SQL-strukturen.

</div>

</div>

</div>

<div class="mt-3 bg-amber-900/20 border-l-4 border-amber-400 rounded-r-lg px-3 py-2 text-sm">

- Ved dynamisk SQL-struktur bør applikationen vælge mellem kendte og godkendte SQL-elementer frem for at indsætte brugerinput direkte.

</div>


---
layout: default
---

<div class="text-blue-300">

# Data Mapping

</div>

- En relationel database organiserer data i tabeller, rækker og kolonner.
- En objektorienteret applikation organiserer data i objekter med egenskaber og adfærd.
- Data Mapping er processen, hvor data oversættes mellem disse repræsentationer.

<div class="grid grid-cols-[1fr_0.25fr_1fr] gap-3 mt-4 items-center">

<div class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-3">

<div class="text-blue-300 font-semibold mb-2">
Relational Data
</div>

<div class="grid grid-cols-3 gap-px text-center text-xs">

<div class="bg-slate-700 p-1">CharacterID</div>
<div class="bg-slate-700 p-1">Name</div>
<div class="bg-slate-700 p-1">Level</div>

<div class="bg-slate-800 p-2 transition-colors duration-300"
    :class="$clicks >= 1 ? 'text-teal-300' : ''">
1
</div>

<div class="bg-slate-800 p-2 transition-colors duration-300"
    :class="$clicks >= 1 ? 'text-purple-300' : ''">
Arin
</div>

<div class="bg-slate-800 p-2 transition-colors duration-300"
    :class="$clicks >= 1 ? 'text-amber-300' : ''">
1
</div>

</div>

<div class="text-sm mt-2">

- En række i et resultatsæt.
- Værdier organiseret i kolonner.

</div>

</div>

<div
    v-motion
    :initial="{ opacity: 0, x: -10 }"
    :click-1="{ opacity: 1, x: 0, transition: { duration: 300 } }"
    class="text-center"
>

<div class="text-teal-300 text-xs font-semibold">
Mapping
</div>

<div class="text-teal-300 text-3xl">
→
</div>

</div>

<div
    v-motion
    :initial="{ opacity: 0, x: -25 }"
    :click-1="{ opacity: 1, x: 0, transition: { delay: 300, duration: 500 } }"
    class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-3"
>

<div class="text-purple-300 font-semibold mb-2">
Object Instance
</div>

<div class="font-mono text-sm">

CharacterSummary

<div class="mt-1">

- CharacterID = <span class="text-teal-300">1</span>
- Name = <span class="text-purple-300">"Arin"</span>
- Level = <span class="text-amber-300">1</span>

</div>

</div>

<div class="text-sm">

- Et objekt i applikationens hukommelse.

</div>

</div>

</div>

<div v-click="1" class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- ADO.NET giver adgang til værdierne i resultatsættet, men opretter ikke automatisk vores objekter.
- Applikationen har selv ansvaret for Data Mapping.

</div>

---
layout: default
---

<div class="text-blue-300">

# Repræsentation af data i objekter

</div>

- En klasse kan repræsentere hele eller dele af en databasetabel.
- Klassens struktur afhænger af, hvilke data applikationen har behov for.

<div class="grid grid-cols-2 gap-4 mt-2 items-start">

<div class="min-w-0">

<div class="text-blue-300 font-semibold mb-1">
Database Table – Character
</div>

<div class="grid grid-cols-2 gap-px text-xs">

<div class="bg-slate-700 p-1 font-semibold">Column</div>
<div class="bg-slate-700 p-1 font-semibold">Data Type</div>

<div class="p-1 transition-colors duration-300"
    :class="$clicks >= 1 ? 'bg-teal-900/40 text-teal-300' : 'bg-slate-800'">
<span v-mark.underline.teal="1">CharacterID</span>
</div>
<div class="p-1 transition-colors duration-300"
    :class="$clicks >= 1 ? 'bg-teal-900/40' : 'bg-slate-800'">
INTEGER
</div>

<div class="bg-slate-800 p-1">PlayerID</div>
<div class="bg-slate-800 p-1">INTEGER</div>

<div class="p-1 transition-colors duration-300"
    :class="$clicks >= 1 ? 'bg-purple-900/40 text-purple-300' : 'bg-slate-800'">
<span v-mark.underline.purple="1">Name</span>
</div>
<div class="p-1 transition-colors duration-300"
    :class="$clicks >= 1 ? 'bg-purple-900/40' : 'bg-slate-800'">
TEXT
</div>

<div class="p-1 transition-colors duration-300"
    :class="$clicks >= 1 ? 'bg-amber-900/40 text-amber-300' : 'bg-slate-800'">
<span v-mark.underline.amber="1">Level</span>
</div>
<div class="p-1 transition-colors duration-300"
    :class="$clicks >= 1 ? 'bg-amber-900/40' : 'bg-slate-800'">
INTEGER
</div>

<div class="bg-slate-800 p-1">XP</div>
<div class="bg-slate-800 p-1">INTEGER</div>

<div class="bg-slate-800 p-1">Gold</div>
<div class="bg-slate-800 p-1">INTEGER</div>

<div class="bg-slate-800 p-1">Strength</div>
<div class="bg-slate-800 p-1">INTEGER</div>

<div class="bg-slate-800 p-1">Dexterity</div>
<div class="bg-slate-800 p-1">INTEGER</div>

<div class="bg-slate-800 p-1">Intelligence</div>
<div class="bg-slate-800 p-1">INTEGER</div>

</div>

</div>

<div class="min-w-0">

<div class="text-purple-300 font-semibold mb-1">
C# Class – CharacterSummary
</div>

```csharp {all|3-5}
public class CharacterSummary
{
    public long CharacterID { get; set; }
    public string Name { get; set; } = "";
    public int Level { get; set; }
}
```

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mt-2 text-sm">

<div class="text-purple-300 font-semibold">
Character Selection
</div>

- Spilleren skal kunne se <span class="text-purple-300">Name</span> og <span class="text-amber-300">Level</span>.
- <span class="text-teal-300">CharacterID</span> anvendes til at identificere den valgte Character.
- De resterende værdier er ikke nødvendige i denne del af applikationen.

</div>

</div>

</div>

<div v-click="1" class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Der er ikke nødvendigvis en 1:1-sammenhæng mellem databasetabeller og klasser i applikationen.

</div>


---
layout: default
---

<div class="text-blue-300">

# Mapping af en enkelt række

</div>

- En række fra et resultatsæt kan anvendes til at initialisere et objekt.
- Kolonneværdier aflæses gennem en DataReader og tilknyttes objektets properties.

<div class="grid grid-cols-[1.4fr_1fr] gap-4 mt-2 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|1-4|6-8|10-15}
command.CommandText = """
    SELECT CharacterID, Name, Level
    FROM Character WHERE CharacterID = @id;
    """;

command.Parameters.AddWithValue("@id", 1);
using var reader = command.ExecuteReader();
if (reader.Read())
{
    var character = new CharacterSummary
    {
        CharacterID = reader.GetInt64(0),
        Name = reader.GetString(1),
        Level = reader.GetInt32(2)
    };
}
```

</div>

<div class="min-w-0">

<div v-click="2">

<div class="text-blue-300 font-semibold mb-1">
Result Set
</div>

<div class="grid grid-cols-3 gap-px text-center text-xs">

<div class="bg-slate-700 p-1">CharacterID</div>
<div class="bg-slate-700 p-1">Name</div>
<div class="bg-slate-700 p-1">Level</div>

<div class="p-1 transition-colors duration-300"
    :class="$clicks >= 3 ? 'bg-teal-900/40 text-teal-300' : 'bg-slate-800'">
<span v-mark.circle.teal="3">1</span>
</div>

<div class="p-1 transition-colors duration-300"
    :class="$clicks >= 3 ? 'bg-purple-900/40 text-purple-300' : 'bg-slate-800'">
<span v-mark.circle.purple="3">Arin</span>
</div>

<div class="p-1 transition-colors duration-300"
    :class="$clicks >= 3 ? 'bg-amber-900/40 text-amber-300' : 'bg-slate-800'">
<span v-mark.circle.amber="3">1</span>
</div>

</div>

</div>

<div v-click="2" class="text-sm mt-2">

- Read() flytter DataReader til den første række, hvis den findes.

</div>

<div
    v-motion
    :initial="{ opacity: 0, y: -8 }"
    :click-3="{ opacity: 1, y: 0, transition: { duration: 250 } }"
    class="text-center text-teal-300 text-xl leading-none mt-1"
>
↓
</div>

<div
    v-motion
    :initial="{ opacity: 0, y: -15 }"
    :click-3="{ opacity: 1, y: 0, transition: { delay: 250, duration: 400 } }"
    class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2 mt-1 text-sm"
>

<div class="text-purple-300 font-semibold">
CharacterSummary
</div>

<div class="font-mono leading-relaxed mt-1">

<div>CharacterID = <span class="text-teal-300">1</span></div>

<div>Name = <span class="text-purple-300">"Arin"</span></div>

<div>Level = <span class="text-amber-300">1</span></div>

</div>

</div>

</div>

</div>

<div v-click="3" class="mt-1 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- De aflæste værdier er nu gemt i et selvstændigt C#-objekt frem for individuelle lokale variabler.

</div>



---
layout: default
---

<div class="text-blue-300">

# Mapping af et resultatsæt

</div>

- Et resultatsæt med flere rækker kan mappes til en samling af objekter.
- For hver række oprettes et nyt objekt, som tilføjes til en List.

<div class="grid grid-cols-[1.3fr_1fr] gap-4 mt-2 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|1|3-4|5-10|11}
var characters = new List<CharacterSummary>();

while (reader.Read())
{
    var character = new CharacterSummary
    {
        CharacterID = reader.GetInt64(0),
        Name = reader.GetString(1),
        Level = reader.GetInt32(2)
    };
    characters.Add(character);
}
```

</div>

<div class="min-w-0">

<div class="text-blue-300 font-semibold mb-1">
Result Set
</div>

<div class="grid grid-cols-3 gap-px text-center text-xs">

<div class="bg-slate-700 p-1">CharacterID</div>
<div class="bg-slate-700 p-1">Name</div>
<div class="bg-slate-700 p-1">Level</div>

<div class="p-1 transition-colors duration-300"
    :class="$clicks >= 3 ? 'bg-teal-900/40 text-teal-300' : 'bg-slate-800'">1</div>
<div class="p-1 transition-colors duration-300"
    :class="$clicks >= 3 ? 'bg-teal-900/40 text-teal-300' : 'bg-slate-800'">Arin</div>
<div class="p-1 transition-colors duration-300"
    :class="$clicks >= 3 ? 'bg-teal-900/40 text-teal-300' : 'bg-slate-800'">1</div>

<div class="p-1 transition-colors duration-300"
    :class="$clicks >= 4 ? 'bg-purple-900/40 text-purple-300' : 'bg-slate-800'">2</div>
<div class="p-1 transition-colors duration-300"
    :class="$clicks >= 4 ? 'bg-purple-900/40 text-purple-300' : 'bg-slate-800'">Bera</div>
<div class="p-1 transition-colors duration-300"
    :class="$clicks >= 4 ? 'bg-purple-900/40 text-purple-300' : 'bg-slate-800'">2</div>

<div class="p-1 transition-colors duration-300"
    :class="$clicks >= 4 ? 'bg-amber-900/40 text-amber-300' : 'bg-slate-800'">3</div>
<div class="p-1 transition-colors duration-300"
    :class="$clicks >= 4 ? 'bg-amber-900/40 text-amber-300' : 'bg-slate-800'">Cato</div>
<div class="p-1 transition-colors duration-300"
    :class="$clicks >= 4 ? 'bg-amber-900/40 text-amber-300' : 'bg-slate-800'">3</div>

</div>

<div v-click="2" class="text-center text-teal-300 text-xl leading-none my-1">
↓
</div>

<div v-click="1" class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2 text-sm">

<div class="flex justify-between items-center mb-1">

<div class="text-purple-300 font-semibold">
List&lt;CharacterSummary&gt;
</div>

<div class="text-xs font-mono">
Count = {{ $clicks >= 4 ? 3 : 0 }}
</div>

</div>

<div class="grid grid-cols-3 gap-1 text-center text-xs font-mono">

<div
    v-motion
    :initial="{ opacity: 0, y: -15 }"
    :click-4="{ opacity: 1, y: 0, transition: { duration: 300 } }"
    class="bg-teal-900/40 text-teal-300 rounded p-1"
>
<div>[0]</div>
<div>1, Arin, 1</div>
</div>

<div
    v-motion
    :initial="{ opacity: 0, y: -15 }"
    :click-4="{ opacity: 1, y: 0, transition: { delay: 350, duration: 300 } }"
    class="bg-purple-900/40 text-purple-300 rounded p-1"
>
<div>[1]</div>
<div>2, Bera, 2</div>
</div>

<div
    v-motion
    :initial="{ opacity: 0, y: -15 }"
    :click-4="{ opacity: 1, y: 0, transition: { delay: 700, duration: 300 } }"
    class="bg-amber-900/40 text-amber-300 rounded p-1"
>
<div>[2]</div>
<div>3, Cato, 3</div>
</div>

</div>

</div>

</div>

</div>

<div v-click="4" class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Hver iteration opretter et selvstændigt objekt.
- Hvis resultatsættet ikke indeholder nogen rækker, forbliver listen tom.

</div>


---
layout: default
---

<div class="text-blue-300">

# Anvendelse af mappede objekter

</div>

- En DataReader er afhængig af en åben databaseforbindelse.
- Objekter, der er oprettet gennem Data Mapping, er selvstændige og kan anvendes efter frigivelse af databaseressourcerne.

<div class="grid grid-cols-[1.4fr_1fr] gap-4 mt-2 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|3-6|8-11|13}
List<CharacterSummary> LoadCharacters()
{
    using var connection =
        new SqliteConnection(connectionString);
    connection.Open();
    using var command = connection.CreateCommand();

    command.CommandText = """
        SELECT CharacterID, Name, Level
        FROM Character;
        """;
    using var reader = command.ExecuteReader();

    return MapCharacters(reader);
}
```

</div>

<div class="min-w-0">

<div v-click="1" class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2 text-sm">

<div class="text-blue-300 font-semibold">
Connected Data Access
</div>

- Connection, Command og DataReader anvendes under databaseoperationen.

</div>

<div v-click="3" class="text-center text-teal-300 text-xl leading-none my-1">
↓
</div>

<div v-click="3" class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2 text-sm">

<div class="text-purple-300 font-semibold">
Disconnected Objects
</div>

- MapCharacters udfører mappingen fra den foregående slide.
- Listen returneres, og databaseressourcerne frigives.

</div>

</div>

</div>

<div v-click="3" class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Applikationen kan efterfølgende anvende listen uden en åben databaseforbindelse.

</div>

---
layout: default
---

<div class="text-blue-300">

# Mapping af NULL-værdier

</div>

- En databasekolonne kan indeholde SQL NULL, hvis en værdi mangler.
- En tilsvarende property i C# skal kunne repræsentere denne manglende værdi.

<div class="grid grid-cols-2 gap-4 mt-2 items-start">

<div class="min-w-0">

<div class="text-blue-300 font-semibold mb-1">
CharacterQuest – Result Set
</div>

<div class="grid grid-cols-[0.8fr_1fr_1.2fr] gap-px text-center text-xs">

<div class="bg-slate-700 p-1">CharacterID</div>
<div class="bg-slate-700 p-1">QuestCode</div>
<div class="p-1 transition-colors duration-300"
    :class="$clicks >= 1 ? 'bg-teal-900/60 text-teal-300' : 'bg-slate-700'">
<span v-mark.underline.teal="1">CompletionDate</span>
</div>

<div class="bg-slate-800 p-1">1</div>
<div class="bg-slate-800 p-1">Q001</div>
<div class="p-1 transition-colors duration-300"
    :class="$clicks >= 2 ? 'bg-green-900/40 text-green-300' : 'bg-slate-800'">
2026-04-02
</div>

<div class="bg-slate-800 p-1">1</div>
<div class="bg-slate-800 p-1">Q002</div>
<div class="p-1 transition-colors duration-300"
    :class="$clicks >= 2 ? 'bg-amber-900/40 text-amber-300' : 'bg-slate-800'">
<span v-mark.circle.amber="2">NULL</span>
</div>

</div>

<div class="text-purple-300 font-semibold mt-2 mb-1">
Nullable Property
</div>

```csharp
public string? CompletionDate { get; set; }
```

<div v-click="2" class="grid grid-cols-[1fr_auto_1fr] gap-1 items-center text-center text-xs font-mono mt-2">

<div class="bg-green-900/30 text-green-300 rounded p-1">2026-04-02</div>
<div class="text-green-300">→</div>
<div class="bg-green-900/30 text-green-300 rounded p-1">"2026-04-02"</div>

<div class="bg-amber-900/30 text-amber-300 rounded p-1">NULL</div>
<div class="text-amber-300">→</div>
<div class="bg-amber-900/30 text-amber-300 rounded p-1">
<span v-mark.circle.amber="2">null</span>
</div>

</div>

<div class="text-sm mt-1">

- En quest, der endnu ikke er gennemført, har ingen CompletionDate.

</div>

</div>

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-teal-300 font-semibold mb-1">
Checking for NULL
</div>

```csharp {all|1|2-4}
int index = reader.GetOrdinal("CompletionDate");
string? completionDate = reader.IsDBNull(index)
    ? null
    : reader.GetString(index);
```

<div v-click="1" class="text-sm mt-2">

- GetOrdinal finder kolonnens indeks.

</div>

<div v-click="2" class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mt-2 text-sm">

- IsDBNull kontrollerer, om kolonnen indeholder SQL NULL.
- <span class="text-amber-300">True:</span> SQL NULL oversættes til C# null.
- <span class="text-green-300">False:</span> Kolonnens tekstværdi aflæses.

</div>

</div>

</div>

<div v-click="2" class="mt-2 bg-amber-900/20 border-l-4 border-amber-400 rounded-r-lg px-3 py-1 text-sm">

- En typed getter som GetString kan ikke aflæse SQL NULL direkte.
- NULL er ikke det samme som en tom string eller værdien 0.

</div>

---
layout: default
---

<div class="text-blue-300">

# Mapping fra objekt til database

</div>

- Data Mapping kan også foregå fra objekter til relationelle data.
- Objektets properties anvendes som parameterværdier i SQL-kommandoen.

<div class="grid grid-cols-[0.85fr_1.3fr] gap-4 mt-2 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-purple-300 font-semibold mb-1">
Object Model
</div>

```csharp
public class Player
{
    public long PlayerID { get; set; }
    public string Username { get; set; } = "";
    public string Email { get; set; } = "";
    public string CreatedDate { get; set; } = "";
}
```

<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2 mt-2 text-sm">

<div class="text-purple-300 font-semibold">
Player Instance
</div>

- PlayerID = 0
- Username = "Nova"
- Email = "nova@example.com"
- CreatedDate = "2026-04-01"

</div>

</div>

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-teal-300 font-semibold mb-1">
Object-to-Database Mapping
</div>

```csharp {all|1-4|6-8|10}
command.CommandText = """
    INSERT INTO Player (Username, Email, CreatedDate)
    VALUES (@username, @email, @createdDate);
    """;

command.Parameters.AddWithValue("@username", player.Username);
command.Parameters.AddWithValue("@email", player.Email);
command.Parameters.AddWithValue("@createdDate", player.CreatedDate);

int affectedRows = command.ExecuteNonQuery();
```

<div v-click="1" class="text-sm mt-2">

- PlayerID udelades, da værdien genereres af databasen.

</div>

<div v-click="2" class="text-sm">

- Parameterværdierne aflæses direkte fra objektets properties.

</div>

<div v-click="3" class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Objektets data indsættes som en ny række i Player-tabellen.

</div>

</div>

</div>


---
layout: default
---

<div class="text-blue-300">

# Databasegenererede Primary Keys

</div>

- Når databasen genererer en Primary Key, kender applikationen ikke værdien på forhånd.
- SQLite understøtter RETURNING, som returnerer værdier fra den indsatte række.

<div class="grid grid-cols-[1.4fr_1fr] gap-3 mt-2 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|1-5|11|12}
command.CommandText = """
    INSERT INTO Player (Username, Email, CreatedDate)
    VALUES (@username, @email, @createdDate)
    RETURNING PlayerID;
    """;

command.Parameters.AddWithValue("@username", player.Username);
command.Parameters.AddWithValue("@email", player.Email);
command.Parameters.AddWithValue("@createdDate", player.CreatedDate);

long generatedId = (long)command.ExecuteScalar()!;
player.PlayerID = generatedId;
```

<div v-click="1" class="text-sm mt-2">

- <span v-mark.underline.teal="1">RETURNING PlayerID</span> angiver, hvilken værdi databasen skal returnere.

</div>

<div v-click="2" class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- ExecuteScalar anvendes, fordi INSERT med RETURNING her returnerer en enkelt værdi.
- Objektets PlayerID opdateres eksplicit i C#.

</div>

</div>

<div class="min-w-0 text-sm">

<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2">

<div class="text-purple-300 font-semibold">
Before INSERT
</div>

<div class="font-mono mt-1">
<div>PlayerID = <span v-mark.circle.amber="1" class="text-amber-300">0</span></div>
<div>Username = "Nova"</div>
</div>

</div>

<div v-click="2" class="text-center text-teal-300 leading-none my-1">
↓
</div>

<div
    v-motion
    :initial="{ opacity: 0, y: -10 }"
    :click-2="{ opacity: 1, y: 0, transition: { duration: 350 } }"
    class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2"
>

<div class="text-blue-300 font-semibold">
Returned Value
</div>

<div class="font-mono mt-1">

PlayerID = <span v-mark.circle.teal="2" class="text-teal-300">6</span>

</div>

</div>

<div v-click="3" class="text-center text-teal-300 leading-none my-1">
↓
</div>

<div
    v-motion
    :initial="{ opacity: 0, y: -10 }"
    :click-3="{ opacity: 1, y: 0, transition: { duration: 350 } }"
    class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2"
>

<div class="text-purple-300 font-semibold">
After INSERT and Assignment
</div>

<div class="font-mono mt-1">

<div>PlayerID = <span v-mark.circle.teal="3" class="text-teal-300">6</span></div>
<div>Username = "Nova"</div>

</div>

</div>

</div>

</div>


---
layout: default
---

<div class="text-blue-300">

# Opdatering af objekter i databasen

</div>

- Et eksisterende objekts Primary Key kan anvendes til at identificere den tilsvarende række i databasen.
- Objektets øvrige properties leverer de værdier, der skal opdateres.

<div class="grid grid-cols-[1.4fr_1fr] gap-3 mt-2 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|1|3-7|9-11|13}
player.Email = "new@example.com";

command.CommandText = """
    UPDATE Player
    SET Username = @username, Email = @email
    WHERE PlayerID = @playerId;
    """;

command.Parameters.AddWithValue("@username", player.Username);
command.Parameters.AddWithValue("@email", player.Email);
command.Parameters.AddWithValue("@playerId", player.PlayerID);

int affectedRows = command.ExecuteNonQuery();
```

<div v-click="3" class="mt-2 bg-slate-800/60 border border-slate-600 rounded-lg p-2 text-sm">

<div class="text-teal-300 font-semibold">
Parameter Binding
</div>

- Objektets properties bindes til de tilsvarende SQL Parameters.

</div>

</div>

<div class="min-w-0 text-sm">

<div v-click="1" class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2">

<div class="text-purple-300 font-semibold">
Player Instance
</div>

- <span v-mark.circle.purple="[2, 3]"><span v-mark.teal="3">PlayerID = 6</span></span>
- <span v-mark.teal="3">Username = "Nova"</span>
- <span v-mark.teal="3">Email = "new@example.com"</span>

</div>

<div v-click="2" class="mt-2">

<div class="text-teal-300 font-semibold">
Object Identity
</div>

- PlayerID identificerer rækken, der skal opdateres.

</div>

<div v-click="4" class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2 mt-2">

<div class="text-blue-300 font-semibold">
Affected Rows
</div>

- 1: Rækken er opdateret.
- 0: Ingen tilsvarende række blev fundet.

</div>

</div>

</div>

<div v-click="4" class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Objektets identitet bevares, selvom værdierne i dets properties ændres.

</div>

---
layout: default
---

<div class="text-blue-300">

# Mapping af nullable properties

</div>

- En nullable property i C# kan indeholde værdien null.
- Ved skrivning til databasen repræsenteres SQL NULL med DBNull.Value.

<div class="grid grid-cols-2 gap-4 mt-2 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-purple-300 font-semibold mb-1">
Nullable Property
</div>

```csharp
public string? CompletionDate { get; set; }
```

<div class="text-teal-300 font-semibold mt-3 mb-1">
Parameter Binding
</div>

```csharp {all|1-3}
command.Parameters.AddWithValue(
    "@completionDate",
    (object?)quest.CompletionDate ?? DBNull.Value);
```

<div v-click="1" class="text-sm mt-2">

- Null-coalescing operatoren (??) anvender DBNull.Value, hvis propertyens værdi er null.

</div>

</div>

<div class="min-w-0">

<div class="text-blue-300 font-semibold mb-1">
Value Mapping
</div>

<div class="grid grid-cols-3 gap-px text-center text-xs">

<div class="bg-slate-700 p-2">C# Property</div>
<div class="bg-slate-700 p-2">Parameter Value</div>
<div class="bg-slate-700 p-2">SQLite Value</div>

<div class="bg-slate-800 p-2">"2026-04-02"</div>
<div class="bg-slate-800 p-2">"2026-04-02"</div>
<div class="bg-slate-800 p-2">TEXT</div>

<div class="bg-amber-900/30 p-2">null</div>
<div class="bg-amber-900/30 p-2">DBNull.Value</div>
<div class="bg-amber-900/30 p-2">NULL</div>

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mt-3 text-sm">

<div class="text-teal-300 font-semibold">
Mapping Directions
</div>

- Database → Object: IsDBNull() og null.
- Object → Database: null og DBNull.Value.

</div>

</div>

</div>

<div class="mt-2 bg-amber-900/20 border-l-4 border-amber-400 rounded-r-lg px-3 py-1 text-sm">

- Databasens constraints gælder fortsat. SQL NULL kan kun gemmes i en kolonne, der tillader det.

</div>

---
layout: default
---

<div class="text-blue-300">

# Samlet eksempel – Data Mapping

</div>

- Databaseadgang og Data Mapping kan indkapsles i en metode.

<div class="grid grid-cols-2 gap-3 mt-1 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-teal-300 font-semibold mb-1">
Connection og Command
</div>

```csharp
Player? GetPlayerById(long id)
{
    using var connection =
        new SqliteConnection(connectionString);
    connection.Open();
    using var command = connection.CreateCommand();

    command.CommandText = """
        SELECT PlayerID, Username,
               Email, CreatedDate
        FROM Player
        WHERE PlayerID = @id;
        """;
    command.Parameters.AddWithValue("@id", id);
```

</div>

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-purple-300 font-semibold mb-1">
Execution og Data Mapping
</div>

```csharp
    using var reader = command.ExecuteReader();

    if (!reader.Read())
        return null;

    return new Player
    {
        PlayerID = reader.GetInt64(0),
        Username = reader.GetString(1),
        Email = reader.GetString(2),
        CreatedDate = reader.GetString(3)
    };
}
```

</div>

</div>

<div class="mt-1 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm leading-tight">

- Metoden returnerer et Player-objekt eller null.
- Databaseressourcerne frigives automatisk ved metodens afslutning.
- Objektet kan anvendes uden en åben databaseforbindelse.

</div>


---
layout: default
---

<div class="text-blue-300">

# Objekter i hukommelsen og databasen

</div>

- Data Mapping opretter objekter i applikationens hukommelse på baggrund af data fra databasen.
- Objektet indeholder en kopi af de værdier, der blev aflæst på tidspunktet for databaseoperationen.

<div class="grid grid-cols-[1fr_0.25fr_1fr] gap-3 mt-4 items-center">

<div class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-3">

<div class="text-blue-300 font-semibold mb-2">
Persistent Data – Database
</div>

| CharacterID | Name | Level |
|---|---|---|
| 1 | Arin | 1 |

<div class="text-sm">

- Data er gemt i databasefilen.
- Data eksisterer uafhængigt af applikationen.

</div>

</div>

<div v-click="1" class="text-center">

<div class="text-teal-300 text-xs font-semibold">
SELECT

Mapping
</div>

<div class="text-teal-300 text-3xl">
→
</div>

</div>

<div v-click="1" class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-3">

<div class="text-purple-300 font-semibold mb-2">
Runtime Data – RAM
</div>

<div class="font-mono text-sm">

CharacterSummary

- CharacterID = 1
- Name = "Arin"
- Level = 1

</div>

<div class="text-sm">

- Objektet eksisterer i applikationens hukommelse.

</div>

</div>

</div>

<div v-click="1" class="mt-3 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-2 text-sm">

- Objektet og rækken i databasen er to selvstændige repræsentationer af de samme data.
- Der eksisterer ikke en automatisk forbindelse mellem dem efter mappingen.

</div>

---
layout: default
---

<div class="text-blue-300">

# Ændring af objekter i hukommelsen

</div>

- Når en property ændres i C#, ændres objektets tilstand i hukommelsen.
- Ændringen påvirker ikke automatisk den tilsvarende række i databasen.

<div class="grid grid-cols-2 gap-4 mt-2 items-start">

<div>

<div class="text-purple-300 font-semibold mb-1">
Object Modification
</div>

```csharp {all|1|3}
character.Level++;

Console.WriteLine(character.Level);
```

<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2 mt-2">

<div class="text-purple-300 font-semibold mb-1">
CharacterSummary – RAM
</div>

<div class="font-mono text-sm">

- CharacterID = 1
- Name = "Arin"

</div>

<div class="grid grid-cols-[1fr_auto_1fr] gap-2 mt-2 items-center text-center font-mono text-sm">

<div class="bg-slate-800 rounded p-2">

<div>Before</div>
<div>Level = 1</div>

</div>

<div v-click="1" class="text-teal-300 text-xl">
→
</div>

<div
    v-motion
    :initial="{ opacity: 0, x: -15 }"
    :click-1="{ opacity: 1, x: 0, transition: { duration: 400 } }"
    class="bg-teal-900/40 border border-teal-400/60 rounded p-2"
>

<div>After</div>
<div>Level = <span v-mark.circle.teal="1">2</span></div>

</div>

</div>

</div>

</div>

<div>

<div class="text-blue-300 font-semibold mb-1">
Character – Database
</div>

<div class="grid grid-cols-3 gap-px text-center text-sm">

<div class="bg-slate-700 p-1">CharacterID</div>
<div class="bg-slate-700 p-1">Name</div>
<div class="bg-slate-700 p-1">Level</div>

<div class="bg-slate-800 p-1">1</div>
<div class="bg-slate-800 p-1">Arin</div>

<div class="p-1 transition-colors duration-300"
    :class="$clicks >= 1 ? 'bg-amber-900/40 text-amber-300' : 'bg-slate-800'">
<span v-mark.circle.amber="1">1</span>
</div>

</div>

<div v-click="1" class="bg-amber-900/20 border border-amber-400/60 rounded-lg p-2 mt-2 text-sm">

<div class="text-amber-300 font-semibold">
No Database Operation
</div>

- Der er ikke udført en UPDATE-kommando.
- Rækken i databasen er derfor uændret.

</div>

<div v-click="2" class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mt-2">

<div class="text-slate-300 text-xs mb-1">
Console Output
</div>

<div class="font-mono text-teal-300">
<span v-mark.circle.teal="2">2</span>
</div>

</div>

</div>

</div>

<div v-click="2" class="mt-2 bg-amber-900/20 border-l-4 border-amber-400 rounded-r-lg px-3 py-1 text-sm">

- Hvis applikationen afsluttes nu, går ændringen tabt. Databasen indeholder stadig Level = 1.

</div>

---
layout: default
---

<div class="text-blue-300">

# Objektidentitet og databaseidentitet

</div>

- En Primary Key identificerer entydigt en række inden for en bestemt tabel.
- En objektreference identificerer en bestemt objektinstans i applikationens hukommelse.

```csharp {all|1-2|4|5}
CharacterSummary first = LoadCharacter(1)!;
CharacterSummary second = LoadCharacter(1)!;

Console.WriteLine(ReferenceEquals(first, second));
Console.WriteLine(first.CharacterID == second.CharacterID);
```

<div class="grid grid-cols-3 gap-3 mt-2 items-start">

<div v-click="1"
    class="bg-purple-900/20 border rounded-lg p-2 text-sm transition-colors duration-300"
    :class="$clicks === 2 ? 'border-amber-400' : 'border-purple-400/60'">

<div class="text-purple-300 font-semibold">
Object – <span v-mark.circle.amber="2">first</span>
</div>

<div class="font-mono">

- CharacterID = <span v-mark.circle.teal="3">1</span>
- Name = "Arin"
- Level = 1

</div>

</div>

<div v-click="1"
    class="bg-purple-900/20 border rounded-lg p-2 text-sm transition-colors duration-300"
    :class="$clicks === 2 ? 'border-amber-400' : 'border-purple-400/60'">

<div class="text-purple-300 font-semibold">
Object – <span v-mark.circle.amber="2">second</span>
</div>

<div class="font-mono">

- CharacterID = <span v-mark.circle.teal="3">1</span>
- Name = "Arin"
- Level = 1

</div>

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 text-sm">

<div class="text-slate-300 font-semibold">
Console Output
</div>

<div v-click="2" class="mt-1">

<div class="text-xs text-amber-300">
Object Identity
</div>

<div class="font-mono text-amber-300">
<span v-mark.circle.amber="2">False</span>
</div>

</div>

<div v-click="3" class="mt-2">

<div class="text-xs text-teal-300">
Database Identity
</div>

<div class="font-mono text-teal-300">
<span v-mark.circle.teal="3">True</span>
</div>

</div>

</div>

</div>

<div v-click="3" class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- To forskellige objektinstanser kan repræsentere den samme række i databasen.
- Ændringer i det ene objekt påvirker ikke automatisk det andet objekt.

</div>


---
layout: default
---

<div class="text-blue-300">

# Persistence og Change Tracking

</div>

- Persistence handler om at bevare data, efter applikationen er afsluttet.
- Ved manuel Data Mapping med ADO.NET registreres ændringer i applikationens objekter ikke automatisk (Change Tracking).
- Applikationen skal eksplicit udføre de nødvendige SQL-kommandoer.

<div class="grid grid-cols-[1.4fr_1fr] gap-3 mt-2 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|1|3-10|12}
character.Level++;

command.CommandText = """
    UPDATE Character
    SET Level = @level
    WHERE CharacterID = @id;
    """;

command.Parameters.AddWithValue("@level", character.Level);
command.Parameters.AddWithValue("@id", character.CharacterID);

int affectedRows = command.ExecuteNonQuery();
```

<div v-click="3" class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Frigivelse af en Connection eller DataReader gemmer ikke ændringer i applikationens objekter.

</div>

</div>

<div class="min-w-0 text-sm">

<div v-click="1" class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2">

<div class="text-purple-300 font-semibold">
Runtime Data
</div>

<div class="flex items-center justify-center gap-3 font-mono mt-1">

<div class="bg-slate-800 rounded px-2 py-1">Level = 1</div>

<div class="text-teal-300">→</div>

<div class="bg-teal-900/40 text-teal-300 rounded px-2 py-1">
Level = <span v-mark.circle.teal="1">2</span>
</div>

</div>

</div>

<div v-click="2" class="text-center text-teal-300 leading-none my-1">
↓
</div>

<div
    v-motion
    :initial="{ opacity: 0, y: -10 }"
    :click-2="{ opacity: 1, y: 0, transition: { duration: 350 } }"
    class="bg-teal-900/20 border border-teal-400/60 rounded-lg p-2"
>

<div class="text-teal-300 font-semibold">
Explicit Database Operation
</div>

<div class="grid grid-cols-2 gap-px text-center text-xs font-mono mt-1">

<div class="bg-slate-700 p-1">Parameter</div>
<div class="bg-slate-700 p-1">Value</div>

<div class="bg-teal-900/40 text-teal-300 p-1">@level</div>
<div class="bg-teal-900/40 text-teal-300 p-1">
<span v-mark.circle.teal="2">2</span>
</div>

<div class="bg-slate-800 p-1">@id</div>
<div class="bg-slate-800 p-1">1</div>

</div>

</div>

<div v-click="3" class="text-center text-teal-300 leading-none my-1">
↓
</div>

<div
    v-motion
    :initial="{ opacity: 0, y: -10 }"
    :click-3="{ opacity: 1, y: 0, transition: { duration: 350 } }"
    class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2"
>

<div class="text-blue-300 font-semibold">
Persistent Data
</div>

<div class="grid grid-cols-3 gap-px text-center text-xs mt-1">

<div class="bg-slate-700 p-1">CharacterID</div>
<div class="bg-slate-700 p-1">Name</div>
<div class="bg-slate-700 p-1">Level</div>

<div class="bg-slate-800 p-1">1</div>
<div class="bg-slate-800 p-1">Arin</div>
<div class="bg-teal-900/40 text-teal-300 p-1">
<span v-mark.circle.teal="3">2</span>
</div>

</div>

</div>

</div>

</div>

---
layout: default
---

<div class="text-blue-300">

# Håndtering af databaseoperationers resultat

</div>

- En databaseoperation kan gennemføres korrekt uden at returnere eller ændre nogen data.
- Applikationen skal fortolke resultatet ud fra den udførte operation.

<div class="grid grid-cols-2 gap-3 mt-3">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold">
SELECT – Multiple Rows
</div>

- Ingen matchende rækker kan repræsenteres med en tom List.
- Eksempelvis en spiller uden Characters.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold">
SELECT – Single Row
</div>

- En manglende række kan repræsenteres med null.
- Eksempelvis opslag på et ukendt PlayerID.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold">
UPDATE / DELETE
</div>

- ExecuteNonQuery kan returnere 0 påvirkede rækker.
- Eksempelvis sletning af en spiller, der ikke eksisterer.

</div>

<div class="bg-amber-900/20 border border-amber-400/60 rounded-lg p-3">

<div class="text-amber-300 font-semibold">
Exception
</div>

- Databaseoperationen kunne ikke gennemføres korrekt.
- Eksempelvis en overtrædelse af en UNIQUE constraint.

</div>

</div>

<div class="mt-1 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Et tomt resultatsæt eller 0 påvirkede rækker er ikke i sig selv en databasefejl.

</div>

---
layout: default
---

<div class="text-blue-300">

# Håndtering af nullable returværdier

</div>

- En metode, der foretager opslag på en enkelt række, kan returnere null, hvis rækken ikke eksisterer.
- Nullable Reference Types gør det muligt at udtrykke dette gennem metodens returtype.

<div class="grid grid-cols-2 gap-4 mt-2 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-teal-300 font-semibold mb-1">
Explicit Null Check
</div>

```csharp
Player? player = GetPlayerById(6);

if (player is not null)
{
    Console.WriteLine(player.Username);
}
else
{
    Console.WriteLine("Player not found");
}
```

<div class="bg-teal-900/20 border border-teal-400/60 rounded-lg p-2 mt-2 text-sm">

- Returværdien kontrolleres ved runtime.
- Applikationen håndterer begge mulige resultater.

</div>

</div>

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-amber-300 font-semibold mb-1">
Null-Forgiving Operator (!)
</div>

```csharp
Player player = GetPlayerById(6)!;

Console.WriteLine(player.Username);
```

<div class="bg-amber-900/20 border border-amber-400/60 rounded-lg p-2 mt-2 text-sm">

- Operatoren undertrykker compilerens nullable-advarsel.
- Der foretages ingen kontrol ved runtime.
- Hvis player er null, vil adgangen til Username medføre en NullReferenceException.

</div>

</div>

</div>

<div class="mt-3 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Anvend eksplicit null-kontrol, når en manglende række er et muligt resultat.

</div>

---
layout: default
---

<div class="text-blue-300">

# Exceptions og databaseoperationer

</div>

- En databaseoperation kan fejle, selvom C#-koden kan kompileres.
- Microsoft.Data.Sqlite anvender SqliteException til at rapportere fejl fra SQLite.

<div class="grid grid-cols-2 gap-3 mt-3">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold">
Connection Errors
</div>

- Databasefilen eksisterer ikke ved ReadWrite.
- Applikationen mangler adgang til databasefilen.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold">
SQL Errors
</div>

- SQL-kommandoen indeholder en syntaksfejl.
- En refereret tabel eller kolonne eksisterer ikke.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold">
Constraint Violations
</div>

- En Username-værdi eksisterer allerede.
- En Foreign Key refererer til en række, der ikke eksisterer.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold">
Database Availability
</div>

- Databasen er midlertidigt låst.
- Databasefilen er beskadiget.

</div>

</div>

<div class="mt-2 bg-amber-900/20 border-l-4 border-amber-400 rounded-r-lg px-3 py-1 text-sm">

- SQL Parameters beskytter mod SQL Injection gennem parameterværdier, men forhindrer ikke databasefejl eller overtrædelse af constraints.

</div>


---
layout: default
---

<div class="text-blue-300">

# Håndtering af databasefejl

</div>

- Mulige exceptions kan undersøges gennem IntelliSense og API-dokumentationen.
- SqliteException indeholder fejlkoder, der beskriver årsagen til fejlen.

<div class="grid grid-cols-[1.3fr_1fr] gap-3 mt-2 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|1|3-7|8-12}
const int SQLITE_CONSTRAINT_UNIQUE = 2067;

try
{
    command.ExecuteNonQuery();
    Console.WriteLine("Player created");
}
catch (SqliteException ex)
    when (ex.SqliteExtendedErrorCode ==
          SQLITE_CONSTRAINT_UNIQUE)
{
    Console.WriteLine("Duplicate username or email");
}
```

</div>

<div class="min-w-0 bg-slate-800/60 border border-slate-600 rounded-lg p-2 text-sm">

<div v-click="1">

<div class="text-purple-300 font-semibold">
Error Code
</div>

- SqliteExtendedErrorCode er af typen int.
- Fejlkoden 2067 findes i SQLite-dokumentationen.

</div>

<div v-click="2" class="mt-2">

<div class="text-teal-300 font-semibold">
Try
</div>

- Databaseoperationen forsøges udført.

</div>

<div v-click="3" class="mt-2">

<div class="text-amber-300 font-semibold">
Exception Filter
</div>

- when sikrer, at kun den specifikke fejl håndteres.
- Andre exceptions propagerer.

</div>

</div>

</div>

<div class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- C# kræver ikke, at mulige exceptions angives i metodens signatur. Derfor anvendes dokumentationen.

</div>

<div class="mt-1 text-xs">

Dokumentation: [Microsoft – SqliteException](https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlite.sqliteexception) · [SQLite – Result and Error Codes](https://www.sqlite.org/rescode.html)

</div>

---
layout: default
---

<div class="text-blue-300">

# Validering og forretningsregler

</div>

- Korrekt SQL og succesfuld udførelse er ikke nødvendigvis ensbetydende med, at en operation giver mening i applikationen.
- Validering kan foregå på forskellige niveauer.

<div class="grid grid-cols-3 gap-3 mt-3 items-start">

<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-3">

<div class="text-purple-300 font-semibold mb-1">
Input Validation
</div>

<div class="text-sm">

- Kontrollerer, om input har et acceptabelt format.
- Foretages typisk, inden databaseoperationen udføres.

</div>

<div class="border-t border-purple-400/30 mt-2 pt-2 text-sm">

<div class="text-purple-300 font-semibold">
Eksempler
</div>

- Username må ikke være tomt.
- Email skal have et gyldigt format.

</div>

</div>

<div class="bg-teal-900/20 border border-teal-400/60 rounded-lg p-3">

<div class="text-teal-300 font-semibold mb-1">
Business Rules
</div>

<div class="text-sm">

- Kontrollerer, om operationen er tilladt i applikationens domæne.
- Afhænger af applikationens krav.

</div>

<div class="border-t border-teal-400/30 mt-2 pt-2 text-sm">

<div class="text-teal-300 font-semibold">
Eksempler
</div>

- En Guild Leader skal være medlem af sin egen Guild.
- En gennemført quest må ikke belønnes igen.

</div>

</div>

<div class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-3">

<div class="text-blue-300 font-semibold mb-1">
Database Constraints
</div>

<div class="text-sm">

- Håndhæver regler defineret i databasestrukturen.
- Gælder uafhængigt af applikationens validering.

</div>

<div class="border-t border-blue-400/30 mt-2 pt-2 text-sm">

<div class="text-blue-300 font-semibold">
Eksempler
</div>

- Username skal være unik.
- PlayerID skal referere til en eksisterende Player.

</div>

</div>

</div>

<div class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-2 text-sm">

- De forskellige former for validering supplerer hinanden.
- Applikationens validering erstatter ikke databasens constraints.

</div>




---
layout: default
---

<div class="text-blue-300">

# Databaseforbindelsens levetid

</div>

- En databaseforbindelse behøver ikke være åben i hele applikationens levetid.
- For selvstændige CRUD-operationer kan hver metode håndtere sin egen Connection.

<div class="grid grid-cols-2 gap-3 mt-2 text-sm items-start">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-purple-300 font-semibold mb-2">
Persistent Connection
</div>

<div class="flex items-center justify-between gap-1 text-xs text-center mb-2">

<div class="bg-blue-900/40 border border-blue-400/60 rounded p-1">Open</div>
<div class="text-slate-400">→</div>
<div class="bg-teal-900/40 border border-teal-400/60 rounded p-1">Operation A</div>
<div class="text-slate-400">→</div>
<div class="bg-teal-900/40 border border-teal-400/60 rounded p-1">Operation B</div>
<div class="text-slate-400">→</div>
<div class="bg-blue-900/40 border border-blue-400/60 rounded p-1">Dispose</div>

</div>

- Samme Connection anvendes til flere operationer.
- Applikationen administrerer forbindelsens levetid.
- Forbindelsen kan være åben, selvom den ikke anvendes.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold mb-2">
Connection per Operation
</div>

<div class="grid grid-cols-[1fr_auto_1.5fr_auto_1fr] gap-1 items-center text-xs text-center mb-2">

<div class="bg-blue-900/40 border border-blue-400/60 rounded p-1">Open</div>
<div class="text-slate-400">→</div>
<div class="bg-teal-900/40 border border-teal-400/60 rounded p-1">Operation A</div>
<div class="text-slate-400">→</div>
<div class="bg-blue-900/40 border border-blue-400/60 rounded p-1">Dispose</div>

<div class="bg-blue-900/40 border border-blue-400/60 rounded p-1">Open</div>
<div class="text-slate-400">→</div>
<div class="bg-teal-900/40 border border-teal-400/60 rounded p-1">Operation B</div>
<div class="text-slate-400">→</div>
<div class="bg-blue-900/40 border border-blue-400/60 rounded p-1">Dispose</div>

</div>

- Hver operation håndterer sin egen Connection.
- Connection-objektet frigives efter operationen.
- Mappede objekter kan fortsat anvendes.

</div>

</div>

<div class="mt-2 bg-slate-800/60 border border-slate-600 rounded-lg p-2 text-sm">

<div class="text-purple-300 font-semibold">
Connection Pooling
</div>

- Provideren kan genbruge underliggende databaseforbindelser, selvom applikationen opretter nye Connection-objekter.

</div>

<div class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- I øvelserne anvender vi Connection per Operation. Sammenhængende SQL-kommandoer kan dog have behov for at dele en Connection.

</div>

---
layout: default
---

<div class="text-blue-300">

# Opsummering af databaseprogrammering

</div>

<div class="flex items-center justify-between gap-1 mt-2 mb-3 text-xs text-center font-semibold">

<div class="flex-1 bg-purple-900/30 border border-purple-400/60 rounded p-2">
Application
</div>

<div class="text-teal-300 text-xl">→</div>

<div class="flex-1 bg-slate-800 border border-slate-600 rounded p-2">
Connection
</div>

<div class="text-teal-300 text-xl">→</div>

<div class="flex-1 bg-slate-800 border border-slate-600 rounded p-2">
Command & Parameters
</div>

<div class="text-teal-300 text-xl">→</div>

<div class="flex-1 bg-blue-900/30 border border-blue-400/60 rounded p-2">
Database
</div>

<div class="text-teal-300 text-xl">→</div>

<div class="flex-1 bg-purple-900/30 border border-purple-400/60 rounded p-2">
Result & Mapping
</div>

</div>

<div class="grid grid-cols-2 gap-2 text-sm">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold">
Connection Management
</div>

- Connection Strings konfigurerer forbindelsen.
- using sikrer automatisk frigivelse af ressourcer.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold">
Commands og CRUD
</div>

- SQL-kommandoer udføres gennem en Command.
- Execute-metoden vælges ud fra det ønskede resultat.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold">
SQL Parameters
</div>

- Dynamiske værdier adskilles fra SQL-strukturen.
- Parameterisering beskytter mod SQL Injection gennem parameterværdier.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold">
Data Mapping
</div>

- Resultatsæt mappes til objekter og samlinger.
- Objektets properties kan anvendes som SQL Parameters.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold">
Persistence
</div>

- Objekter og databaserækker har selvstændige tilstande.
- Ændringer gemmes gennem eksplicitte SQL-kommandoer.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold">
Error Handling
</div>

- Returværdier og exceptions skal håndteres korrekt.
- Validering supplerer databasens constraints.

</div>

</div>


---
layout: default
---

<div class="text-blue-300">

# Øvelse 2 – CRUD med objekter

</div>

<div class="text-purple-300 font-semibold">
RealmQuest – Player Management
</div>

- Implementér funktionalitet til administration af Players i RealmQuest.
- Anvend Player-objekter til at repræsentere data fra databasen.

<div class="grid grid-cols-2 gap-4 mt-2 items-start">

<div class="min-w-0">

<div class="text-blue-300 font-semibold mb-1">
Database Table – Player
</div>

<div class="grid grid-cols-[1fr_0.7fr_1.4fr] gap-px text-xs">

<div class="bg-slate-700 p-1 font-semibold">Column</div>
<div class="bg-slate-700 p-1 font-semibold">Type</div>
<div class="bg-slate-700 p-1 font-semibold">Constraint</div>

<div class="bg-slate-800 p-1">PlayerID</div>
<div class="bg-slate-800 p-1">INTEGER</div>
<div class="bg-slate-800 p-1">PK</div>

<div class="bg-slate-800 p-1">Username</div>
<div class="bg-slate-800 p-1">TEXT</div>
<div class="bg-slate-800 p-1">UNIQUE, NOT NULL</div>

<div class="bg-slate-800 p-1">Email</div>
<div class="bg-slate-800 p-1">TEXT</div>
<div class="bg-slate-800 p-1">UNIQUE, NOT NULL</div>

<div class="bg-slate-800 p-1">CreatedDate</div>
<div class="bg-slate-800 p-1">TEXT</div>
<div class="bg-slate-800 p-1">NOT NULL</div>

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mt-2 text-sm">

<div class="text-teal-300 font-semibold">
Forberedelse
</div>

- Anvend RealmQuest og Microsoft.Data.Sqlite.
- Genbrug RealmQuest-forbindelsen fra Øvelse 1, del 2. Gem projektet med de fem CRUD-metoder til dag 2.

</div>

</div>

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-purple-300 font-semibold mb-1">
Object Model
</div>

```csharp
public class Player
{
    public long PlayerID { get; set; }
    public string Username { get; set; } = "";
    public string Email { get; set; } = "";
    public string CreatedDate { get; set; } = "";
}
```

<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2 mt-2 text-sm">

- Implementér Player-klassen som grundlag for Data Mapping og CRUD-operationer.

</div>

</div>

</div>


---
layout: default
---

<div class="text-blue-300">

# Øvelse 2 – Implementering

</div>

- Implementér følgende fem metoder til databaseadgang.
- Metoderne skal kunne anvendes uafhængigt af hinanden.

<div class="grid grid-cols-[1.2fr_1fr] gap-3 mt-2 items-start">

<div class="text-sm">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mb-1">

<div class="text-teal-300 font-mono text-xs font-semibold">
List&lt;Player&gt; GetAllPlayers()
</div>

- Returnér alle Players som en liste af objekter.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mb-1">

<div class="text-teal-300 font-mono text-xs font-semibold">
Player? GetPlayerById(long id)
</div>

- Returnér den fundne Player eller null.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mb-1">

<div class="text-teal-300 font-mono text-xs font-semibold">
long CreatePlayer(Player player)
</div>

- Indsæt en Player og returnér det genererede ID.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mb-1">

<div class="text-teal-300 font-mono text-xs font-semibold">
bool UpdatePlayer(Player player)
</div>

- Opdatér Username og Email ud fra PlayerID.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-mono text-xs font-semibold">
bool DeletePlayer(long id)
</div>

- Slet den Player, der har det angivne ID.

</div>

</div>

<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-3 text-sm">

<div class="text-purple-300 font-semibold mb-1">
Implementeringskrav
</div>

- Hver metode opretter og åbner sin egen Connection.
- Anvend using til ressourcehåndtering.
- Anvend SQL Parameters til alle dynamiske værdier.
- Anvend Data Mapping ved læsning og skrivning af objekter.
- UpdatePlayer og DeletePlayer returnerer true, hvis en række blev påvirket, og ellers false.
- CreatedDate ændres ikke ved UPDATE.

</div>

</div>

---
layout: default
---

<div class="text-blue-300">

# Øvelse 2 – Verifikation og fejlhåndtering

</div>

- Afprøv de implementerede metoder fra applikationens Program.cs.
- Kontrollér både returværdier, objekter og ændringer i databasen.

<div class="grid grid-cols-2 gap-3 mt-2 items-start text-sm">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold mb-1">
CRUD og Persistence
</div>

- Hent og udskriv alle Players.
- Opret en ny Player og gem det genererede ID i objektet.
- Hent den oprettede Player ud fra dens ID.
- Ændr objektets Email og kontrollér, at databasen endnu ikke er ændret.
- Kald UpdatePlayer og kontrollér ændringen i databasen.
- Slet den Player, du selv har oprettet.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-amber-300 font-semibold mb-1">
Error Handling og Validation
</div>

- Foretag opslag på et ukendt PlayerID.
- Forsøg at opdatere og slette en Player, der ikke eksisterer.
- Forsøg at oprette en Player med et eksisterende Username.
- Håndtér UNIQUE constraint violations med en relevant fejlbesked.
- Afprøv et Username, der indeholder en apostrof.

</div>

</div>

<div class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-2 text-sm">

<div class="text-teal-300 font-semibold">
Verifikation
</div>

- Anvend DB Browser til at kontrollere databasens tilstand.
- Kontrollér, at du undersøger den databasefil, applikationen faktisk anvender.
- Afslut og genstart applikationen for at verificere Persistence.

</div>
