---
theme: default
colorSchema: dark
aspectRatio: 16/9
layout: cover
transition: fade
selectable: true
---

<div class="flex flex-col justify-center h-full">

<div class="text-blue-300">

# Databaseprogrammering

</div>

<div class="text-teal-300 text-2xl mt-2">
ADO.NET – Del 2
</div>

<div class="text-slate-400 text-lg mt-4">
Relationer, Transactions og applikationsarkitektur
</div>

<div class="grid grid-cols-3 gap-3 mt-10 text-sm">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold mb-1">
Relational Data Mapping
</div>

- Relationer mellem objekter
- Komplekse datastrukturer

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold mb-1">
Transactions
</div>

- Sammenhængende operationer
- Datakonsistens

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold mb-1">
Application Architecture
</div>

- Repository Pattern
- Abstraktion og testbarhed

</div>

</div>

</div>

---
layout: default
---

<div class="text-blue-300">

# Fra databaseadgang til applikationsarkitektur

</div>

- Vi kan nu etablere en databaseforbindelse, udføre SQL-kommandoer og mappe data til objekter.
- I større applikationer skal databaseoperationerne også organiseres og koordineres.

<div class="grid grid-cols-2 gap-4 mt-3 items-start">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-blue-300 font-semibold mb-2">
Dag 1 – Database Access
</div>

- Connection Management
- SQL Commands og Execute-metoder
- Parameterized Queries
- CRUD Operations
- Data Mapping
- Persistence og Error Handling

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold mb-2">
Dag 2 – Application Architecture
</div>

- Mapping af relationelle data
- Koordinering af databaseoperationer
- Transactions og ACID
- Repository Pattern
- Interfaces og Dependency Injection
- Testability

</div>

</div>

<div class="mt-3 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-2 text-sm">

- Fokus flyttes fra udførelsen af individuelle databaseoperationer til deres anvendelse i en samlet applikation.

</div>

---
layout: default
---

<div class="text-blue-300">

# Databaseprogrammering i større applikationer

</div>

- En funktion i en applikation kan involvere flere tabeller og databaseoperationer.
- Applikationen skal håndtere både relationer mellem data og regler for, hvordan data må ændres.

<div class="grid grid-cols-2 gap-3 mt-2 text-sm">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-purple-300 font-semibold mb-1">
Character Management
</div>

- En Player kan have flere Characters.
- Applikationen skal kunne hente en spiller sammen med spillerens Characters.

<div class="flex items-center justify-center gap-2 mt-3 font-mono text-xs">

<div class="bg-purple-900/30 border border-purple-400/60 rounded p-2">
Player
</div>

<div class="text-teal-300">→</div>

<div class="grid gap-1">

<div class="bg-slate-700 rounded px-2 py-1">Character A</div>
<div class="bg-slate-700 rounded px-2 py-1">Character B</div>

</div>

</div>

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-purple-300 font-semibold mb-1">
Inventory Management
</div>

- En Character kan have flere forskellige ItemTypes.
- Applikationen skal også håndtere antallet af hver ItemType.

<div class="grid grid-cols-2 gap-px text-center text-xs mt-3">

<div class="bg-slate-700 p-1">Item</div>
<div class="bg-slate-700 p-1">Quantity</div>

<div class="bg-slate-800 p-1">Health Potion</div>
<div class="bg-slate-800 p-1">5</div>

<div class="bg-slate-800 p-1">Iron Sword</div>
<div class="bg-slate-800 p-1">1</div>

</div>

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-purple-300 font-semibold mb-1">
Quest Completion
</div>

- En Quest markeres som gennemført.
- Character modtager XP og Gold.
- Ændringerne skal gennemføres som én samlet operation.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-purple-300 font-semibold mb-1">
Application Structure
</div>

- Flere dele af applikationen har behov for databaseadgang.
- Databasekoden bør organiseres, så den kan genbruges og vedligeholdes.

</div>

</div>

---
layout: default
---

<div class="text-blue-300">

# Relational Data Mapping

</div>

- På dag 1 mappede vi individuelle rækker til objekter og resultatsæt til samlinger af objekter.
- Relationelle databaser indeholder også relationer mellem rækker i forskellige tabeller.
- Disse relationer kan repræsenteres gennem objektreferencer og samlinger i C#.

<div class="grid grid-cols-2 gap-4 mt-3 items-start">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-blue-300 font-semibold mb-2">
Relational Model
</div>

<div class="grid grid-cols-[1fr_auto_1fr] gap-2 items-center text-center text-sm">

<div class="border border-blue-400/60 rounded overflow-hidden">

<div class="bg-blue-900/40 text-blue-300 p-1 font-semibold">
Player
</div>

<div class="p-2 font-mono text-xs">
<div v-mark.underline.teal="1">PlayerID (PK)</div>
<div>Username</div>
<div>Email</div>
<div>CreatedDate</div>
</div>

</div>

<div class="text-teal-300 font-mono text-xs">
<div>1:N</div>
<div>⟷</div>
</div>

<div class="border border-blue-400/60 rounded overflow-hidden">

<div class="bg-blue-900/40 text-blue-300 p-1 font-semibold">
Character
</div>

<div class="p-2 font-mono text-xs">
<div>CharacterID (PK)</div>
<div v-mark.underline.teal="1">PlayerID (FK)</div>
<div>Name</div>
<div>Level</div>
<div>...</div>
</div>

</div>

</div>

<div v-click="1" class="text-sm mt-2">

- Relationen repræsenteres gennem en Primary Key og en Foreign Key.

</div>

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-purple-300 font-semibold mb-2">
Object Model
</div>

<div class="flex justify-center">

<div class="bg-purple-900/30 border border-purple-400/60 rounded p-2 text-center text-sm w-48">

<div class="text-purple-300 font-semibold">Player</div>

<div class="font-mono text-xs mt-1">
<div>PlayerID</div>
<div>Username</div>
<div v-mark.underline.teal="2">List&lt;Character&gt;</div>
</div>

</div>

</div>

<div v-click="2">

<div class="text-center text-teal-300 leading-none my-1">
↓
</div>

<div class="grid grid-cols-2 gap-2 text-center text-xs font-mono">

<div
    v-motion
    :initial="{ opacity: 0, y: -10 }"
    :click-2="{ opacity: 1, y: 0, transition: { duration: 300 } }"
    class="bg-purple-900/30 border border-purple-400/60 rounded p-2"
>
Character A
</div>

<div
    v-motion
    :initial="{ opacity: 0, y: -10 }"
    :click-2="{ opacity: 1, y: 0, transition: { delay: 200, duration: 300 } }"
    class="bg-purple-900/30 border border-purple-400/60 rounded p-2"
>
Character B
</div>

</div>

<div class="text-sm mt-2">

- Relationen repræsenteres gennem en samling af objektreferencer.

</div>

</div>

</div>

</div>

<div v-click="2" class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Relational Data Mapping omfatter både mapping af værdier og mapping af relationer mellem data.

</div>

---
layout: default
---

<div class="text-blue-300">

# Relationer i en Object Model

</div>

- I en relationel database repræsenteres relationer gennem Primary Keys og Foreign Keys.
- I en Object Model kan relationer repræsenteres gennem objektreferencer og samlinger.
- En samling af indbyrdes forbundne objekter kaldes en Object Graph.

<div class="grid grid-cols-2 gap-4 mt-2 items-start">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-blue-300 font-semibold mb-2">
Relational Data
</div>

<div class="text-xs font-semibold text-blue-300 mb-1">
Player
</div>

<div class="grid grid-cols-2 gap-px text-center text-sm">

<div class="bg-slate-700 p-1">PlayerID</div>
<div class="bg-slate-700 p-1">Username</div>

<div class="bg-slate-800 p-1">
<span v-mark.circle.teal="1">1</span>
</div>
<div class="bg-slate-800 p-1">Ember</div>

</div>

<div class="text-xs font-semibold text-blue-300 mt-3 mb-1">
Character
</div>

<div class="grid grid-cols-4 gap-px text-center text-xs">

<div class="bg-slate-700 p-1">CharacterID</div>
<div class="bg-slate-700 p-1">PlayerID</div>
<div class="bg-slate-700 p-1">Name</div>
<div class="bg-slate-700 p-1">Level</div>

<div class="bg-slate-800 p-1">1</div>
<div class="bg-slate-800 p-1">
<span v-mark.circle.teal="1">1</span>
</div>
<div class="bg-slate-800 p-1">Arin</div>
<div class="bg-slate-800 p-1">1</div>

<div class="bg-slate-800 p-1">2</div>
<div class="bg-slate-800 p-1">
<span v-mark.circle.teal="1">1</span>
</div>
<div class="bg-slate-800 p-1">Bera</div>
<div class="bg-slate-800 p-1">2</div>

</div>

<div v-click="1" class="text-sm mt-2">

- PlayerID forbinder de to Characters med den samme Player.

</div>

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-purple-300 font-semibold mb-2">
Object Graph
</div>

<div class="flex justify-center">

<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2 w-52 text-sm">

<div class="text-purple-300 font-semibold">
Player Instance
</div>

<div class="font-mono text-xs mt-1">
<div>PlayerID = 1</div>
<div>Username = "Ember"</div>
<div v-mark.underline.teal="2">Characters</div>
</div>

</div>

</div>

<div v-click="2">

<div class="flex justify-center">

<svg width="240" height="35" viewBox="0 0 240 35">
    <path d="M120 0 V12 H60 V35"
        stroke="#5eead4" stroke-width="2" fill="none"/>
    <path d="M120 12 H180 V35"
        stroke="#5eead4" stroke-width="2" fill="none"/>
</svg>

</div>

<div class="grid grid-cols-2 gap-2 text-xs">

<div
    v-motion
    :initial="{ opacity: 0, y: -8 }"
    :click-2="{ opacity: 1, y: 0, transition: { duration: 300 } }"
    class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2"
>

<div class="text-purple-300 font-semibold">Character</div>

<div class="font-mono mt-1">
<div>CharacterID = 1</div>
<div>Name = "Arin"</div>
<div>Level = 1</div>
</div>

</div>

<div
    v-motion
    :initial="{ opacity: 0, y: -8 }"
    :click-2="{ opacity: 1, y: 0, transition: { delay: 150, duration: 300 } }"
    class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2"
>

<div class="text-purple-300 font-semibold">Character</div>

<div class="font-mono mt-1">
<div>CharacterID = 2</div>
<div>Name = "Bera"</div>
<div>Level = 2</div>
</div>

</div>

</div>

</div>

</div>

</div>

<div v-click="2" class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- En Object Graph gør det muligt at navigere mellem relaterede objekter uden at udføre nye SQL-kommandoer, når objekterne er indlæst.

</div>


---
layout: default
---

<div class="text-blue-300">

# Repræsentation af en One-to-Many-relation

</div>

- En One-to-Many-relation kan repræsenteres med en samling af objekter på relationens One-side.
- Vi udvider vores eksisterende Player-klasse med en List af CharacterSummary-objekter.

<div class="grid grid-cols-[1.2fr_1fr] gap-3 mt-2 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-purple-300 font-semibold mb-1">
Player
</div>

````md magic-move
```csharp
public class Player
{
    public long PlayerID { get; set; }
    public string Username { get; set; } = "";
    public string Email { get; set; } = "";
    public string CreatedDate { get; set; } = "";
}
```
```csharp
public class Player
{
    public long PlayerID { get; set; }
    public string Username { get; set; } = "";
    public string Email { get; set; } = "";
    public string CreatedDate { get; set; } = "";

    public List<CharacterSummary> Characters
        { get; set; } = new();
}
```
````

<div class="text-purple-300 font-semibold mt-2 mb-1">
CharacterSummary
</div>

```csharp
public class CharacterSummary
{
    public long CharacterID { get; set; }
    public string Name { get; set; } = "";
    public int Level { get; set; }
}
```

</div>

<div class="min-w-0 text-sm">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold">
Scalar Properties
</div>

- PlayerID, Username, Email og CreatedDate repræsenterer individuelle værdier.

</div>

<div v-click="1" class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2 mt-2">

<div class="text-purple-300 font-semibold">
Navigation Property
</div>

- Characters repræsenterer relationen til spillerens Characters.
- Listen indeholder referencer til CharacterSummary-objekter.
- Listen initialiseres som en tom samling.

</div>

<div v-click="1" class="mt-2 bg-amber-900/20 border-l-4 border-amber-400 rounded-r-lg px-3 py-1 text-sm">

- Tilføjelsen af en Navigation Property medfører ikke automatisk indlæsning af data fra databasen.

</div>

</div>

</div>


---
layout: default
---

<div class="text-blue-300">

# Mapping gennem separate SQL Queries

</div>

- Først identificeres en Player gennem dens Primary Key.
- Derefter anvendes samme ID til at finde relaterede Characters gennem deres Foreign Key.

<div class="flex justify-center mt-1 mb-2">

<div class="bg-teal-900/20 border border-teal-400/60 rounded-lg px-4 py-1 font-mono text-sm">
@playerId = <span v-mark.circle.teal="1">1</span>
</div>

</div>

<div class="grid grid-cols-2 gap-3 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-teal-300 font-semibold mb-1">
1. Find Player (Primary Key)
</div>

```sql
SELECT PlayerID, Username, Email, CreatedDate
FROM Player
WHERE PlayerID = @playerId;
```

<div v-click="1">

<div class="grid grid-cols-2 gap-px text-center text-xs mt-2">

<div class="bg-slate-700 p-1">PlayerID (PK)</div>
<div class="bg-slate-700 p-1">Username</div>

<div class="bg-teal-900/30 text-teal-300 p-1">
<span v-mark.circle.teal="1">1</span>
</div>
<div class="bg-slate-800 p-1">Ember</div>

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mt-2 text-sm">

- Primary Key identificerer én Player.
- Rækken mappes til et Player-objekt.
- DataReader frigives.

</div>

</div>

</div>

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-teal-300 font-semibold mb-1">
2. Find Characters (Foreign Key)
</div>

```sql
SELECT CharacterID, PlayerID, Name, Level
FROM Character
WHERE PlayerID = @playerId;
```

<div v-click="2">

<div class="grid grid-cols-4 gap-px text-center text-xs mt-2">

<div class="bg-slate-700 p-1">CharacterID</div>
<div class="bg-slate-700 p-1">PlayerID (FK)</div>
<div class="bg-slate-700 p-1">Name</div>
<div class="bg-slate-700 p-1">Level</div>

<div class="bg-slate-800 p-1">1</div>
<div class="bg-teal-900/30 text-teal-300 p-1">
<span v-mark.circle.teal="2">1</span>
</div>
<div class="bg-slate-800 p-1">Arin</div>
<div class="bg-slate-800 p-1">1</div>

<div class="bg-slate-800 p-1">2</div>
<div class="bg-teal-900/30 text-teal-300 p-1">
<span v-mark.circle.teal="2">1</span>
</div>
<div class="bg-slate-800 p-1">Bera</div>
<div class="bg-slate-800 p-1">2</div>

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mt-2 text-sm">

- Foreign Key identificerer tilhørende Characters.
- Rækkerne mappes til Player.Characters.
- DataReader frigives.

</div>

</div>

</div>

</div>

<div v-click="2" class="mt- bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Samme PlayerID anvendes i begge Queries.
- Kommandoerne udføres sekventielt på samme Connection.

</div>

---
layout: default
---

<div class="text-blue-300">

# Implementering – Indlæsning af Player

</div>

- Første del af metoden indlæser Player gennem dens Primary Key.

<div class="grid grid-cols-[1.5fr_1fr] gap-3 mt-1 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|1-4|6-11|12-13|14-21}
Player? GetPlayerWithCharacters(long playerId)
{
    using var connection = new SqliteConnection(connectionString);
    connection.Open();
    Player player;
    using (var command = connection.CreateCommand())
    {
        command.CommandText = """
            SELECT * FROM Player WHERE PlayerID = @playerId
            """;
        command.Parameters.AddWithValue("@playerId", playerId);
        using var reader = command.ExecuteReader();
        if (!reader.Read()) return null;
        player = new Player
        {
            PlayerID = reader.GetInt64(reader.GetOrdinal("PlayerID")),
            Username = reader.GetString(reader.GetOrdinal("Username")),
            Email = reader.GetString(reader.GetOrdinal("Email")),
            CreatedDate = reader.GetString(reader.GetOrdinal("CreatedDate"))
        };
    }
```

</div>

<div class="min-w-0 text-sm">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div v-click="1">

<div class="text-teal-300 font-semibold">Connection</div>

- Forbindelsen åbnes én gang.

</div>

<div v-click="2">

<div class="text-teal-300 font-semibold">Query 1</div>

- PlayerID anvendes som Primary Key.

</div>

<div v-click="3">

<div class="text-teal-300 font-semibold">Result Set</div>

- Returnerer null, hvis Player ikke findes.

</div>

</div>

<div v-click="4" class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2 mt-1">

<div class="text-purple-300 font-semibold">Player Instance</div>

<div class="font-mono text-xs mt-1">
<div>PlayerID = <span v-mark.circle.teal="4">1</span></div>
<div>Username = "Ember"</div>
<div>Email = ...</div>
<div>CreatedDate = ...</div>
<div>Characters = []</div>
</div>

</div>

<div v-click="4" class="mt-1 bg-amber-900/20 border-l-4 border-amber-400 rounded-r-lg px-2 py-1 text-xs leading-tight">

- Command og DataReader frigives.
- Connection forbliver åben.

</div>

</div>

</div>


---
layout: default
---

<div class="text-blue-300">

# Implementering – Indlæsning af Characters

</div>

- Anden del anvender samme Connection og PlayerID til at indlæse de relaterede Characters.

<div class="grid grid-cols-[1.4fr_1fr] gap-3 mt-1 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|1-8|9-10|11-18|20-21}
    using (var command = connection.CreateCommand())
    {
        command.CommandText = """
            SELECT CharacterID, Name, Level
            FROM Character WHERE PlayerID = @playerId
            ORDER BY CharacterID;
            """;
        command.Parameters.AddWithValue("@playerId", player.PlayerID);
        using var reader = command.ExecuteReader();
        while (reader.Read())
        {
            player.Characters.Add(new CharacterSummary
            {
                CharacterID = reader.GetInt64(0),
                Name = reader.GetString(1),
                Level = reader.GetInt32(2)
            });
        }
    }
    return player;
}
```

</div>

<div class="min-w-0 text-sm">

<div v-click="1" class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold">Query 2 – Foreign Key</div>

<div class="font-mono text-xs mt-1">
<div>player.PlayerID = <span v-mark.circle.teal="1">1</span></div>
<div>@playerId = <span v-mark.circle.teal="1">1</span></div>
</div>

</div>

<div v-click="2" class="mt-1">

<div class="text-blue-300 font-semibold mb-1">Result Set</div>

<div class="grid grid-cols-3 gap-px text-center text-xs">

<div class="bg-slate-700 p-1">CharacterID</div>
<div class="bg-slate-700 p-1">Name</div>
<div class="bg-slate-700 p-1">Level</div>

<div class="bg-teal-900/30 text-teal-300 p-1">1</div>
<div class="bg-teal-900/30 text-teal-300 p-1">Arin</div>
<div class="bg-teal-900/30 text-teal-300 p-1">1</div>

<div class="bg-purple-900/30 text-purple-300 p-1">2</div>
<div class="bg-purple-900/30 text-purple-300 p-1">Bera</div>
<div class="bg-purple-900/30 text-purple-300 p-1">2</div>

</div>

</div>

<div v-click="3" class="text-center text-teal-300 leading-none my-1">
↓
</div>

<div v-click="3" class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2">

<div class="text-purple-300 font-semibold">
Player.Characters
</div>

<div class="grid grid-cols-2 gap-1 mt-1 font-mono text-xs">

<div
    v-motion
    :initial="{ opacity: 0, y: -8 }"
    :click-3="{ opacity: 1, y: 0, transition: { duration: 300 } }"
    class="bg-teal-900/30 text-teal-300 rounded p-1"
>
<div>CharacterID = 1</div>
<div>Name = "Arin"</div>
<div>Level = 1</div>
</div>

<div
    v-motion
    :initial="{ opacity: 0, y: -8 }"
    :click-3="{ opacity: 1, y: 0, transition: { delay: 350, duration: 300 } }"
    class="bg-purple-900/30 text-purple-300 rounded p-1"
>
<div>CharacterID = 2</div>
<div>Name = "Bera"</div>
<div>Level = 2</div>
</div>

</div>

</div>

<div v-click="4" class="mt-1 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-2 py-1 text-xs leading-tight">

- Player returneres med tilhørende Characters.
- Connection frigives automatisk.

</div>

</div>

</div>
---
layout: default
---

<div class="text-blue-300">

# Genopfriskning – SQL JOINs

</div>

- Et JOIN kombinerer rækker fra to tabeller på baggrund af en JOIN-betingelse.
- JOIN-typen bestemmer, hvordan rækker uden et match håndteres.

<div class="grid grid-cols-2 gap-2 mt-1 text-sm">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold">INNER JOIN</div>

<div class="grid grid-cols-[110px_1fr] gap-2 items-center">

<svg viewBox="0 0 160 95" width="110">
<defs><clipPath id="inner-join"><circle cx="105" cy="48" r="36"/></clipPath></defs>
<circle cx="55" cy="48" r="36" fill="#334155" fill-opacity="0.3"/>
<circle cx="105" cy="48" r="36" fill="#334155" fill-opacity="0.3"/>
<circle cx="55" cy="48" r="36" fill="#2dd4bf" fill-opacity="0.7" clip-path="url(#inner-join)"/>
<circle cx="55" cy="48" r="36" fill="none" stroke="#94a3b8" stroke-width="1.5"/>
<circle cx="105" cy="48" r="36" fill="none" stroke="#94a3b8" stroke-width="1.5"/>
<text x="35" y="52" fill="#e2e8f0" font-size="13" text-anchor="middle">A</text>
<text x="125" y="52" fill="#e2e8f0" font-size="13" text-anchor="middle">B</text>
</svg>

<div class="min-w-0 [&_.slidev-code]:text-[12px]">

```sql
SELECT * FROM A
INNER JOIN B
    ON A.ID = B.AID;
```

- Kun matchende rækker.

</div>

</div>

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold">LEFT JOIN</div>

<div class="grid grid-cols-[110px_1fr] gap-2 items-center">

<svg viewBox="0 0 160 95" width="110">
<circle cx="105" cy="48" r="36" fill="#334155" fill-opacity="0.3"/>
<circle cx="55" cy="48" r="36" fill="#2dd4bf" fill-opacity="0.7"/>
<circle cx="55" cy="48" r="36" fill="none" stroke="#94a3b8" stroke-width="1.5"/>
<circle cx="105" cy="48" r="36" fill="none" stroke="#94a3b8" stroke-width="1.5"/>
<text x="35" y="52" fill="#e2e8f0" font-size="13" text-anchor="middle">A</text>
<text x="125" y="52" fill="#e2e8f0" font-size="13" text-anchor="middle">B</text>
</svg>

<div class="min-w-0 [&_.slidev-code]:text-[12px]">

```sql
SELECT * FROM A
LEFT JOIN B
    ON A.ID = B.AID;
```

- Alle rækker fra A og matches fra B.

</div>

</div>

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold">RIGHT JOIN</div>

<div class="grid grid-cols-[110px_1fr] gap-2 items-center">

<svg viewBox="0 0 160 95" width="110">
<circle cx="55" cy="48" r="36" fill="#334155" fill-opacity="0.3"/>
<circle cx="105" cy="48" r="36" fill="#2dd4bf" fill-opacity="0.7"/>
<circle cx="55" cy="48" r="36" fill="none" stroke="#94a3b8" stroke-width="1.5"/>
<circle cx="105" cy="48" r="36" fill="none" stroke="#94a3b8" stroke-width="1.5"/>
<text x="35" y="52" fill="#e2e8f0" font-size="13" text-anchor="middle">A</text>
<text x="125" y="52" fill="#e2e8f0" font-size="13" text-anchor="middle">B</text>
</svg>

<div class="min-w-0 [&_.slidev-code]:text-[12px]">

```sql
SELECT * FROM A
RIGHT JOIN B
    ON A.ID = B.AID;
```

- Alle rækker fra B og matches fra A.

</div>

</div>

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold">FULL OUTER JOIN</div>

<div class="grid grid-cols-[110px_1fr] gap-2 items-center">

<svg viewBox="0 0 160 95" width="110">
<g opacity="0.7" fill="#2dd4bf"><circle cx="55" cy="48" r="36"/><circle cx="105" cy="48" r="36"/></g>
<circle cx="55" cy="48" r="36" fill="none" stroke="#94a3b8" stroke-width="1.5"/>
<circle cx="105" cy="48" r="36" fill="none" stroke="#94a3b8" stroke-width="1.5"/>
<text x="35" y="52" fill="#e2e8f0" font-size="13" text-anchor="middle">A</text>
<text x="125" y="52" fill="#e2e8f0" font-size="13" text-anchor="middle">B</text>
</svg>

<div class="min-w-0 [&_.slidev-code]:text-[12px]">

```sql
SELECT * FROM A
FULL OUTER JOIN B
    ON A.ID = B.AID;
```

- Alle rækker fra begge tabeller.

</div>

</div>

</div>

</div>

<div class="mt-1 bg-amber-900/20 border-l-4 border-amber-400 rounded-r-lg px-3 py-1 text-xs">

- Outer JOINs bevarer rækker uden et match og udfylder manglende værdier med NULL.
- Venn-diagrammerne illustrerer, hvilke rækker der bevares, ikke antallet af rækker i resultatet.

</div>

---
layout: default
---

<div class="text-blue-300">

# Indlæsning af relationer gennem JOIN

</div>

- Et JOIN kombinerer rækker fra forskellige tabeller i ét Result Set.

<div class="grid grid-cols-[0.9fr_1.1fr] gap-3 mt-1 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-teal-300 font-semibold mb-1">SQL Query</div>

```sql {all|6|3-5|1-2}
SELECT p.PlayerID, p.Username,
       c.CharacterID, c.Name, c.Level
FROM Player p
LEFT JOIN Character c
    ON p.PlayerID = c.PlayerID
WHERE p.PlayerID = @playerId;
```

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mt-2 text-sm">

<div class="font-mono text-teal-300 text-xs">@playerId = 1</div>

<div v-click="1">

- WHERE afgrænser resultatet til PlayerID = 1.

</div>

<div v-click="2">

- ON forbinder rækker med matchende Primary og Foreign Keys.

</div>

<div v-click="3">

- SELECT angiver kolonnerne i det samlede Result Set.

</div>

</div>

</div>

<div class="min-w-0">

<div class="grid grid-cols-[1fr_40px_1.6fr] items-start gap-1">

<div>

<div class="text-teal-300 font-semibold text-sm mb-1">Player</div>

<div class="grid grid-cols-2 gap-px text-center text-xs">

<div class="bg-slate-700 h-7 flex items-center justify-center">PlayerID</div>
<div class="bg-slate-700 h-7 flex items-center justify-center">Username</div>

<div class="bg-teal-900/30 h-7 flex items-center justify-center">
<span v-mark.circle.teal="1">1</span>
</div>
<div class="bg-teal-900/30 h-7 flex items-center justify-center">Ember</div>

<div class="bg-slate-800 h-7 flex items-center justify-center">2</div>
<div class="bg-slate-800 h-7 flex items-center justify-center">Frost</div>

</div>

</div>

<div v-click="2" class="pt-[50px]">

<svg viewBox="0 0 40 60" width="40" height="60"><path d="M0 10 H40 M12 10 V39 H40" stroke="#5eead4" stroke-width="2" fill="none"/><path d="M34 5 L40 10 L34 15 M34 34 L40 39 L34 44" stroke="#5eead4" stroke-width="2" fill="none"/></svg>

</div>

<div>

<div class="text-purple-300 font-semibold text-sm mb-1">Character</div>

<div class="grid grid-cols-4 gap-px text-center text-[11px]">

<div class="bg-slate-700 h-7 flex items-center justify-center">CharID</div>
<div class="bg-slate-700 h-7 flex items-center justify-center">PlayerID</div>
<div class="bg-slate-700 h-7 flex items-center justify-center">Name</div>
<div class="bg-slate-700 h-7 flex items-center justify-center">Level</div>

<div class="bg-purple-900/30 h-7 flex items-center justify-center">1</div>
<div class="bg-purple-900/30 h-7 flex items-center justify-center">
<span v-mark.circle.teal="2">1</span>
</div>
<div class="bg-purple-900/30 h-7 flex items-center justify-center">Arin</div>
<div class="bg-purple-900/30 h-7 flex items-center justify-center">1</div>

<div class="bg-purple-900/30 h-7 flex items-center justify-center">2</div>
<div class="bg-purple-900/30 h-7 flex items-center justify-center">
<span v-mark.circle.teal="2">1</span>
</div>
<div class="bg-purple-900/30 h-7 flex items-center justify-center">Bera</div>
<div class="bg-purple-900/30 h-7 flex items-center justify-center">2</div>

<div class="bg-slate-800 h-7 flex items-center justify-center">3</div>
<div class="bg-slate-800 h-7 flex items-center justify-center">2</div>
<div class="bg-slate-800 h-7 flex items-center justify-center">Cato</div>
<div class="bg-slate-800 h-7 flex items-center justify-center">3</div>

</div>

</div>

</div>

<div v-click="2" class="text-center font-mono text-teal-300 text-xs mt-1">
p.PlayerID = c.PlayerID
</div>

<div v-click="3">

<div class="text-center text-teal-300 text-xl leading-none my-2">↓</div>

<div class="text-teal-300 font-semibold text-sm mb-1">Result Set</div>

<div class="grid grid-cols-5 gap-px text-center text-xs">

<div class="bg-teal-900/50 text-teal-300 p-1">PlayerID</div>
<div class="bg-teal-900/50 text-teal-300 p-1">Username</div>
<div class="bg-purple-900/50 text-purple-300 p-1">CharID</div>
<div class="bg-purple-900/50 text-purple-300 p-1">Name</div>
<div class="bg-purple-900/50 text-purple-300 p-1">Level</div>

<div class="bg-teal-900/20 text-teal-300 p-1">1</div>
<div class="bg-teal-900/20 text-teal-300 p-1">Ember</div>
<div class="bg-purple-900/20 text-purple-300 p-1">1</div>
<div class="bg-purple-900/20 text-purple-300 p-1">Arin</div>
<div class="bg-purple-900/20 text-purple-300 p-1">1</div>

<div class="bg-teal-900/20 text-teal-300 p-1">1</div>
<div class="bg-teal-900/20 text-teal-300 p-1">Ember</div>
<div class="bg-purple-900/20 text-purple-300 p-1">2</div>
<div class="bg-purple-900/20 text-purple-300 p-1">Bera</div>
<div class="bg-purple-900/20 text-purple-300 p-1">2</div>

</div>

</div>

</div>

</div>

<div v-click="3" class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Hver matchende Character-række kombineres med Player-rækken.
- Player-data gentages derfor i resultatsættet.

</div>


---
layout: default
---

<div class="text-blue-300">

# Aflæsning af JOIN-resultatsæt i C#

</div>

- ADO.NET behandler et JOIN-resultatsæt på samme måde som andre SELECT-resultatsæt.

<div class="grid grid-cols-2 gap-3 mt-1 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|1-8|9-10|11-16}
using var command = connection.CreateCommand();
command.CommandText = """
    SELECT p.PlayerID, p.Username,
           c.CharacterID, c.Name, c.Level
    FROM Player p LEFT JOIN Character c
        ON p.PlayerID = c.PlayerID
    WHERE p.PlayerID = @playerId;
    """;
command.Parameters.AddWithValue("@playerId", 1);
using var reader = command.ExecuteReader();
while (reader.Read())
{
    long id = reader.GetInt64(0);
    string username = reader.GetString(1);
    // Aflæs også Character-kolonnerne
}
```

</div>

<div class="min-w-0 text-sm">

<div v-click="1" class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold">Command</div>

- JOIN udføres af databasen, ikke af C#-koden.

</div>

<div v-click="2" class="mt-2">

<div class="text-blue-300 font-semibold mb-1">Result Set</div>

<div class="grid grid-cols-5 gap-px text-center text-xs">

<div class="bg-teal-900/40 p-1">PlayerID</div>
<div class="bg-teal-900/40 p-1">Username</div>
<div class="bg-purple-900/40 p-1">CharID</div>
<div class="bg-purple-900/40 p-1">Name</div>
<div class="bg-purple-900/40 p-1">Level</div>

<div class="bg-slate-700 p-1">0</div>
<div class="bg-slate-700 p-1">1</div>
<div class="bg-slate-700 p-1">2</div>
<div class="bg-slate-700 p-1">3</div>
<div class="bg-slate-700 p-1">4</div>

<div class="bg-teal-900/20 text-teal-300 p-1">
<span v-mark.circle.teal="3">1</span>
</div>
<div class="bg-teal-900/20 text-teal-300 p-1">
<span v-mark.underline.teal="3">Ember</span>
</div>
<div class="bg-purple-900/20 text-purple-300 p-1">1</div>
<div class="bg-purple-900/20 text-purple-300 p-1">Arin</div>
<div class="bg-purple-900/20 text-purple-300 p-1">1</div>

<div class="bg-teal-900/20 text-teal-300 p-1">1</div>
<div class="bg-teal-900/20 text-teal-300 p-1">Ember</div>
<div class="bg-purple-900/20 text-purple-300 p-1">2</div>
<div class="bg-purple-900/20 text-purple-300 p-1">Bera</div>
<div class="bg-purple-900/20 text-purple-300 p-1">2</div>

</div>

<div class="text-xs text-slate-400 mt-1">

- Column Index følger rækkefølgen i SELECT.

</div>

</div>

<div v-click="3" class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- DataReader navigerer gennem rækkerne som normalt.
- Alle kolonner aflæses fra samme DataReader.

</div>

</div>

</div>

<div v-click="3" class="mt-1 bg-amber-900/20 border-l-4 border-amber-400 rounded-r-lg px-3 py-1 text-sm">

- Et JOIN returnerer ikke automatisk relaterede C#-objekter. Det returnerer et fladt Result Set.

</div>

---
layout: default
---

<div class="text-blue-300">

# Gentagne værdier og objektidentitet

</div>

- Ved en One-to-Many-relation gentages værdierne fra relationens One-side i resultatsættet.
- Gentagne rækker med samme PlayerID skal ikke nødvendigvis mappes til separate Player-objekter.

<div class="grid grid-cols-5 gap-px text-center text-sm mt-2">

<div class="bg-slate-700 p-1">PlayerID</div>
<div class="bg-slate-700 p-1">Username</div>
<div class="bg-slate-700 p-1">CharacterID</div>
<div class="bg-slate-700 p-1">Name</div>
<div class="bg-slate-700 p-1">Level</div>

<div class="bg-teal-900/30 text-teal-300 p-1">
<span v-mark.circle.teal="1">1</span>
</div>
<div class="bg-teal-900/30 text-teal-300 p-1">Ember</div>
<div class="bg-purple-900/30 text-purple-300 p-1">1</div>
<div class="bg-purple-900/30 text-purple-300 p-1">Arin</div>
<div class="bg-purple-900/30 text-purple-300 p-1">1</div>

<div class="bg-teal-900/30 text-teal-300 p-1">
<span v-mark.circle.teal="1">1</span>
</div>
<div class="bg-teal-900/30 text-teal-300 p-1">Ember</div>
<div class="bg-purple-900/30 text-purple-300 p-1">2</div>
<div class="bg-purple-900/30 text-purple-300 p-1">Bera</div>
<div class="bg-purple-900/30 text-purple-300 p-1">2</div>

</div>

<div class="grid grid-cols-2 gap-3 mt-2 items-start">

<div v-click="1" class="bg-red-900/20 border border-red-400/60 rounded-lg p-2">

<div class="text-red-300 font-semibold mb-1 text-sm">Naive Data Mapping</div>

<div class="grid grid-cols-2 gap-2 font-mono text-xs">

<div class="border border-teal-400/60 bg-teal-900/20 rounded p-2">
<div>PlayerID = 1</div>
<div>Username = Ember</div>
<div class="text-purple-300 mt-1">Characters:</div>
<div class="text-purple-300">- Arin</div>
</div>

<div class="border border-teal-400/60 bg-teal-900/20 rounded p-2">
<div>PlayerID = 1</div>
<div>Username = Ember</div>
<div class="text-purple-300 mt-1">Characters:</div>
<div class="text-purple-300">- Bera</div>
</div>

</div>

<div class="text-sm mt-1">

- To Player-objekter med samme databaseidentitet.

</div>

</div>

<div v-click="2" class="bg-teal-900/20 border border-teal-400/60 rounded-lg p-2">

<div class="text-teal-300 font-semibold mb-1 text-sm">Relational Data Mapping</div>

<div class="flex justify-center">

<div class="border border-teal-400/60 bg-teal-900/20 rounded p-2 font-mono text-xs w-52">
<div>PlayerID = 1</div>
<div>Username = Ember</div>
<div class="text-purple-300 mt-1">Characters:</div>
<div class="text-purple-300">- Arin</div>
<div class="text-purple-300">- Bera</div>
</div>

</div>

<div class="text-sm mt-1">

- Ét Player-objekt med begge Characters.

</div>

</div>

</div>

<div v-click="2" class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Antallet af rækker i et Result Set er ikke nødvendigvis lig med antallet af objekter, der skal oprettes.

</div>

---
layout: default
---

<div class="text-blue-300">

# Håndtering af manglende relationer

</div>

- En Player kan eksistere uden at have oprettet nogen Characters.
- Vi antager, at PlayerID = 6 identificerer en sådan Player.

<div class="grid grid-cols-2 gap-3 mt-1 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-teal-300 font-semibold mb-1">INNER JOIN</div>

```sql
SELECT p.PlayerID, p.Username,
       c.CharacterID, c.Name
FROM Player p
INNER JOIN Character c
    ON p.PlayerID = c.PlayerID
WHERE p.PlayerID = @playerId;
```

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mt-1 text-sm">

<div class="text-blue-300 font-semibold">Result Set</div>

<div class="text-center text-amber-300 font-mono text-xs py-1">
0 rows
</div>

- Player indgår ikke i resultatet, fordi der ikke findes et match.

</div>

</div>

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-teal-300 font-semibold mb-1">LEFT JOIN</div>

```sql
SELECT p.PlayerID, p.Username,
       c.CharacterID, c.Name
FROM Player p
LEFT JOIN Character c
    ON p.PlayerID = c.PlayerID
WHERE p.PlayerID = @playerId;
```

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mt-1 text-sm">

<div class="text-blue-300 font-semibold mb-1">Result Set</div>

<div class="grid grid-cols-4 gap-px text-center text-xs">

<div class="bg-slate-700 p-1">PlayerID</div>
<div class="bg-slate-700 p-1">Username</div>
<div class="bg-slate-700 p-1">CharacterID</div>
<div class="bg-slate-700 p-1">Name</div>

<div class="bg-slate-800 p-1">6</div>
<div class="bg-slate-800 p-1">Nova</div>
<div class="bg-amber-900/30 text-amber-300 p-1">
<span v-mark.circle.amber="1">NULL</span>
</div>
<div class="bg-amber-900/30 text-amber-300 p-1">
<span v-mark.circle.amber="1">NULL</span>
</div>

</div>

- Player indgår i resultatet uden en relateret Character.

</div>

</div>

</div>

<div v-click="1" class="mt-2 bg-amber-900/20 border-l-4 border-amber-400 rounded-r-lg px-3 py-1 text-sm">

- Et LEFT JOIN kan producere NULL-værdier, selvom kolonnerne er defineret som NOT NULL i den oprindelige tabel.
- Vi skal derfor kontrollere, om den relaterede række eksisterer, inden vi mapper den.

</div>

---
layout: default
---

<div class="text-blue-300">

# Implementering – JOIN og Connection

</div>

- Vi implementerer en alternativ udgave af GetPlayerWithCharacters, som anvender én SQL Query.

<div class="grid grid-cols-[1.4fr_1fr] gap-3 mt-1 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|1-5|6-12|13|17}
Player? GetPlayerWithJoin(long playerId)
{
    using var connection =
        new SqliteConnection(connectionString);
    connection.Open();
    using var command = connection.CreateCommand();
    command.CommandText = """
        SELECT p.PlayerID, p.Username, p.Email,
               p.CreatedDate, c.CharacterID,
               c.Name, c.Level
        FROM Player p LEFT JOIN Character c
            ON p.PlayerID = c.PlayerID
        WHERE p.PlayerID = @playerId
        ORDER BY c.CharacterID;
        """;
    command.Parameters.AddWithValue("@playerId", playerId);
    using var reader = command.ExecuteReader();
    Player? player = null;
```

</div>

<div class="min-w-0 text-sm">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div v-click="1">

<div class="text-teal-300 font-semibold">Connection</div>

- Forbindelsen åbnes én gang.

</div>

<div v-click="2">

<div class="text-teal-300 font-semibold">Query</div>

- Alle nødvendige Player- og Character-kolonner hentes.
- LEFT JOIN bevarer Players uden Characters.

</div>

<div v-click="3">

<div class="text-teal-300 font-semibold">Parameter Binding</div>

- PlayerID afgrænser resultatsættet til én Player.

</div>

</div>

<div v-click="4" class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2 mt-1">

<div class="text-purple-300 font-semibold">Result Set</div>

- Én DataReader indeholder alle de nødvendige data.
- Player-objektet oprettes først, når vi aflæser en række.

</div>

</div>

</div>

---
layout: default
---

<div class="text-blue-300">

# Implementering – Relational Data Mapping

</div>

- Player instantieres kun én gang, mens hver eksisterende Character tilføjes til samlingen.

<div class="grid grid-cols-[1.4fr_1fr] gap-3 mt-1 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|1-9|10-16|18-19}
    while (reader.Read())
    {
        player ??= new Player
        {
            PlayerID = reader.GetInt64(0),
            Username = reader.GetString(1),
            Email = reader.GetString(2),
            CreatedDate = reader.GetString(3)
        };
        if (!reader.IsDBNull(4))
            player.Characters.Add(new CharacterSummary
            {
                CharacterID = reader.GetInt64(4),
                Name = reader.GetString(5),
                Level = reader.GetInt32(6)
            });
    }
    return player;
}
```

</div>

<div class="min-w-0 text-sm">

<div v-click="1" class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold">
Null-coalescing Assignment
</div>

- `??=` opretter kun Player, hvis variablen stadig er null.

</div>

<div v-click="2" class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mt-1">

<div class="text-teal-300 font-semibold">
Character Mapping
</div>

- IsDBNull kontrollerer, om der findes en relateret Character.
- Hver eksisterende Character tilføjes til listen.

</div>

<div v-click="1" class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2 mt-1">

<div class="text-purple-300 font-semibold">Player Instance</div>

<div class="font-mono text-xs mt-1">
<div>PlayerID = 1</div>
<div>Username = Ember</div>
<div>Characters:</div>
</div>

<div class="grid grid-cols-2 gap-1 mt-1 font-mono text-xs">

<div v-motion :initial="{ opacity: 0, y: -8 }" :click-2="{ opacity: 1, y: 0, transition: { duration: 300 } }" class="bg-teal-900/30 text-teal-300 rounded p-1">
<div>Arin</div>
<div>Level = 1</div>
</div>

<div v-motion :initial="{ opacity: 0, y: -8 }" :click-2="{ opacity: 1, y: 0, transition: { delay: 350, duration: 300 } }" class="bg-purple-900/30 text-purple-300 rounded p-1">
<div>Bera</div>
<div>Level = 2</div>
</div>

</div>

</div>

<div v-click="3" class="mt-1 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-2 py-1 text-xs">

- Returnerer Player med dens Characters.
- Returnerer null, hvis Player ikke findes.

</div>

</div>

</div>

---
layout: default
---

<div class="text-blue-300">

# Separate Queries eller JOIN?

</div>

- Begge strategier kan anvendes til at opbygge den samme Object Graph.
- Forskellen ligger i kommunikationen med databasen og kompleksiteten af Data Mapping.

<div class="grid grid-cols-2 gap-3 mt-2 items-start">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 text-sm">

<div class="text-teal-300 font-semibold mb-2">Separate Queries</div>

<div class="flex items-center justify-center gap-2 font-mono text-xs mb-2">

<div class="bg-blue-900/30 border border-blue-400/60 rounded p-2">Player</div>

<div class="text-teal-300">+</div>

<div class="bg-blue-900/30 border border-blue-400/60 rounded p-2">Characters</div>

<div class="text-teal-300">→</div>

<div class="bg-purple-900/30 border border-purple-400/60 rounded p-2">Object Graph</div>

</div>

- To SQL Queries, hvis Player findes.
- To separate Result Sets.
- Player-data gentages ikke.
- Simpel mapping af hver entitet.
- Resultaterne kombineres i C#.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 text-sm">

<div class="text-teal-300 font-semibold mb-2">JOIN</div>

<div class="flex items-center justify-center gap-2 font-mono text-xs mb-2">

<div class="bg-blue-900/30 border border-blue-400/60 rounded p-2">Player JOIN Character</div>

<div class="text-teal-300">→</div>

<div class="bg-purple-900/30 border border-purple-400/60 rounded p-2">Object Graph</div>

</div>

- Én SQL Query.
- Ét samlet Result Set.
- Player-data kan gentages.
- Mere kompleks Relational Data Mapping.
- NULL-værdier skal håndteres ved LEFT JOIN.

</div>

</div>

<div class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Ved adgang til en databaseserver kan færre Queries reducere antallet af Network Round Trips.
- Store JOIN-resultatsæt kan til gengæld indeholde betydelige mængder gentagne data.
- Valget afhænger af datamængden, relationerne og applikationens behov.

</div>

---
layout: default
---

<div class="text-blue-300">

# Mapping af Many-to-Many-relationer

</div>

- En Many-to-Many-relation repræsenteres i en relationel database gennem en Junction Table.
- Junction Table forbinder entiteterne og kan samtidig indeholde attributter, der beskriver relationen.

<div class="grid grid-cols-[1fr_1.2fr_1fr] gap-3 mt-3 items-center">

<div class="bg-slate-800/60 border border-teal-400/60 rounded-lg p-3">

<div class="text-teal-300 font-semibold mb-2">Character</div>

<div class="font-mono text-sm">

- CharacterID (PK)
- PlayerID (FK)
- Name
- Level
- XP
- ...

</div>

</div>

<div class="bg-slate-800/60 border border-amber-400/60 rounded-lg p-3">

<div class="text-amber-300 font-semibold mb-2">CharacterItem</div>

<div class="font-mono text-sm">

- CharacterID (PK, FK)
- ItemID (PK, FK)
- <span v-mark.circle.amber="1">Quantity</span>

</div>

<div class="text-xs text-slate-400 mt-2">
Composite Primary Key
</div>

</div>

<div class="bg-slate-800/60 border border-purple-400/60 rounded-lg p-3">

<div class="text-purple-300 font-semibold mb-2">ItemType</div>

<div class="font-mono text-sm">

- ItemID (PK)
- Name
- Description
- Rarity
- SellPrice

</div>

</div>

</div>

<div class="grid grid-cols-2 gap-3 mt-1 text-center text-sm">

<div class="text-teal-300 font-mono">
Character (1) ───────── (N) CharacterItem
</div>

<div class="text-purple-300 font-mono">
CharacterItem (N) ───────── (1) ItemType
</div>

</div>

<div v-click="1" class="mt-3 bg-amber-900/20 border-l-4 border-amber-400 rounded-r-lg px-3 py-2 text-sm">

- Quantity beskriver, hvor mange eksemplarer af en bestemt ItemType en Character ejer.
- Quantity tilhører derfor relationen og ikke Character eller ItemType isoleret.

</div>

---
layout: default
---

<div class="text-blue-300">

# Relationer med egne attributter

</div>

- En Junction Table indeholder ikke nødvendigvis kun Foreign Keys.
- Attributter på relationen skal også repræsenteres i vores Object Model.

<div class="grid grid-cols-2 gap-4 mt-2 items-start">

<div>

<div class="text-amber-300 font-semibold text-sm mb-1">CharacterItem</div>

<div class="grid grid-cols-3 gap-px text-center text-sm">

<div class="bg-slate-700 p-1">CharacterID</div>
<div class="bg-slate-700 p-1">ItemID</div>
<div class="bg-slate-700 p-1">Quantity</div>

<div class="bg-teal-900/30 text-teal-300 p-1">1</div>
<div class="bg-purple-900/30 text-purple-300 p-1">10</div>
<div class="bg-amber-900/30 text-amber-300 p-1">
<span v-mark.circle.amber="1">5</span>
</div>

<div class="bg-teal-900/30 text-teal-300 p-1">2</div>
<div class="bg-purple-900/30 text-purple-300 p-1">10</div>
<div class="bg-amber-900/30 text-amber-300 p-1">
<span v-mark.circle.amber="1">2</span>
</div>

</div>

<div class="text-purple-300 font-semibold text-sm mt-3 mb-1">ItemType</div>

<div class="grid grid-cols-3 gap-px text-center text-sm">

<div class="bg-slate-700 p-1">ItemID</div>
<div class="bg-slate-700 p-1">Name</div>
<div class="bg-slate-700 p-1">SellPrice</div>

<div class="bg-purple-900/30 text-purple-300 p-1">10</div>
<div class="bg-purple-900/30 text-purple-300 p-1">Health Potion</div>
<div class="bg-purple-900/30 text-purple-300 p-1">25</div>

</div>

</div>

<div class="min-w-0">

<div v-click="1" class="bg-red-900/20 border border-red-400/60 rounded-lg p-3">

<div class="text-red-300 font-semibold mb-1 text-sm">Utilstrækkelig Object Model</div>

```csharp
List<ItemType> Inventory;
```

<div class="text-sm">

- Listen kan repræsentere, hvilke ItemTypes en Character ejer.
- Den repræsenterer ikke direkte Quantity for hver relation.

</div>

</div>

<div v-click="2" class="bg-teal-900/20 border border-teal-400/60 rounded-lg p-3 mt-2">

<div class="text-teal-300 font-semibold mb-1 text-sm">Object Model med relationsdata</div>

```csharp
List<InventoryEntry> Inventory;
```

<div class="text-sm">

- Hver InventoryEntry indeholder både ItemType og Quantity.

</div>

</div>

</div>

</div>

<div v-click="2" class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Den samme ItemType kan indgå i flere Characters' Inventory med forskellige Quantities.

</div>

---
layout: default
---

<div class="text-blue-300">

# Repræsentation af Inventory i C#

</div>

- Vi introducerer InventoryEntry som en klasse, der repræsenterer relationen mellem Character og ItemType.

<div class="grid grid-cols-2 gap-3 mt-1 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-teal-300 font-semibold mb-1">Character</div>

```csharp
public class Character
{
    public long CharacterID { get; set; }
    public string Name { get; set; } = "";

    public List<InventoryEntry> Inventory
        { get; set; } = new();
}
```

<div class="text-amber-300 font-semibold mt-2 mb-1">InventoryEntry</div>

```csharp
public class InventoryEntry
{
    public ItemType Item { get; set; } = new();
    public int Quantity { get; set; }
}
```

</div>

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-purple-300 font-semibold mb-1">ItemType</div>

```csharp
public class ItemType
{
    public long ItemID { get; set; }
    public string Name { get; set; } = "";
    public string Description { get; set; } = "";
    public string Rarity { get; set; } = "";
    public int SellPrice { get; set; }
}
```

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mt-2 text-sm">

<div class="text-teal-300 font-semibold">Navigation Properties</div>

- Character.Inventory giver adgang til relationerne.
- InventoryEntry.Item giver adgang til den relaterede ItemType.
- InventoryEntry.Quantity repræsenterer relationens attribut.

</div>

</div>

</div>

<div class="mt-1 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Character-klassen er forenklet, så vi kan fokusere på Inventory og relationerne.

</div>

---
layout: default
---

<div class="text-blue-300">

# Indlæsning gennem flere JOINs

</div>

- Vi kan kombinere flere JOINs for at indlæse data gennem en Junction Table.
- Her indlæses Inventory for en bestemt Character.

<div class="grid grid-cols-[1fr_1.1fr] gap-3 mt-1 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```sql {all|1-4|5-6|7-8|9}
SELECT i.ItemID, i.Name,
       i.Description, i.Rarity,
       i.SellPrice, ci.Quantity
FROM Character c
INNER JOIN CharacterItem ci
    ON c.CharacterID = ci.CharacterID
INNER JOIN ItemType i
    ON ci.ItemID = i.ItemID
WHERE c.CharacterID = @characterId;
```

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mt-2 text-sm">

<div v-click="1">

- SELECT angiver de ønskede ItemType- og relationsdata.

</div>

<div v-click="2">

- Første JOIN finder Characterens Inventory Entries.

</div>

<div v-click="3">

- Andet JOIN finder den ItemType, som hver Inventory Entry refererer til.

</div>

<div v-click="4">

- WHERE afgrænser resultatet til den ønskede Character.

</div>

</div>

</div>

<div class="min-w-0">

<div class="text-teal-300 font-semibold text-sm mb-1">Character</div>

<div class="grid grid-cols-2 gap-px text-center text-xs">

<div class="bg-slate-700 p-1">CharacterID</div>
<div class="bg-slate-700 p-1">Name</div>

<div class="bg-teal-900/30 text-teal-300 p-1">
<span v-mark.circle.teal="2">1</span>
</div>
<div class="bg-teal-900/30 text-teal-300 p-1">Arin</div>

</div>

<div class="h-5 text-center text-teal-300 leading-none">

<span v-click="2">↓</span>

</div>

<div class="text-amber-300 font-semibold text-sm mb-1">CharacterItem</div>

<div class="grid grid-cols-3 gap-px text-center text-xs">

<div class="bg-slate-700 p-1">CharacterID</div>
<div class="bg-slate-700 p-1">ItemID</div>
<div class="bg-slate-700 p-1">Quantity</div>

<div class="bg-teal-900/30 text-teal-300 p-1">
<span v-mark.circle.teal="2">1</span>
</div>
<div class="bg-purple-900/30 text-purple-300 p-1">
<span v-mark.circle.purple="3">10</span>
</div>
<div class="bg-amber-900/30 text-amber-300 p-1">5</div>

<div class="bg-teal-900/30 text-teal-300 p-1">
<span v-mark.circle.teal="2">1</span>
</div>
<div class="bg-purple-900/30 text-purple-300 p-1">
<span v-mark.circle.purple="3">20</span>
</div>
<div class="bg-amber-900/30 text-amber-300 p-1">1</div>

</div>

<div class="h-5 text-center text-purple-300 leading-none">

<span v-click="3">↓</span>

</div>

<div class="text-purple-300 font-semibold text-sm mb-1">ItemType</div>

<div class="grid grid-cols-3 gap-px text-center text-xs">

<div class="bg-slate-700 p-1">ItemID</div>
<div class="bg-slate-700 p-1">Name</div>
<div class="bg-slate-700 p-1">SellPrice</div>

<div class="bg-purple-900/30 text-purple-300 p-1">
<span v-mark.circle.purple="3">10</span>
</div>
<div class="bg-purple-900/30 text-purple-300 p-1">Health Potion</div>
<div class="bg-purple-900/30 text-purple-300 p-1">25</div>

<div class="bg-purple-900/30 text-purple-300 p-1">
<span v-mark.circle.purple="3">20</span>
</div>
<div class="bg-purple-900/30 text-purple-300 p-1">Iron Sword</div>
<div class="bg-purple-900/30 text-purple-300 p-1">100</div>

</div>

<div v-click="4" class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-2 py-1 text-xs">

- Result Set indeholder én række for hver matchende Inventory Entry.

</div>

</div>

</div>

---
layout: default
---

<div class="text-blue-300">

# Implementering – Indlæsning af Inventory

</div>

- Hver række i resultatsættet mappes til en InventoryEntry med en relateret ItemType.

<div class="grid grid-cols-[1.4fr_1fr] gap-3 mt-1 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|1-3|4-13|14-16|18}
var inventory = new List<InventoryEntry>();
while (reader.Read())
{
    var entry = new InventoryEntry
    {
        Item = new ItemType
        {
            ItemID = reader.GetInt64(0),
            Name = reader.GetString(1),
            Description = reader.GetString(2),
            Rarity = reader.GetString(3),
            SellPrice = reader.GetInt32(4)
        },
        Quantity = reader.GetInt32(5)
    };
    inventory.Add(entry);
}
character.Inventory = inventory;
```

</div>

<div class="min-w-0 text-sm">

<div v-click="1" class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold">Inventory Collection</div>

- DataReader gennemløber resultatsættet.

</div>

<div v-click="2" class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2 mt-1">

<div class="text-purple-300 font-semibold">ItemType Instance</div>

<div class="font-mono text-xs mt-1">

<div>ItemID = 10</div>
<div>Name = Health Potion</div>
<div>SellPrice = 25</div>
<div>...</div>

</div>

</div>

<div v-click="3" class="bg-amber-900/20 border border-amber-400/60 rounded-lg p-2 mt-1">

<div class="text-amber-300 font-semibold">InventoryEntry Instance</div>

<div class="font-mono text-xs mt-1">

<div>Item → Health Potion</div>
<div>Quantity = 5</div>

</div>

</div>

<div v-click="4" class="mt-1 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-2 py-1 text-xs">

- Den færdige samling tilknyttes Character-objektet.

</div>

</div>

</div>

<div class="text-xs text-slate-400 mt-1">

- Eksemplet forudsætter en eksisterende Character og en DataReader fra den foregående SQL Query.

</div>

---
layout: default
---

<div class="text-blue-300">

# Anvendelse af det mappede Inventory

</div>

- Når relationerne er indlæst, kan vi navigere gennem Object Graph uden yderligere SQL Queries.
- Vi kan eksempelvis beregne den samlede salgsværdi af en Characters Inventory.

<div class="grid grid-cols-[1fr_1fr] gap-3 mt-2 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|3-7|10}
int totalValue = 0;

foreach (var entry in character.Inventory)
{
    int value =
        entry.Quantity * entry.Item.SellPrice;
    totalValue += value;
}

Console.WriteLine(totalValue);
```

<div v-click="4" class="bg-slate-900 border border-slate-600 rounded-lg p-2 mt-2">

<div class="text-xs text-slate-400 mb-1">Console Output</div>

<div class="font-mono text-green-300 text-lg">
225
</div>

</div>

</div>

<div class="min-w-0">

<div class="bg-teal-900/20 border border-teal-400/60 rounded-lg p-2">

<div class="text-teal-300 font-semibold text-sm">Character – Arin</div>

<div class="font-mono text-xs mt-1">Inventory</div>

<div class="grid grid-cols-2 gap-2 mt-1">

<div class="bg-amber-900/20 border border-amber-400/60 rounded p-2 font-mono text-xs">

<div class="text-amber-300">InventoryEntry</div>
<div class="mt-1">Quantity = <span v-mark.circle.amber="2">5</span></div>

<div class="bg-purple-900/30 border border-purple-400/40 rounded p-1 mt-2">

<div class="text-purple-300">ItemType</div>
<div>Health Potion</div>
<div>SellPrice = <span v-mark.circle.purple="2">25</span></div>

</div>

</div>

<div class="bg-amber-900/20 border border-amber-400/60 rounded p-2 font-mono text-xs">

<div class="text-amber-300">InventoryEntry</div>
<div class="mt-1">Quantity = <span v-mark.circle.amber="2">1</span></div>

<div class="bg-purple-900/30 border border-purple-400/40 rounded p-1 mt-2">

<div class="text-purple-300">ItemType</div>
<div>Iron Sword</div>
<div>SellPrice = <span v-mark.circle.purple="2">100</span></div>

</div>

</div>

</div>

</div>

<div v-click="3" class="grid grid-cols-2 gap-2 mt-2 text-center font-mono text-sm">

<div class="bg-slate-800/60 border border-slate-600 rounded p-2">

<span class="text-amber-300">5</span> × <span class="text-purple-300">25</span> = 125

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded p-2">

<span class="text-amber-300">1</span> × <span class="text-purple-300">100</span> = 100

</div>

</div>

<div v-click="4" class="bg-teal-900/20 border border-teal-400/60 rounded p-2 mt-2 text-center font-mono text-sm">

125 + 100 = <span class="text-green-300 font-semibold">225</span>

</div>

</div>

</div>

<div class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Beregningen udføres på objekterne i hukommelsen og kræver ikke yderligere databaseadgang.

</div>

---
layout: default
---

<div class="text-blue-300">

# Ændring af relationer i hukommelsen

</div>

- Ændringer af relationer i vores Object Model opdaterer ikke automatisk databasen.
- Dette gælder også attributter, der tilhører en relation.

<div class="grid grid-cols-2 gap-4 mt-2 items-start">

<div class="min-w-0">

<div class="text-teal-300 font-semibold mb-1">Object Model</div>

```csharp {all|3-6}
foreach (var entry in character.Inventory)
{
    if (entry.Item.ItemID == 10)
    {
        entry.Quantity += 2;
        break;
    }
}
```

<div class="bg-amber-900/20 border border-amber-400/60 rounded-lg p-3 mt-2 font-mono text-sm">

<div class="text-amber-300 font-semibold mb-1">InventoryEntry</div>

<div>ItemID = 10</div>
<div>Item = Health Potion</div>

<div class="flex items-center gap-2">

<div>Quantity =</div>
<div>5</div>
<div v-click="2" class="text-teal-300">→</div>
<div v-click="2" class="text-green-300 font-semibold">7</div>

</div>

</div>

</div>

<div>

<div class="text-purple-300 font-semibold mb-1">Database</div>

<div class="text-sm text-slate-400 mb-2">CharacterItem</div>

<div class="grid grid-cols-3 gap-px text-center text-sm">

<div class="bg-slate-700 p-2">CharacterID</div>
<div class="bg-slate-700 p-2">ItemID</div>
<div class="bg-slate-700 p-2">Quantity</div>

<div class="bg-teal-900/30 text-teal-300 p-2">1</div>
<div class="bg-purple-900/30 text-purple-300 p-2">10</div>
<div class="bg-amber-900/30 text-amber-300 p-2">5</div>

</div>

<div v-click="2" class="mt-2 bg-amber-900/20 border-l-4 border-amber-400 rounded-r-lg px-3 py-2 text-sm">

- Quantity er fortsat 5 i databasen.
- Ændringen eksisterer kun i applikationens hukommelse.

</div>

</div>

</div>

<div v-click="2" class="mt-3 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Persistence kræver fortsat en eksplicit databaseoperation, når vi anvender ADO.NET.

</div>

---
layout: default
---

<div class="text-blue-300">

# Ændring af relationer i databasen

</div>

- Når en relation ændres, skal den relevante række i Junction Table oprettes, opdateres eller slettes.

<div class="grid grid-cols-3 gap-2 mt-2 items-start">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 min-w-0 [&_.slidev-code]:text-[12px]">

<div class="text-green-300 font-semibold mb-1">INSERT</div>

```sql
INSERT INTO CharacterItem
    (CharacterID, ItemID,
     Quantity)
VALUES
    (@characterId, @itemId,
     @quantity);
```

<div class="text-sm">

- Opretter en relation mellem Character og ItemType.
- Anvendes, når en ny ItemType tilføjes til Inventory.

</div>

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 min-w-0 [&_.slidev-code]:text-[12px]">

<div class="text-amber-300 font-semibold mb-1">UPDATE</div>

```sql
UPDATE CharacterItem
SET Quantity = @quantity
WHERE CharacterID =
    @characterId
AND ItemID = @itemId;
```

<div class="text-sm">

- Ændrer Quantity for en eksisterende relation.
- Begge dele af den sammensatte Primary Key anvendes.

</div>

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 min-w-0 [&_.slidev-code]:text-[12px]">

<div class="text-red-300 font-semibold mb-1">DELETE</div>

```sql
DELETE FROM CharacterItem
WHERE CharacterID =
    @characterId
AND ItemID = @itemId;
```

<div class="text-sm">

- Fjerner relationen fra Inventory.
- Sletter ikke Character eller ItemType.

</div>

</div>

</div>

<div class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-2 text-sm">

- Operationerne udføres gennem ExecuteNonQuery og Parameterized Queries.
- Ændring af en relation er ikke nødvendigvis det samme som ændring af de entiteter, relationen forbinder.

</div>

---
layout: default
---

<div class="text-blue-300">

# Object-Relational Impedance Mismatch

</div>

- Relationelle databaser og objektorienterede programmeringssprog repræsenterer data på forskellige måder.
- Forskellene betegnes samlet som Object-Relational Impedance Mismatch.

<div class="grid grid-cols-2 gap-3 mt-2 items-start">

<div class="bg-slate-800/60 border border-blue-400/60 rounded-lg p-3">

<div class="text-blue-300 font-semibold mb-2">Relational Model</div>

<div class="flex justify-center items-center gap-1 font-mono text-xs mb-3">

<div class="bg-blue-900/30 border border-blue-400/60 rounded p-2">Character</div>
<div class="text-blue-300">↔</div>
<div class="bg-amber-900/30 border border-amber-400/60 rounded p-2">CharacterItem</div>
<div class="text-blue-300">↔</div>
<div class="bg-purple-900/30 border border-purple-400/60 rounded p-2">ItemType</div>

</div>

<div class="text-sm">

- Data repræsenteres gennem tabeller og rækker.
- Identitet repræsenteres gennem Primary Keys.
- Relationer repræsenteres gennem Foreign Keys.
- Relaterede data kombineres gennem JOINs.

</div>

</div>

<div class="bg-slate-800/60 border border-teal-400/60 rounded-lg p-3">

<div class="text-teal-300 font-semibold mb-2">Object Model</div>

<div class="flex justify-center items-center gap-1 font-mono text-xs mb-3">

<div class="bg-teal-900/30 border border-teal-400/60 rounded p-2">Character</div>
<div class="text-teal-300">→</div>
<div class="bg-amber-900/30 border border-amber-400/60 rounded p-2">InventoryEntry</div>
<div class="text-teal-300">→</div>
<div class="bg-purple-900/30 border border-purple-400/60 rounded p-2">ItemType</div>

</div>

<div class="text-sm">

- Data repræsenteres gennem objekter.
- Objekter har identitet i hukommelsen.
- Relationer repræsenteres gennem referencer og samlinger.
- Relaterede data tilgås gennem Navigation Properties.

</div>

</div>

</div>

<div class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-2 text-sm">

- Data Mapping håndterer overgangen mellem de to modeller.
- Med ADO.NET er vi selv ansvarlige for mapping, relationer og Persistence.
- Object-Relational Mappers (ORMs) kan automatisere dele af dette arbejde.

</div>
---
layout: default
---

<div class="text-blue-300">

# Transactions

</div>

- En databaseoperation kan bestå af flere SQL Commands, der tilsammen udfører én logisk handling.
- Nogle handlinger kræver, at alle ændringer gennemføres samlet.

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3 mt-2">

<div class="text-teal-300 font-semibold mb-2">RealmQuest – Salg af en Health Potion</div>

<div class="grid grid-cols-3 gap-3 items-center">

<div class="bg-amber-900/20 border border-amber-400/60 rounded-lg p-3">

<div class="text-amber-300 font-semibold text-sm">Inventory</div>

<div class="font-mono text-sm mt-2">
<div>Health Potion</div>
<div>Quantity = 5</div>
<div>SellPrice = 25</div>
</div>

</div>

<div class="text-center">

<div class="text-teal-300 font-semibold">Sell Item</div>
<div class="text-teal-300 text-3xl">→</div>

</div>

<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-3">

<div class="text-purple-300 font-semibold text-sm">Character</div>

<div class="font-mono text-sm mt-2">
<div>Name = Arin</div>
<div>Gold = 100</div>
</div>

</div>

</div>

</div>

<div class="grid grid-cols-2 gap-3 mt-2">

<div v-click="1" class="bg-amber-900/20 border border-amber-400/60 rounded-lg p-2 text-sm">

<div class="text-amber-300 font-semibold">Databaseoperation 1</div>

- Reducer Quantity i CharacterItem.

<div class="font-mono text-center mt-1">
Quantity: 5 → <span class="text-green-300">4</span>
</div>

</div>

<div v-click="2" class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2 text-sm">

<div class="text-purple-300 font-semibold">Databaseoperation 2</div>

- Forøg Gold i Character.

<div class="font-mono text-center mt-1">
Gold: 100 → <span class="text-green-300">125</span>
</div>

</div>

</div>

<div v-click="2" class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Salget er én logisk handling, selvom det kræver flere SQL Commands.

</div>

---
layout: default
---

<div class="text-blue-300">

# Problemet med uafhængige databaseoperationer

</div>

- Uden en eksplicit Transaction gennemføres selvstændige SQL Statements normalt i hver deres implicitte Transaction.
- En fejl i en efterfølgende operation annullerer ikke automatisk tidligere gennemførte ændringer.

<div class="grid grid-cols-3 gap-3 mt-3 items-start">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-blue-300 font-semibold text-sm">Initial State</div>

<div class="font-mono text-sm mt-2">
<div>Quantity = 5</div>
<div>Gold = 100</div>
</div>

</div>

<div v-click="1" class="bg-slate-800/60 border border-green-400/60 rounded-lg p-3">

<div class="text-green-300 font-semibold text-sm">UPDATE CharacterItem</div>

<div class="font-mono text-sm mt-2">
<div>Quantity = <span v-mark.circle.green="1">4</span></div>
<div>Gold = 100</div>
</div>

<div class="text-green-300 text-sm mt-2">Operation succeeded</div>

</div>

<div v-click="2" class="bg-red-900/20 border border-red-400/60 rounded-lg p-3">

<div class="text-red-300 font-semibold text-sm">UPDATE Character</div>

<div class="font-mono text-sm mt-2">
<div>Quantity = 4</div>
<div>Gold = <span v-mark.circle.red="2">100</span></div>
</div>

<div class="text-red-300 text-sm mt-2">Operation failed</div>

</div>

</div>

<div v-click="2" class="mt-3 bg-red-900/20 border-l-4 border-red-400 rounded-r-lg px-3 py-2">

<div class="text-red-300 font-semibold text-sm">Inconsistent Application State</div>

- Character har mistet en Health Potion, men har ikke modtaget betalingen.
- Databasen kan stadig overholde alle sine Constraints, selvom applikationens forretningsregler er brudt.

</div>

<div v-click="2" class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Vi har brug for at behandle de to ændringer som én samlet databaseoperation.

</div>

---
layout: default
---

<div class="text-blue-300">

# Commit og Rollback

</div>

- En Transaction grupperer flere databaseoperationer i én logisk enhed.
- Ændringerne kan enten gennemføres samlet med Commit eller annulleres med Rollback.

<div class="flex items-center justify-center gap-2 mt-3 font-mono text-sm">

<div class="bg-blue-900/30 border border-blue-400/60 rounded-lg p-3">
BEGIN
</div>

<div class="text-blue-300">→</div>

<div class="bg-amber-900/20 border border-amber-400/60 rounded-lg p-3">
UPDATE Inventory
</div>

<div class="text-blue-300">→</div>

<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-3">
UPDATE Gold
</div>

</div>

<div class="grid grid-cols-2 gap-4 mt-4 items-start">

<div v-click="1" class="bg-green-900/20 border border-green-400/60 rounded-lg p-3">

<div class="text-green-300 font-semibold mb-2">COMMIT</div>

- Alle operationer gennemføres.
- Ændringerne bevares i databasen.

<div class="font-mono text-sm mt-2">
<div>Quantity = <span class="text-green-300">4</span></div>
<div>Gold = <span class="text-green-300">125</span></div>
</div>

</div>

<div v-click="2" class="bg-red-900/20 border border-red-400/60 rounded-lg p-3">

<div class="text-red-300 font-semibold mb-2">ROLLBACK</div>

- Transactionens ændringer annulleres.
- Databasen bevarer tilstanden fra før Transactionen.

<div class="font-mono text-sm mt-2">
<div>Quantity = <span class="text-amber-300">5</span></div>
<div>Gold = <span class="text-amber-300">100</span></div>
</div>

</div>

</div>

<div v-click="2" class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Enten gennemføres hele salget, eller også gennemføres ingen af salgets ændringer.

</div>

---
layout: default
---

<div class="text-blue-300">

# ACID

</div>

- ACID beskriver fire centrale egenskaber ved Transactions, som bidrager til pålidelig håndtering af data.

<div class="grid grid-cols-2 gap-2 mt-1 text-sm">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold text-lg mb-1">
A – Atomicity
</div>

- En Transaction gennemføres som én samlet enhed.
- Enten gennemføres alle ændringer, eller også gennemføres ingen.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold text-lg mb-1">
C – Consistency
</div>

- En korrekt Transaction bringer databasen fra én gyldig tilstand til en anden.
- Databasens integritetsregler skal overholdes.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold text-lg mb-1">
I – Isolation
</div>

- Samtidige Transactions isoleres fra hinanden.
- Graden af isolation afhænger af databasens Isolation Level.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold text-lg mb-1">
D – Durability
</div>

- Gennemførte Transactions bevares, selvom applikationen eller systemet efterfølgende fejler.

</div>

</div>

<div class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg p-2">

<div class="text-teal-300 font-semibold text-sm mb-1">ACID – Centrale huskeregler</div>

<div class="grid grid-cols-4 gap-2 text-center text-xs">

<div>
<div class="text-teal-300 font-semibold">Atomicity</div>
<div>All or Nothing</div>
</div>

<div>
<div class="text-teal-300 font-semibold">Consistency</div>
<div>Valid State</div>
</div>

<div>
<div class="text-teal-300 font-semibold">Isolation</div>
<div>Concurrent Transactions</div>
</div>

<div>
<div class="text-teal-300 font-semibold">Durability</div>
<div>Persistent Changes</div>
</div>

</div>

</div>



---
layout: default
---

<div class="text-blue-300">

# Atomicity og Consistency

</div>

<div class="grid grid-cols-2 gap-3 mt-2 items-start">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold mb-2">Atomicity</div>

<div class="font-mono text-sm">

<div class="bg-blue-900/30 border border-blue-400/60 rounded p-2 text-center">
BEGIN
</div>

<div class="text-center text-blue-300">↓</div>

<div class="bg-green-900/20 border border-green-400/60 rounded p-2">
UPDATE Quantity → Success
</div>

<div class="text-center text-blue-300">↓</div>

<div class="bg-red-900/20 border border-red-400/60 rounded p-2">
UPDATE Gold → Failure
</div>

<div class="text-center text-red-300">↓</div>

<div class="bg-red-900/20 border border-red-400/60 rounded p-2 text-center">
ROLLBACK
</div>

</div>

<div class="text-sm mt-2">

- Den første ændring annulleres, fordi den samlede handling ikke kan gennemføres.

</div>

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold mb-2">Consistency</div>

<div class="bg-blue-900/20 border border-blue-400/60 rounded p-2 text-sm">

<div class="text-blue-300 font-semibold">Database Constraints</div>

- Primary Keys skal være unikke.
- Foreign Keys skal referere til gyldige rækker, når Foreign Key Enforcement er aktiveret.
- CHECK Constraints skal overholdes.

</div>

<div class="bg-purple-900/20 border border-purple-400/60 rounded p-2 mt-2 text-sm">

<div class="text-purple-300 font-semibold">Business Rules</div>

- Character skal eje den ItemType, der sælges.
- Quantity må ikke blive negativ.
- Betalingen skal svare til varens salgsværdi.

</div>

</div>

</div>

<div class="mt-2 bg-amber-900/20 border-l-4 border-amber-400 rounded-r-lg px-3 py-1 text-sm">

- En Transaction garanterer ikke, at vores forretningslogik er korrekt.
- Applikationen skal stadig validere handlingen og udføre de korrekte ændringer.

</div>
---
layout: default
---

<div class="text-blue-300">

# Isolation og Durability

</div>

<div class="grid grid-cols-2 gap-3 mt-2 items-start">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold mb-2">Isolation</div>

<div class="grid grid-cols-2 gap-2 text-center text-sm">

<div class="bg-blue-900/30 border border-blue-400/60 rounded p-2">
Application A
</div>

<div class="bg-purple-900/30 border border-purple-400/60 rounded p-2">
Application B
</div>

</div>

<div class="grid grid-cols-2 gap-2 text-center text-blue-300">
<div>↓</div>
<div>↓</div>
</div>

<div class="bg-slate-700 border border-slate-500 rounded p-2 text-center font-mono text-sm">
Shared Database
</div>

<div class="text-sm mt-2">

- Application A udfører en Transaction.
- Application B forsøger samtidigt at læse eller ændre data.
- Databasen koordinerer adgangen, så uafsluttede ændringer normalt ikke er synlige for andre Transactions.

</div>

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold mb-2">Durability</div>

<div class="font-mono text-sm text-center">

<div class="bg-green-900/20 border border-green-400/60 rounded p-2">
COMMIT
</div>

<div class="text-green-300">↓</div>

<div class="bg-slate-700 border border-slate-500 rounded p-2">
Persistent Storage
</div>

<div class="text-green-300">↓</div>

<div class="bg-blue-900/20 border border-blue-400/60 rounded p-2">
Application Restart
</div>

</div>

<div class="text-sm mt-2">

- Applikationen kan lukkes efter Commit.
- De gennemførte ændringer er stadig tilgængelige, når applikationen startes igen.

</div>

</div>

</div>

<div class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- DBMS håndterer blandt andet Locks, Isolation og Recovery.
- De præcise garantier afhænger af databasens konfiguration og Transaction Isolation Level.

</div>

---
layout: default
---

<div class="text-blue-300">

# Transactions i SQL

</div>

- Transactions er en egenskab ved DBMS og kan styres direkte gennem SQL.
- Vi behøver derfor ikke ADO.NET for at oprette og afslutte en Transaction.

<div class="grid grid-cols-[1.2fr_1fr] gap-3 mt-2 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```sql {all|1|3-9|11}
BEGIN TRANSACTION;

UPDATE CharacterItem
SET Quantity = Quantity - 1
WHERE CharacterID = 1 AND ItemID = 10;

UPDATE Character
SET Gold = Gold + 25
WHERE CharacterID = 1;

COMMIT;
```

</div>

<div class="min-w-0 text-sm">

<div v-click="1" class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2">

<div class="text-blue-300 font-semibold">BEGIN TRANSACTION</div>

- Starter en eksplicit Transaction.

</div>

<div v-click="2" class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mt-1">

<div class="text-teal-300 font-semibold">SQL Statements</div>

- Begge UPDATE Statements udføres inden for samme Transaction.

</div>

<div v-click="3" class="bg-green-900/20 border border-green-400/60 rounded-lg p-2 mt-1">

<div class="text-green-300 font-semibold">COMMIT</div>

- Gennemfører Transactionens ændringer.

</div>

</div>

</div>

<div class="grid grid-cols-[1fr_2fr] gap-3 mt-2 items-center">

<div class="min-w-0">

```sql
ROLLBACK;
```

</div>

<div class="bg-red-900/20 border-l-4 border-red-400 rounded-r-lg px-3 py-1 text-sm">

- ROLLBACK kan anvendes i stedet for COMMIT til at annullere en aktiv Transaction.

</div>

</div>
---
layout: default
---

<div class="text-blue-300">

# Begrænsninger ved samlet SQL-udførelse

</div>

- Flere SQL Statements kan sendes samlet til databasen som en SQL Batch.
- En SQL Statement kan gennemføres uden fejl, selvom den ikke udfører den ønskede handling.

<div class="grid grid-cols-[1.2fr_1fr] gap-3 mt-1 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```sql {all|3-5|7-9|11}
BEGIN TRANSACTION;

UPDATE CharacterItem
SET Quantity = Quantity - 1
WHERE CharacterID = 1 AND ItemID = 999;

UPDATE Character
SET Gold = Gold + 25
WHERE CharacterID = 1;

COMMIT;
```

</div>

<div class="min-w-0 text-sm">

<div v-click="1" class="bg-amber-900/20 border border-amber-400/60 rounded-lg p-2">

<div class="text-amber-300 font-semibold">UPDATE CharacterItem</div>

- Character ejer ikke ItemID 999.

<div class="font-mono text-xs mt-1">
Affected Rows = <span v-mark.circle.amber="1">0</span>
</div>

- Dette er ikke en SQL-fejl.

</div>

<div v-click="2" class="bg-green-900/20 border border-green-400/60 rounded-lg p-2 mt-1">

<div class="text-green-300 font-semibold">UPDATE Character</div>

<div class="font-mono text-xs mt-1">
Affected Rows = 1
</div>

- Character modtager 25 Gold.

</div>

<div v-click="3" class="bg-red-900/20 border border-red-400/60 rounded-lg p-2 mt-1">

<div class="text-red-300 font-semibold">COMMIT</div>

- Character modtager betaling uden at have solgt en Item.

</div>

</div>

</div>

<div v-click="3" class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Vi har brug for at undersøge resultatet af de enkelte Statements og træffe beslutninger undervejs.
- Dette kan håndteres gennem applikationslogik eller yderligere logik i databasen.

</div>

---
layout: default
---

<div class="text-blue-300">

# Transactions i ADO.NET

</div>

- En Transaction oprettes gennem en åben Connection.
- Alle Commands i Transactionen skal anvende samme Connection og tilknyttes samme Transaction.

<div class="grid grid-cols-[1.3fr_1fr] gap-3 mt-1 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|1-3|4|5-9|11}
using var connection =
    new SqliteConnection(connectionString);
connection.Open();
using var transaction = connection.BeginTransaction();
using var command = connection.CreateCommand();
command.Transaction = transaction;
command.CommandText = "UPDATE ...";
// Bind SQL Parameters
command.ExecuteNonQuery();

transaction.Commit();
```

<div class="text-xs text-slate-400 mt-1">

- Forenklet eksempel uden konkret SQL og fejlhåndtering.

</div>

</div>

<div class="min-w-0">

<div v-click="1" class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2">

<div class="text-blue-300 font-semibold text-sm">Connection</div>

<div class="text-xs">

- Forbindelsen til databasen åbnes.

</div>

<div v-click="2" class="bg-teal-900/20 border border-teal-400/60 rounded p-2 mt-1">

<div class="text-teal-300 font-semibold text-sm">Transaction</div>

<div class="text-xs">

- BeginTransaction() starter Transactionen.

</div>

<div v-click="3" class="bg-purple-900/20 border border-purple-400/60 rounded p-2 mt-1 font-mono text-xs">

<div class="text-purple-300 font-semibold">Command</div>
<div>Transaction = transaction</div>
<div>ExecuteNonQuery()</div>

</div>

<div v-click="4" class="bg-green-900/20 border border-green-400/60 rounded p-2 mt-1 text-center font-mono text-sm">

Commit()

</div>

</div>

</div>

</div>

</div>

<div v-click="4" class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Commit gennemfører Transactionens ændringer.
- Rollback annullerer Transactionens ændringer.

</div>


---
layout: default
---

<div class="text-blue-300">

# Implementering – Opdatering af Inventory

</div>

- Salget må kun fortsætte, hvis den ønskede Inventory Entry kan opdateres.

<div class="grid grid-cols-[1.6fr_1fr] gap-3 mt-1 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|1-4|5|6-14|15-19}
bool SellItem(long characterId, long itemId)
{
    using var connection = new SqliteConnection(connectionString);
    connection.Open();
    using var transaction = connection.BeginTransaction();
    using var command1 = connection.CreateCommand();
    command1.Transaction = transaction;
    command1.CommandText = """
        UPDATE CharacterItem SET Quantity = Quantity - 1
        WHERE CharacterID = @characterId
        AND ItemID = @itemId AND Quantity > 1;
        """;
    command1.Parameters.AddWithValue("@characterId", characterId);
    command1.Parameters.AddWithValue("@itemId", itemId);
    if (command1.ExecuteNonQuery() != 1)
    {
        transaction.Rollback();
        return false;
    }
```

</div>

<div class="min-w-0 text-xs">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div v-click="1">

<div class="text-blue-300 font-semibold">Connection</div>

- Forbindelsen åbnes.

</div>

<div v-click="2" class="mt-1">

<div class="text-teal-300 font-semibold">Transaction</div>

- Transactionen startes.

</div>

</div>

<div v-click="3" class="bg-amber-900/20 border border-amber-400/60 rounded-lg p-2 mt-1">

<div class="text-amber-300 font-semibold">CharacterItem</div>

<div class="font-mono mt-1">
<div>CharacterID = 1</div>
<div>ItemID = 10</div>
<div>Quantity: 5 → <span class="text-green-300">4</span></div>
</div>

</div>

<div v-click="4" class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mt-1">

<div class="text-teal-300 font-semibold">Affected Rows</div>

- 1: Fortsæt salget.
- 0: Rollback og returner false.

</div>

</div>

</div>

<div class="mt-1 bg-amber-900/20 border-l-4 border-amber-400 rounded-r-lg px-3 py-1 text-xs">

- Eksemplet er afgrænset til salg, hvor der stadig er mindst ét eksemplar tilbage bagefter.

</div>
---
layout: default
---

<div class="text-blue-300">

# Implementering – Indlæsning af salgsværdi

</div>

- Salgsværdien findes i ItemType og ikke i CharacterItem.
- Vi anvender ExecuteScalar til at hente SellPrice for den ItemType, der sælges.

<div class="grid grid-cols-[1.4fr_1fr] gap-3 mt-2 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|1-2|3-7|8-13|14}
    using var command2 = connection.CreateCommand();
    command2.Transaction = transaction;
    command2.CommandText = """
        SELECT SellPrice FROM ItemType
        WHERE ItemID = @itemId;
        """;
    command2.Parameters.AddWithValue("@itemId", itemId);
    var result = command2.ExecuteScalar();
    if (result == null || result == DBNull.Value)
    {
        transaction.Rollback();
        return false;
    }
    long sellPrice = (long)result;
```

</div>

<div class="min-w-0 text-sm">

<div v-click="1" class="bg-teal-900/20 border border-teal-400/60 rounded-lg p-2">

<div class="text-teal-300 font-semibold">Transaction</div>

- Command tilknyttes den eksisterende Transaction.

</div>

<div v-click="2" class="mt-2">

<div class="text-purple-300 font-semibold mb-1">ItemType</div>

<div class="grid grid-cols-[1fr_2fr_1fr] gap-px text-center text-xs">

<div class="bg-slate-700 p-1">ItemID</div>
<div class="bg-slate-700 p-1">Name</div>
<div class="bg-slate-700 p-1">SellPrice</div>

<div class="bg-purple-900/30 text-purple-300 p-1">
<span v-mark.circle.purple="2">10</span>
</div>
<div class="bg-purple-900/30 text-purple-300 p-1">Health Potion</div>
<div class="bg-purple-900/30 text-purple-300 p-1">
<span v-mark.circle.amber="3">25</span>
</div>

<div class="bg-slate-800 p-1">20</div>
<div class="bg-slate-800 p-1">Iron Sword</div>
<div class="bg-slate-800 p-1">100</div>

</div>

</div>

<div v-click="3" class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mt-2">

<div class="text-teal-300 font-semibold">ExecuteScalar()</div>

- Returnerer SellPrice.
- Hvis værdien mangler, annulleres salget.

</div>

<div v-click="4" class="bg-amber-900/20 border border-amber-400/60 rounded-lg p-2 mt-1 font-mono text-center">

long sellPrice = <span class="text-amber-300">25</span>;

</div>

</div>

</div>

<div v-click="4" class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Vi anvender den aktuelle salgsværdi fra databasen i den efterfølgende UPDATE.

</div>

---
layout: default
---

<div class="text-blue-300">

# Implementering – Opdatering af Gold

</div>

- Characterens Gold forøges med den salgsværdi, vi netop har hentet fra databasen.

<div class="grid grid-cols-[1.5fr_1fr] gap-3 mt-1 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|1-2|3-9|10-14}
    using var command3 = connection.CreateCommand();
    command3.Transaction = transaction;
    command3.CommandText = """
        UPDATE Character
        SET Gold = Gold + @sellPrice
        WHERE CharacterID = @characterId;
        """;
    command3.Parameters.AddWithValue("@sellPrice", sellPrice);
    command3.Parameters.AddWithValue("@characterId", characterId);
    if (command3.ExecuteNonQuery() != 1)
    {
        transaction.Rollback();
        return false;
    }
```

</div>

<div class="min-w-0 text-sm">

<div v-click="1" class="bg-teal-900/20 border border-teal-400/60 rounded-lg p-2">

<div class="text-teal-300 font-semibold">Transaction</div>

- Samme Connection og Transaction anvendes.

</div>

<div v-click="2" class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mt-1">

<div class="text-teal-300 font-semibold">Parameter Binding</div>

<div class="font-mono text-xs mt-1">
<div>@characterId = <span class="text-teal-300">1</span></div>
<div>@sellPrice = <span v-mark.circle.amber="2" class="text-amber-300">25</span></div>
</div>

</div>

<div v-click="3" class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2 mt-1">

<div class="text-purple-300 font-semibold">Character</div>

<div class="font-mono text-xs mt-1">
<div>CharacterID = 1</div>
<div>Gold: 100 + 25 = <span class="text-green-300">125</span></div>
</div>

- Hvis opdateringen ikke lykkes, annulleres salget.

</div>

</div>

</div>

<div v-click="3" class="mt-2 bg-amber-900/20 border-l-4 border-amber-400 rounded-r-lg px-3 py-1 text-sm">

- Ændringerne er endnu ikke committed.
- Alle tre Commands tilhører samme Transaction.

</div>


---
layout: default
---

<div class="text-blue-300">

# Implementering – Afslutning af Transaction

</div>

- Når begge Commands er gennemført, kan Transactionen afsluttes med Commit.
- Hvis metoden afsluttes med en Exception inden Commit, frigives Transactionen gennem using.

<div class="grid grid-cols-2 gap-3 mt-2 items-start">

<div class="min-w-0">

```csharp
    transaction.Commit();
    return true;
}
```

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mt-2 text-sm">

<div class="text-teal-300 font-semibold">Commit</div>

- Begge ændringer gennemføres samlet.
- Metoden returnerer true.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mt-2 text-sm">

<div class="text-teal-300 font-semibold">Fejlhåndtering</div>

- Ved en forventet afvisning kaldes Rollback, og metoden returnerer false.
- Databasefejl kan fortsat resultere i Exceptions.

</div>

</div>

<div class="min-w-0">

<div class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2">

<div class="text-blue-300 font-semibold text-sm">Initial State</div>

<div class="font-mono text-sm mt-1">
<div>Quantity = 5</div>
<div>Gold = 100</div>
</div>

</div>

<div class="grid grid-cols-2 gap-2 mt-2">

<div class="bg-green-900/20 border border-green-400/60 rounded-lg p-2">

<div class="text-green-300 font-semibold text-sm">Commit</div>

<div class="font-mono text-xs mt-2">
<div>Quantity = 4</div>
<div>Gold = 125</div>
</div>

</div>

<div class="bg-red-900/20 border border-red-400/60 rounded-lg p-2">

<div class="text-red-300 font-semibold text-sm">Rollback</div>

<div class="font-mono text-xs mt-2">
<div>Quantity = 5</div>
<div>Gold = 100</div>
</div>

</div>

</div>

<div class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- En aktiv, ikke-committed SqliteTransaction rulles tilbage, når den frigives.

</div>

</div>

</div>

<div class="mt-2 bg-amber-900/20 border-l-4 border-amber-400 rounded-r-lg px-3 py-1 text-sm">

- Rollback annullerer databaseændringer, men ændrer ikke automatisk eksisterende C#-objekter i hukommelsen.

</div>
---
layout: default
---

<div class="text-blue-300">

# Styring af Transactions

</div>

- Transactions kan styres direkte gennem SQL eller gennem ADO.NETs Transaction API.
- Begge tilgange anvender databasens underliggende Transaction-mekanisme.

<div class="grid grid-cols-2 gap-3 mt-2 items-start text-sm">

<div class="bg-slate-800/60 border border-blue-400/60 rounded-lg p-2">

<div class="text-blue-300 font-semibold text-lg mb-2">Samlet SQL Batch</div>

<div class="flex items-center justify-center gap-1 font-mono text-xs mb-2">

<div class="bg-blue-900/30 rounded p-2">BEGIN</div>
<div>→</div>
<div class="bg-purple-900/30 rounded p-2">SQL 1</div>
<div>→</div>
<div class="bg-purple-900/30 rounded p-2">SQL 2</div>
<div>→</div>
<div class="bg-green-900/30 rounded p-2">COMMIT</div>

</div>

- Flere Statements kan sendes samlet til databasen.
- Kan reducere antallet af Network Round Trips.
- Færre muligheder for at undersøge mellemresultater i applikationen.
- Betinget udførelse kræver yderligere logik i databasen.

</div>

<div class="bg-slate-800/60 border border-teal-400/60 rounded-lg p-2">

<div class="text-teal-300 font-semibold text-lg mb-2">ADO.NET Transaction</div>

<div class="flex items-center justify-center gap-1 font-mono text-xs mb-2">

<div class="bg-purple-900/30 rounded p-2">SQL 1</div>
<div>→</div>
<div class="bg-amber-900/30 rounded p-2">Check</div>
<div>→</div>
<div class="bg-purple-900/30 rounded p-2">SQL 2</div>
<div>→</div>
<div class="bg-amber-900/30 rounded p-2">Check</div>

</div>

- Applikationen kan undersøge resultatet af hver Command.
- Understøtter validering og betinget udførelse.
- Giver mulighed for detaljeret fejlhåndtering.
- Separate Commands kan medføre flere Network Round Trips.

</div>

</div>

<div class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-2 text-sm">

<div class="text-teal-300 font-semibold">Anbefalet praksis</div>

- Anvend ADO.NETs Transaction API, når applikationen styrer databaseoperationerne og deres forretningslogik.
- Ved SQLite er Network Round Trips ikke en faktor, da databasen tilgås lokalt.

</div>

---
layout: default
---

<div class="text-blue-300">

# Connection Lifetime

</div>

- Connection Lifetime beskriver, hvor længe en databaseforbindelse holdes åben.
- En Connection bør normalt kun holdes åben, så længe den relevante databaseoperation kræver det.

<div class="grid grid-cols-2 gap-3 mt-2 items-start">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold mb-2">Independent Operations</div>

<div class="flex items-center justify-center gap-1 font-mono text-xs">

<div class="bg-blue-900/30 rounded p-2">Open</div>
<div>→</div>
<div class="bg-purple-900/30 rounded p-2">Query</div>
<div>→</div>
<div class="bg-slate-700 rounded p-2">Dispose</div>

</div>

<div class="text-center text-slate-400 text-xs my-2">
Application Logic
</div>

<div class="flex items-center justify-center gap-1 font-mono text-xs">

<div class="bg-blue-900/30 rounded p-2">Open</div>
<div>→</div>
<div class="bg-purple-900/30 rounded p-2">Query</div>
<div>→</div>
<div class="bg-slate-700 rounded p-2">Dispose</div>

</div>

<div class="text-sm mt-2">

- Hver uafhængig operation håndterer sin egen Connection.
- Forbindelsen holdes ikke åben mellem operationerne.

</div>

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold mb-2">Related Operations</div>

<div class="bg-blue-900/20 border border-blue-400/60 rounded p-2 font-mono text-xs">

<div>Open Connection</div>

<div class="bg-teal-900/20 border border-teal-400/60 rounded p-2 mt-1">

<div>Begin Transaction</div>
<div class="text-purple-300">Command 1</div>
<div class="text-purple-300">Command 2</div>
<div>Commit / Rollback</div>

</div>

<div class="mt-1">Dispose Connection</div>

</div>

<div class="text-sm mt-2">

- Relaterede Commands kan dele samme Connection.
- En Transaction kræver, at dens Commands anvender samme Connection.

</div>

</div>

</div>

<div class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Én logisk databaseoperation er ikke nødvendigvis det samme som én SQL Query.

</div>

---
layout: default
---

<div class="text-blue-300">

# Connection Ownership

</div>

- Connection Ownership beskriver, hvilken del af applikationen der er ansvarlig for at oprette, åbne og frigive en Connection.

<div class="grid grid-cols-2 gap-3 mt-2 items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-teal-300 font-semibold mb-1">Metoden ejer forbindelsen</div>

```csharp
void UpdatePlayer(Player player)
{
    using var connection =
        new SqliteConnection(connectionString);

    connection.Open();

    // Execute SQL Command
}
```

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mt-2 text-sm">

- Metoden opretter og frigiver selv forbindelsen.
- Kalderen behøver ikke kende Connectionens levetid.

</div>

</div>

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-teal-300 font-semibold mb-1">Metoden låner forbindelsen</div>

```csharp
void UpdateInventory(
    SqliteConnection connection,
    SqliteTransaction transaction)
{
    using var command = connection.CreateCommand();
    command.Transaction = transaction;
    // Execute SQL Command
}
```

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 mt-2 text-sm">

- Metoden modtager en eksisterende Connection og Transaction.
- Kalderen er ansvarlig for at afslutte og frigive dem.

</div>

</div>

</div>

<div class="mt-2 bg-amber-900/20 border-l-4 border-amber-400 rounded-r-lg px-3 py-1 text-sm">

- En metode bør ikke frigive en Connection eller Transaction, som den ikke selv ejer.
- Tydeligt Ownership bliver vigtigt, når databaseoperationer fordeles mellem flere klasser.

</div>

---
layout: default
---

<div class="text-blue-300">

# Connection Pooling

</div>

- Det kan være omkostningsfuldt at etablere en ny fysisk databaseforbindelse.
- Connection Pooling gør det muligt for en Database Provider at genbruge underliggende forbindelser.

<div class="grid grid-cols-[1fr_1.2fr_1fr] gap-2 mt-2 items-center">

<div class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2">

<div class="text-blue-300 font-semibold text-sm mb-1">Application</div>

<div class="font-mono text-xs">
<div>new Connection()</div>
<div>Open()</div>
<div>Dispose()</div>
</div>

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold text-center text-sm mb-1">
Connection Pool
</div>

<div class="grid grid-cols-3 gap-1">

<div :class="$clicks === 1 ? 'bg-green-900/40 border-green-400/60' : 'bg-blue-900/30 border-blue-400/60'" class="border rounded p-2 text-center font-mono text-xs">
C1
</div>

<div class="bg-blue-900/30 border border-blue-400/60 rounded p-2 text-center font-mono text-xs">
C2
</div>

<div class="bg-blue-900/30 border border-blue-400/60 rounded p-2 text-center font-mono text-xs">
C3
</div>

</div>

<div class="text-center text-xs text-slate-400 mt-1">
Reusable Connections
</div>

</div>

<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2 text-center">

<div class="text-purple-300 font-semibold text-sm">Database</div>

</div>

</div>

<div class="grid grid-cols-2 gap-2 mt-2">

<div v-click="1" class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 text-sm">

<div class="text-teal-300 font-semibold">Open()</div>

- En tilgængelig forbindelse kan hentes fra Pool.

</div>

<div v-click="2" class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 text-sm">

<div class="text-teal-300 font-semibold">Dispose()</div>

- Forbindelsen kan returneres til Pool og genbruges senere.

</div>

</div>

<div v-click="2" class="text-xs text-slate-400 mt-1">

- Connection Pooling håndteres automatisk af Database Provider og er som standard aktiveret i Microsoft.Data.Sqlite.

</div>

<div v-click="2" class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

<div class="text-teal-300 font-semibold">Anbefalet praksis</div>

- Opret en ny Connection pr. selvstændig databaseoperation.
- Genbrug samme Connection til alle Commands i en Transaction.
- Frigiv forbindelsen med using, så snart operationen er afsluttet.
- Lad Database Provider håndtere genbrug af underliggende forbindelser.

</div>


---
layout: default
---

<div class="text-blue-300">

# Håndtering af databaseoperationer

</div>

<div class="grid grid-cols-2 gap-3 mt-2 text-sm">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold text-lg mb-1">Data Mapping</div>

- Indlæs de data og relationer, applikationen har brug for.
- Frigiv DataReader efter aflæsning.
- Anvend de mappede objekter uafhængigt af Connection.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold text-lg mb-1">Transactions</div>

- Gruppér ændringer, der skal gennemføres samlet.
- Anvend samme Connection og Transaction.
- Kontrollér resultatet af de enkelte Commands.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold text-lg mb-1">Connection Management</div>

- Åbn forbindelsen, når den er nødvendig.
- Frigiv databaseressourcer med using.
- Sørg for tydeligt Connection Ownership.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold text-lg mb-1">Locks og ressourcer</div>

- Aktive Transactions og DataReaders kan fastholde databaseressourcer.
- Langvarige Transactions kan blokere andre operationer.
- Undgå at vente på brugerinput i en aktiv Transaction.

</div>

</div>


---
layout: default
---

<div class="text-blue-300">

# Øvelse 1 – Relational Data Mapping

</div>

- I skal arbejde videre med RealmQuest og anvende ADO.NET til at indlæse relaterede data.
- Tag gerne udgangspunkt i jeres projekt og klasser fra den foregående undervisningsdag.

<div class="grid grid-cols-2 gap-3 mt-2 items-start">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold mb-2">Opgave 1 – Player og Characters</div>

- Udvid Player med en samling af Characters.
- Implementer en metode, der indlæser en Player og dens Characters.
- Anvend enten separate Queries eller et LEFT JOIN.
- Returner null, hvis Player ikke findes.
- Returner en tom samling, hvis Player ikke har nogen Characters.

</div>

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-purple-300 font-semibold mb-1">Forslag til metodesignatur</div>

```csharp
Player? GetPlayerWithCharacters(long playerId)
```

<div class="bg-slate-900 border border-slate-600 rounded-lg p-3 mt-2">

<div class="text-slate-400 text-xs mb-1">Example Console Output</div>

<div class="font-mono text-sm">
<div class="text-teal-300">Player: Ember</div>
<div class="text-purple-300 mt-1">Characters:</div>
<div> - Arin, Level 1</div>
<div> - Bera, Level 2</div>
</div>

</div>

</div>

</div>

<div class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Ekstra udfordring: Implementer begge strategier, og verificer, at de returnerer tilsvarende Object Graphs.

</div>

---
layout: default
---

<div class="text-blue-300">

# Øvelse 1 – Inventory

</div>

<div class="grid grid-cols-2 gap-3 mt-2 items-start">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold mb-2">Opgave 2 – Indlæsning af Inventory</div>

- Opret klasserne ItemType og InventoryEntry.
- Indlæs en Characters Inventory gennem CharacterItem og ItemType.
- Map både ItemType-data og Quantity.
- Udskriv Inventory i konsollen.
- Beregn den samlede salgsværdi ved hjælp af de mappede objekter.

</div>

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-purple-300 font-semibold mb-1">Forslag til metodesignatur</div>

```csharp
List<InventoryEntry> GetInventory(long characterId)
```

<div class="bg-slate-900 border border-slate-600 rounded-lg p-3 mt-2">

<div class="text-slate-400 text-xs mb-1">Example Console Output</div>

<div class="font-mono text-sm">

<div class="text-teal-300">Inventory: Arin</div>
<div class="mt-2">5 x Health Potion</div>
<div>1 x Iron Sword</div>
<div class="text-green-300 mt-2">Total Value: 225 Gold</div>

</div>

</div>

</div>

</div>

<div class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Beregningen skal udføres i C# uden yderligere SQL Queries, efter Inventory er indlæst.
- De konkrete værdier afhænger af indholdet i jeres database.

</div>

---
layout: default
---

<div class="text-blue-300">

# Øvelse 1 – Transactions

</div>

<div class="grid grid-cols-2 gap-3 mt-2 items-start">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold mb-2">Opgave 3 – Salg af Items</div>

- Implementer en metode, der sælger ét eksemplar af en ItemType.
- Reducer Quantity i CharacterItem.
- Forøg Characterens Gold med ItemType.SellPrice.
- Anvend én Transaction til begge ændringer.
- Annuller Transactionen, hvis en af ændringerne ikke kan gennemføres.

</div>

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

<div class="text-purple-300 font-semibold mb-1">Forslag til metodesignatur</div>

```csharp
bool SellItem(long characterId, long itemId)
```

<div class="grid grid-cols-2 gap-2 mt-2">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-blue-300 font-semibold text-sm">Before</div>

<div class="font-mono text-xs mt-2">
<div>Quantity = 5</div>
<div>Gold = 100</div>
</div>

</div>

<div class="bg-green-900/20 border border-green-400/60 rounded-lg p-2">

<div class="text-green-300 font-semibold text-sm">After</div>

<div class="font-mono text-xs mt-2">
<div>Quantity = 4</div>
<div>Gold = 125</div>
</div>

</div>

</div>

<div class="bg-amber-900/20 border border-amber-400/60 rounded-lg p-2 mt-2 text-sm">

<div class="text-amber-300 font-semibold">Afgrænsning</div>

- I må i første omgang afvise salg, hvis Quantity er mindre end 2.

</div>

</div>

</div>

<div class="mt-2 bg-teal-900/20 border-l-4 border-teal-400 rounded-r-lg px-3 py-1 text-sm">

- Ekstra udfordring: Understøt salg af det sidste eksemplar ved at slette Inventory Entry som en del af Transactionen.

</div>

---
layout: default
---

<div class="text-blue-300">

# Øvelse 1 – Verifikation

</div>

- Verificer jeres implementering gennem konsollen og DB Browser.
- Anvend en kopi af RealmQuest, Parameterized Queries og using.

<div class="grid grid-cols-2 gap-3 mt-1 text-sm items-start">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold mb-1">Data Mapping</div>

- Indlæs en Player med flere Characters.
- Indlæs en Player uden Characters.
- Forsøg at indlæse en ukendt Player.
- Indlæs en Characters Inventory.
- Kontrollér Quantity og samlet salgsværdi.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold mb-1">Transactions</div>

- Gennemfør et gyldigt salg.
- Kontrollér Quantity og Gold.
- Forsøg at sælge en ItemType, som Character ikke ejer.
- Fremprovoker en fejl efter første UPDATE.
- Verificer, at ændringerne annulleres.

</div>

</div>

<div class="mt-2 bg-amber-900/20 border-l-4 border-amber-400 rounded-r-lg px-3 py-2 text-sm">

<div class="text-amber-300 font-semibold">Test af Rollback</div>

- Indsæt midlertidigt `throw new Exception("Test");` efter første gennemførte UPDATE og inden Commit.
- Håndter Exception i den kaldende kode, og kontrollér databasen, efter Transactionen er frigivet.
- Fjern testkoden, når Rollback er verificeret.

</div>
---
layout: default
---

<div class="text-amber-300">

# TODO – Resterende undervisningsindhold

</div>

<div class="grid grid-cols-3 gap-2 mt-1 text-xs items-start">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold text-sm mb-1">1. Repository Pattern</div>

- Motivation og Separation of Concerns.
- SRP, Encapsulation og Abstraction.
- Adskillelse af Data Access og Business Logic.
- Repository er ikke nødvendigvis én klasse pr. tabel.
- Implementer SqlitePlayerRepository med CRUD fra dag 1.
- Genbrug Data Mapping og Connection Management.
- Vis hvordan Program.cs forenkles.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold text-sm mb-1">2. Interfaces, DI og Testability</div>

- Introducer IPlayerRepository.
- Constructor Injection.
- Dependency Inversion.
- Implementer InMemoryPlayerRepository.
- Udskift implementation uden ændring af Business Logic.
- Bevar semantikken for eksplicit Update.
- Unit Tests kontra Integration Tests.
- Ingen DI Container nødvendig.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold text-sm mb-1">3. Integration med MonoGame</div>

- Genbrug Repository fra Console Application.
- Constructor Injection i Game Managers.
- Game State kontra Persistent State.
- Indlæsning ved opstart og sceneskift.
- Persistence ved relevante spilhandlinger.
- Undgå databaseadgang i hvert frame.
- Synkron databaseadgang kan blokere Game Loop.
- Konkret demonstration med RealmQuest.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold text-sm mb-1">4. Øvelse 2 – Refactoring</div>

- Refactor CRUD fra dag 1.
- Implementer Repository og Interface.
- Anvend Constructor Injection.
- Implementer InMemory-version.
- Verificer eksisterende funktionalitet.
- Valgfri integration med MonoGame.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold text-sm mb-1">5. Perspektivering – Databaser</div>

- Views.
- Triggers.
- Stored Procedures.
- Indexes.
- Micro-ORM og ORM.
- Dapper og Entity Framework Core.
- Lokal databasefil kontra databaseserver.
- Primært teoretisk introduktion.

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2">

<div class="text-teal-300 font-semibold text-sm mb-1">6. Client-Server Architecture</div>

- Flere brugere på forskellige maskiner.
- Direkte databaseadgang kontra API.
- Multiplayer og traditionelle applikationer.
- Authentication og Authorization.
- Server-side Business Logic.
- Beskyttelse af database og Credentials.
- Authoritative Game Server.
- Samlet applikationsarkitektur.

</div>

</div>

<div class="mt-1 bg-amber-900/20 border-l-4 border-amber-400 rounded-r-lg px-2 py-1 text-xs">

<div class="text-amber-300 font-semibold">Husk inden færdiggørelse</div>

- Vis samlet arkitektur: Client → API → Business Logic → Repository → Database.
- Anvend RealmQuest gennemgående, og undgå avanceret C#-syntaks, Threads og async/await.
- Afslut med opsummering, og kontrollér Overflow, Code Highlighting, Animationer og PDF Export.

</div>
