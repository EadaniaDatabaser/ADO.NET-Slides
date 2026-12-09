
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

# Databaseprogrammering

</div>

I den foregående uge har vi arbejdet med:

- Modellering og implementering af relationelle databaser.
- SQL til at oprette, hente, ændre og slette data.
- Manuel databaseadgang gennem DB Browser for SQLite.

I en applikation skal disse operationer i stedet kunne udføres **programmatisk**.

<div class="text-teal-300 font-semibold mt-3">
Eksempler fra computerspil
</div>

<div class="grid grid-cols-2 gap-3 mt-2">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<strong class="text-purple-300">
Character Selection
</strong>

Hente en spillers karakterer.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<strong class="text-purple-300">
Character Progression
</strong>

Gemme en karakters level og XP.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<strong class="text-purple-300">
Quest System
</strong>

Registrere gennemførte quests.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<strong class="text-purple-300">
Inventory System
</strong>

Tilføje og fjerne genstande.

</div>

</div>

---
layout: default
---

<div class="text-blue-300">

# Manuel og programmatisk databaseadgang

</div>

<div class="grid grid-cols-2 gap-4 mt-2">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold">
Manuel databaseadgang
</div>

- Brugeren skriver SQL.
- SQL udføres gennem et databaseværktøj.
- Brugeren aflæser resultatet.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold">
Programmatisk databaseadgang
</div>

- Applikationen udfører SQL.
- Operationer initieres af applikationen.
- Resultatet anvendes i programmets logik.

</div>

</div>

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

<div class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-4 py-2">

**Samme database og SQL-operationer** – forskellig måde at initiere operationerne og anvende resultaterne på.

</div>



---
layout: default
---

<div class="text-blue-300">

# Eksempel på databaseprogrammering

</div>

En spiller logger ind i RealmQuest og skal vælge en af sine karakterer.

<div class="grid grid-cols-[1.2fr_1fr_1fr] gap-3 mt-4 items-start">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold mb-2">
1. Database
</div>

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

</div>

<div class="flex flex-col gap-3">

<div v-click class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold mb-2">
2. SQL-statement
</div>

```sql
SELECT Name, Level
FROM Character
WHERE PlayerID = 1;
```

</div>

<div v-click class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold">
3. Result Set
</div>

<div class="text-sm">

| Name | Level |
|---|---|
| Arin | 1 |
| Bera | 2 |

</div>

</div>

</div>

<div v-click class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-purple-300 font-semibold mb-3">
4. Character Selection
</div>

<div class="flex flex-col gap-2">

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

</div>

</div>

</div>

<div v-click class="mt-4 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-4 py-2">

Applikationen udfører SQL, behandler resultatet og anvender data i brugergrænsefladen.

</div>


---
layout: default
---

<div class="text-blue-300">

# Kommunikation med databasen

</div>

For at udføre databaseoperationer skal applikationen kunne kommunikere med et **Database Management System (DBMS)**.

<div class="grid grid-cols-2 gap-3 mt-4">

<div v-click class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold">

Connection

</div>

- Etablere en forbindelse til databasen.
- Angive, hvilken database der skal anvendes.

</div>

<div v-click class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold">

Command

</div>

- Udføre SQL-statements.
- Overføre værdier til databasen.

</div>

<div v-click class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold">

Result

</div>

- Modtage resultater fra databasen.
- Behandle de returnerede data i applikationen.

</div>

<div v-click class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold">

Resource Management

</div>

- Håndtere fejl ved databaseoperationer.
- Lukke forbindelser og frigive ressourcer.

</div>

</div>

<div v-click class="mt-3 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-4 py-2">

I .NET kan disse operationer udføres gennem **ADO.NET**.

</div>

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

<div v-click class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-4 py-2">

Vi anvender **Microsoft.Data.Sqlite** til at kommunikere med vores RealmQuest-database.

</div>


---
layout: default
---

<div class="text-blue-300">

# ADO.NET – centrale komponenter

</div>

ADO.NET indeholder en række centrale komponenter til udførelse af databaseoperationer.

<div class="grid grid-cols-2 gap-3 mt-4">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold">

Connection

</div>

- Repræsenterer en forbindelse til databasen.
- Anvendes til at etablere og lukke forbindelsen.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold">

Command

</div>

- Repræsenterer en databaseoperation.
- Indeholder SQL og eventuelle parametre.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold">

DataReader

</div>

- Giver adgang til resultatet af en forespørgsel.
- Aflæser data én række ad gangen.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold">

Parameter

</div>

- Repræsenterer en værdi i et SQL-statement.
- Adskiller værdier fra selve SQL-koden.

</div>

</div>

---
layout: default
---

<div class="text-blue-300">

# Opsætning af C#-projekt

</div>

Vi anvender en almindelig C# Console Application til at arbejde med databaseprogrammering.

<div class="grid grid-cols-2 gap-4 mt-4">

<div>

<div class="text-teal-300 font-semibold">

Oprettelse af projekt

</div>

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

<div class="text-teal-300 font-semibold">

Installation af Data Provider

</div>

- Microsoft.Data.Sqlite distribueres som en NuGet-pakke.
- Pakken indeholder de nødvendige klasser til databaseadgang.

<div class="mt-4">

```bash
dotnet add package Microsoft.Data.Sqlite
```

</div>

</div>

</div>

<div class="mt-4 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-4 py-2">

Microsoft.Data.Sqlite kan anvendes i forskellige typer .NET-applikationer, herunder Console Applications og MonoGame.

</div>

---
layout: default
---

<div class="text-blue-300">

# SQLite og databasefilen

</div>

<div class="grid grid-cols-[1.3fr_1fr] gap-6 mt-4">

<div>

- En SQLite-database lagres normalt i en lokal fil.
- Databasefilen indeholder tabeller, relationer og data.
- Applikationen tilgår filen gennem SQLite.
- Der kræves ikke en separat databaseserver.

<div class="text-teal-300 font-semibold mt-4">

RealmQuest

</div>

Vi anvender databasefilen fra den foregående uges arbejde med SQL.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-4">

<div class="text-purple-300 font-semibold mb-3">

Projektstruktur

</div>

```text
RealmQuest/
├── Program.cs
├── RealmQuest.csproj
└── RealmQuest.db
```

<div class="mt-3 text-sm text-gray-300">

Databasefilen placeres i projektmappen.

</div>

</div>

</div>

<div class="mt-4 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-4 py-2">

Applikationen skal kende placeringen af databasefilen for at kunne etablere en forbindelse.

</div>

---
layout: default
---

<div class="text-blue-300">

# Connection String

</div>

- En **Connection String** indeholder de oplysninger, som en Data Provider skal bruge til at etablere en databaseforbindelse.

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3 mt-3">

```csharp
string connectionString = "Data Source=RealmQuest.db";
```

</div>

<div class="grid grid-cols-2 gap-4 mt-4">

<div>

<div class="text-teal-300 font-semibold">

SQLite

</div>

- Placering af databasefilen.
- Adgangstilstand.
- Eventuelle yderligere indstillinger.

</div>

<div>

<div class="text-teal-300 font-semibold">

Serverbaserede DBMS'er

</div>

- Serveradresse og port.
- Databasens navn.
- Autentificeringsoplysninger.
- Eventuelle sikkerhedsindstillinger.

</div>

</div>

<div class="mt-3 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-4 py-2">

Indholdet af en Connection String afhænger af den anvendte Data Provider.

</div>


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

<div class="grid grid-cols-2 gap-3 mt-3">

<div v-click="1" class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold">
Microsoft.Data.Sqlite
</div>

- Giver adgang til SQLite-specifikke klasser.

</div>

<div v-click="2" class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold">
Connection String
</div>

- Angiver, hvilken database der skal anvendes.

</div>

<div v-click="3" class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold">
SqliteConnection
</div>

- Opretter et forbindelsesobjekt.

</div>

<div v-click="4" class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold">
Open()
</div>

- Åbner forbindelsen til databasen.

</div>

</div>



---
layout: default
---

<div class="text-blue-300">

# Håndtering af forbindelser og ressourcer

</div>

- En databaseforbindelse anvender ressourcer, som skal frigives efter brug.
- Forbindelsen bør kun holdes åben, så længe den er nødvendig.

<div class="text-teal-300 font-semibold mt-3">
Forbindelsens livscyklus
</div>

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

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3 mt-3">

<div class="text-purple-300 font-semibold mb-2">
using declaration
</div>

```csharp
using var connection = new SqliteConnection(connectionString);
connection.Open();
```

- Kalder automatisk `Dispose()` ved afslutning af det aktuelle scope.
- Frigiver også forbindelsen, hvis en exception afbryder udførelsen.

</div>




---
layout: default
---

<div class="text-blue-300">

# Automatisk frigivelse af ressourcer

</div>

- Klasser, der implementerer `IDisposable`, kan frigive ressourcer gennem `Dispose()`.
- C# understøtter en **using statement**, som automatiserer frigivelsen.

<div class="grid grid-cols-2 gap-4 mt-3 [&_.slidev-code]:text-[13px] [&_.slidev-code]:leading-relaxed">

<div class="min-w-0">

<div class="text-teal-300 font-semibold mb-2">
Manuel frigivelse
</div>

```csharp
var connection =
    new SqliteConnection(connectionString);

connection.Open();

// Database operations

connection.Dispose();
```

<div class="bg-red-900/20 border-l-4 border-red-400 rounded-r-lg p-2 mt-2 text-sm">

- Programmøren skal selv kalde `Dispose()`.
- En exception kan forhindre kaldet.

</div>

</div>

<div class="min-w-0">

<div class="text-teal-300 font-semibold mb-2">
Using statement
</div>

```csharp
using (var connection =
    new SqliteConnection(connectionString))
{
    connection.Open();

    // Database operations
}
```

<div class="bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg p-2 mt-2 text-sm">

- Kodeblokken afgrænser ressourcens levetid.
- `Dispose()` kaldes automatisk, når blokken forlades, også ved en exception.

</div>

</div>

</div>





---
layout: default
---

<div class="text-blue-300">

# Using statement og using declaration

</div>

C# understøtter to syntakser til automatisk frigivelse af ressourcer.

<div class="grid grid-cols-2 gap-4 mt-3 [&_.slidev-code]:text-[13px] [&_.slidev-code]:leading-relaxed">

<div class="min-w-0">

<div class="text-teal-300 font-semibold mb-2">
Using statement
</div>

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

<div class="text-teal-300 font-semibold mb-2">
Using declaration
</div>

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

</div>

<div class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-2 text-sm">

Vi anvender primært **using declarations** i vores databaseprogrammering.

</div>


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

<div class="grid grid-cols-2 gap-4 mt-3">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold mb-2">
Relative Path
</div>

- Filens placering fortolkes relativt til programmets aktuelle working directory.
- Working directory kan variere afhængigt af, hvordan programmet startes.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold mb-2">
Absolute Path
</div>

- Angiver den fulde placering af databasefilen.
- Er uafhængig af programmets aktuelle working directory.

</div>

</div>

<div class="mt-4 bg-amber-900/20 border-l-4 border-amber-400 rounded-r-lg px-4 py-2">

Hvis SQLite ikke finder databasefilen, kan den som standard oprette en ny, tom database. En forkert sti resulterer derfor ikke nødvendigvis i en fejl, når forbindelsen åbnes.

</div>


---
layout: default
---

<div class="text-blue-300">

# Databasefilen som en del af projektet

</div>

Vi kan inkludere databasefilen i vores C#-projekt og konfigurere den til at blive kopieret til programmets output directory.

<div class="grid grid-cols-2 gap-4 mt-3">

<div>

<div class="text-teal-300 font-semibold mb-2">
Project Directory
</div>

```text
RealmQuest/
├── Program.cs
├── RealmQuest.csproj
└── RealmQuest.db
```

</div>

<div v-click="1">

<div class="text-teal-300 font-semibold mb-2">
Output Directory
</div>

```text
bin/Debug/net10.0/
├── RealmQuest.exe
├── RealmQuest.dll
├── RealmQuest.db
└── ...
```

</div>

</div>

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

<div v-click="2" class="mt-2 bg-amber-900/20 border-l-4 border-amber-400 rounded-r-lg px-4 py-2">

Programmet arbejder på kopien i outputmappen. Ændringer i denne database påvirker ikke automatisk den oprindelige databasefil i projektmappen.

</div>



---
layout: default
---

<div class="text-blue-300">

# Konfiguration af databasefilen

</div>

Visual Studio kan automatisk kopiere databasefilen til outputmappen ved build.

<div class="grid grid-cols-2 gap-4 mt-2 items-start">

<div>

<div class="text-teal-300 font-semibold mb-1">
Visual Studio
</div>

<img
  src="/images/copyIfNewer.png"
  class="max-h-[200px] w-auto object-contain mx-auto rounded"
/>

<div class="mt-1">

<span class="text-purple-300 font-semibold">Copy if newer:</span>
Filen kopieres, hvis den mangler i outputmappen, eller kildefilen er nyere.

</div>

</div>

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-teal-300 font-semibold mb-1">
Project File (.csproj)
</div>

```xml
<ItemGroup>
  <None Update="RealmQuest.db">
    <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
  </None>
</ItemGroup>
```

Indstillingen gemmes i projektfilen og anvendes af .NETs build-system.

</div>

</div>

<div class="mt-2 bg-amber-900/20 border-l-4 border-amber-400 rounded-r-lg px-3 py-1">

**Bemærk:** Copy always kan overskrive runtime-databasen ved hvert build. Copy if newer garanterer heller ikke permanent datalagring.

</div>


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

<div class="grid grid-cols-2 gap-3 mt-3">

<div v-click="1" class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold">
AppContext.BaseDirectory
</div>

- Angiver programmets base directory.
- `Path.Combine()` kombinerer mappen og filnavnet til en samlet sti.

</div>

<div v-click="2" class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold">
Connection String
</div>

- Den konstruerede sti anvendes som Data Source.
- SQLite får dermed den fulde placering af databasefilen.

</div>

</div>

<div v-click="3" class="mt-3 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-4 py-2">

Programmet kan nu finde databasefilen i outputmappen uafhængigt af det aktuelle working directory.

</div>


---
layout: default
---

<div class="text-blue-300">

# Konfiguration af en SQLite-forbindelse

</div>

`SqliteConnectionStringBuilder` gør det muligt at konstruere en connection string gennem properties frem for manuel sammensætning af tekst.

<div class="grid grid-cols-[1.1fr_1fr] gap-4 mt-4 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|3|4|5|all}
var builder = new SqliteConnectionStringBuilder
{
    DataSource = databasePath,
    Mode = SqliteOpenMode.ReadWrite,
    ForeignKeys = true
};
```

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div v-click="1">

<div class="text-teal-300 font-semibold">
DataSource
</div>

Angiver placeringen af databasefilen.

</div>

<div v-click="2" class="mt-3">

<div class="text-teal-300 font-semibold">
Mode
</div>

Tillader læsning og skrivning, men kræver, at databasefilen eksisterer.

</div>

<div v-click="3" class="mt-3">

<div class="text-teal-300 font-semibold">
ForeignKeys
</div>

Aktiverer håndhævelse af foreign key constraints på forbindelsen.

</div>

</div>

</div>




---
layout: default
---

<div class="text-blue-300">

# Den samlede databaseforbindelse

</div>

<div class="grid grid-cols-[1.4fr_1fr] gap-4 mt-2 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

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

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div v-click="1">

<div class="text-teal-300 font-semibold">
Data Provider
</div>

Giver adgang til SQLite-specifikke klasser.

</div>

<div v-click="2" class="mt-2">

<div class="text-teal-300 font-semibold">
Database Path
</div>

Konstruerer en absolut sti til databasefilen.

</div>

<div v-click="3" class="mt-2">

<div class="text-teal-300 font-semibold">
Connection String
</div>

Konfigurerer placering, adgangstilstand og foreign keys.

</div>

<div v-click="4" class="mt-2">

<div class="text-teal-300 font-semibold">
Connection
</div>

Opretter og åbner forbindelsen med automatisk frigivelse.

</div>

</div>

</div>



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

<div class="grid grid-cols-2 gap-3">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold">
Connection
</div>

Bestemmer, hvilken database vi kommunikerer med.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold">
Command
</div>

Bestemmer, hvilken SQL-kommando der skal udføres.

</div>

</div>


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

<div class="grid grid-cols-2 gap-3 mt-4">

<div v-click="1" class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold">
CreateCommand()
</div>

- Opretter et Command-objekt.
- Kommandoen er tilknyttet den eksisterende forbindelse.

</div>

<div v-click="2" class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold">
CommandText
</div>

- Indeholder den SQL-kommando, der skal udføres.
- SQL angives som en almindelig C#-string.

</div>

</div>

<div v-click="3" class="mt-3 bg-amber-900/20 border-l-4 border-amber-400 rounded-r-lg px-4 py-2">

SQL-kommandoen er endnu ikke udført. Vi har kun oprettet og konfigureret et Command-objekt.

</div>


---
layout: default
---

<div class="text-blue-300">

# Metoder til udførelse af SQL

</div>

ADO.NET tilbyder forskellige metoder til udførelse af SQL, afhængigt af hvilken type resultat vi ønsker at behandle.

<div class="flex flex-col gap-3 mt-4">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="grid grid-cols-[1fr_2fr] gap-3 items-center">

<div>

<div class="text-teal-300 font-semibold">
ExecuteReader()
</div>

<div class="text-purple-300 text-sm">
Result Set
</div>

</div>

Returnerer en DataReader, som giver adgang til et resultatsæt med rækker og kolonner.

</div>

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="grid grid-cols-[1fr_2fr] gap-3 items-center">

<div>

<div class="text-teal-300 font-semibold">
ExecuteNonQuery()
</div>

<div class="text-purple-300 text-sm">
Affected Rows
</div>

</div>

Anvendes typisk til INSERT, UPDATE og DELETE og returnerer antallet af påvirkede rækker.

</div>

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="grid grid-cols-[1fr_2fr] gap-3 items-center">

<div>

<div class="text-teal-300 font-semibold">
ExecuteScalar()
</div>

<div class="text-purple-300 text-sm">
Single Value
</div>

</div>

Returnerer værdien fra den første kolonne i den første række af et resultatsæt.

</div>

</div>

</div>



---
layout: default
---

<div class="text-blue-300">

# Læsning af data med ExecuteReader

</div>

`ExecuteReader()` udfører SQL-kommandoen og returnerer en `SqliteDataReader`.

<div class="text-purple-300 font-semibold text-sm mb-1">
Database Table — Character
</div>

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

<div class="grid grid-cols-[1.5fr_1fr] gap-4 mt-2 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-teal-300 font-semibold text-sm mb-1">
C# Application
</div>

```csharp {all|3-4|5|all}
using var command = connection.CreateCommand();

command.CommandText = "SELECT Name, Level FROM Character "
                    + "ORDER BY CharacterID";
using var reader = command.ExecuteReader();
```

</div>

<div v-click="2">

<div class="text-purple-300 font-semibold text-sm mb-1">
Result Set
</div>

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

</div>

<div v-click="2" class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm leading-tight">

DataReaderen giver adgang til SQL-kommandoens resultatsæt, ikke hele databasetabellen. Den starter før den første række.

</div>



---
layout: default
---

<div class="text-blue-300">

# Navigation i et resultatsæt

</div>

`Read()` forsøger at flytte DataReaderen til næste række og returnerer `true`, hvis en række er tilgængelig.

<div class="grid grid-cols-2 gap-5 mt-3 items-start">

<div>

<div class="text-purple-300 font-semibold text-sm mb-2">
Result Set
</div>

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

<div class="text-teal-300 font-semibold text-sm mb-2">
Method Calls
</div>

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

</div>

<div class="mt-3 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-2 text-sm">

- Kun kolonneværdierne i den aktuelle række kan aflæses.
- DataReaderen er forward-only og kan ikke navigere tilbage.

</div>


---
layout: default
---

<div class="text-blue-300">

# Aflæsning af kolonner

</div>

Når DataReaderen er placeret på en række, kan vi tilgå de enkelte kolonneværdier.

<div class="grid grid-cols-[1fr_1.2fr] gap-4 mt-3 items-start">

<div>

<div class="text-purple-300 font-semibold mb-2">
Current Row
</div>

| Column Index | 0 | 1 |
|---|---|---|
| Column Name | Name | Level |
| Value | Arin | 1 |

<div class="mt-3 bg-slate-800/60 border border-slate-600 rounded-lg p-3 text-sm">

<div class="text-teal-300 font-semibold">
Column Index
</div>

Kolonneindekset starter ved 0 og følger kolonnernes rækkefølge i resultatsættet.

</div>

</div>

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-teal-300 font-semibold mb-1">
Indexer
</div>

```csharp
object name = reader[0];
object level = reader[1];
```

<div class="text-sm">

Returnerer kolonneværdierne som `object`.

</div>

<div v-click="1" class="mt-3">

<div class="text-teal-300 font-semibold mb-1">
Typed Getters
</div>

```csharp
string name = reader.GetString(0);
int level = reader.GetInt32(1);
```

<div class="text-sm">

Returnerer værdierne som specifikke C#-datatyper.

</div>

</div>

</div>

</div>

<div v-click="1" class="mt-3 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-2 text-sm">

Med typespecifikke metoder kan vi anvende værdierne direkte i programmet uden selv at skulle konvertere dem fra object.

</div>


---
layout: default
---

<div class="text-blue-300">

# Iteration gennem et resultatsæt

</div>

Ved at kombinere `Read()` med et while-loop kan vi aflæse og behandle alle rækker i resultatsættet.

<div class="grid grid-cols-[1.3fr_1fr] gap-4 mt-2 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-teal-300 font-semibold text-sm mb-1">
C# Application
</div>

```csharp
while (reader.Read())
{
    string name = reader.GetString(0);
    int level = reader.GetInt32(1);

    Console.WriteLine($"{name}: {level}");
}
```

</div>

<div>

<div class="text-purple-300 font-semibold text-sm mb-1">
Result Set
</div>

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

<div class="text-purple-300 font-semibold text-sm mt-2">
Console Output
</div>

<div class="bg-black/40 rounded-lg px-3 py-1 font-mono text-xs">

<div v-click="1">Arin: 1</div>
<div v-click="2">Bera: 2</div>
<div v-click="3">Cato: 3</div>

</div>

</div>

</div>

<div class="text-teal-300 font-semibold text-sm mt-2 mb-1">
Execution Trace
</div>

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

<div v-click="4" class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

Variablerne oprettes i hver iteration. Hvis værdierne skal bevares efter loopet, skal programmet selv gemme dem.

</div>



---
layout: default
---

<div class="text-blue-300">

# Samlet eksempel: Læsning fra databasen

</div>

<div class="grid grid-cols-2 gap-4 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-teal-300 font-semibold text-sm mb-1">
1. Establish Connection
</div>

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

</div>

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-teal-300 font-semibold text-sm mb-1">
2. Execute and Process
</div>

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

</div>

</div>

<div class="grid grid-cols-[1fr_2fr] gap-4 mt-2 items-start">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg px-3 py-2">

<div class="text-purple-300 font-semibold text-sm">
Console Output
</div>

<div class="font-mono text-xs leading-tight mt-1">

<div>Arin: 1</div>
<div>Bera: 2</div>
<div>Cato: 3</div>

</div>

</div>

<div class="bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-2 text-sm">

De to kodeblokke udgør tilsammen et komplet Program.cs. Using declarations sikrer automatisk frigivelse af reader, command og connection.

</div>

</div>
