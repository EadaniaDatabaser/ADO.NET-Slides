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

<div class="text-teal-300 text-2xl mt-2">Dag 3 · ORM og Entity Framework Core</div>

<div class="text-slate-400 text-lg mt-4">

Fra håndskrevet databasekode til forespørgsler og objekter i C#.

</div>

</div>

---
layout: default
---

<div class="text-blue-300">

# Hent en spiller fra RealmQuest

</div>

- På dag 2 brugte vi `IPlayerRepository` til at hente og gemme spillerprofiler. Lad os slå Ember op med SQLite-implementationen.

<div class="grid grid-cols-[1.4fr_1fr] gap-3 mt-4 items-start">

<div>

```csharp
Player? player = players.GetPlayerById(1);
Console.WriteLine(player?.Username ?? "Ukendt spiller");
```

</div>

<div class="bg-slate-900 border border-slate-600 rounded-lg p-2 text-sm">

<div class="text-slate-400 text-xs">Console Output</div>
<div class="text-green-300 font-mono">Ember</div>

</div>

</div>

- Kaldestedet angiver ID’et og får en `Player` tilbage. Hvor meget kode skal Repository’et skrive for at levere det resultat?

---
layout: default
---

<div class="text-blue-300">

# Hvad sker der inde i GetPlayerById?

</div>

- Her er metoden fra `SqlitePlayerRepository`. Den samme slags arbejde går igen ved andre opslag.

<div class="grid grid-cols-[1.55fr_1fr] gap-3 mt-2 items-start text-sm">

<div class="min-w-0 [&_.slidev-code]:text-[12px]">

```csharp {all|3-4|6-12|14-20}
public Player? GetPlayerById(long id)
{
    using var connection = new SqliteConnection(connectionString);
    connection.Open();

    using var command = connection.CreateCommand();
    command.CommandText = """
        SELECT PlayerID, Username, Email, CreatedDate
        FROM Player
        WHERE PlayerID = @id;
        """;
    command.Parameters.AddWithValue("@id", id);

    using var reader = command.ExecuteReader();
    if (reader.Read())
    {
        return ReadPlayer(reader);
    }

    return null;
}
```

</div>

<div class="grid gap-2">

<div v-click="1" class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2">

- Åbn forbindelsen. `using` frigiver den, når metoden slutter.

</div>

<div v-click="2" class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2">

- Skriv SQL, og bind ID’et som parameter.

</div>

<div v-click="3" class="bg-teal-900/20 border border-teal-400/60 rounded-lg p-2">

- Læs resultatet. `ReadPlayer` bygger objektet ud fra kolonnerne. Et ukendt ID giver `null`.

</div>

</div>

</div>

---
layout: default
---

<div class="text-blue-300">

# Hvad er en ORM, og hvorfor bruge den?

</div>

- En **ORM** (*Object-Relational Mapper*) er et værktøj, der bruger en mapping mellem C#-objekter og en relationel database. Mappingen beskriver fx, hvilken tabel `Player` hører til, og hvilke kolonner dens properties svarer til.

<div class="grid grid-cols-[1fr_auto_1fr] gap-3 mt-3 items-center text-sm">

<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2">

<div class="text-purple-300 font-semibold mb-1">SQLite · en række i Player</div>

| Kolonne | Værdi |
|---|---|
| PlayerID (PK) | 1 |
| Username | Ember |

</div>

<div class="text-teal-300 text-center">↔</div>

<div class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2">

<div class="text-blue-300 font-semibold mb-1">C# · et Player-objekt</div>

<div class="font-mono text-sm">
<div>PlayerID = 1</div>
<div>Username = "Ember"</div>
</div>

</div>

</div>

- Vi bruger en ORM, fordi samme mapping kan bruges ved flere opslag og opdateringer. Et framework som EF Core kan danne SQL, bygge objekter af resultatet og omsætte ændringer til SQL, når vi beder om at gemme.

---
layout: default
---

<div class="text-blue-300">

# Samme opslag med tre tilgange

</div>

- Opgaven er at finde Ember og få en `Player` tilbage. Hvor meget af arbejdet vil vi have hjælp til?

<div class="grid grid-cols-3 gap-3 mt-3 items-start text-sm">

<div class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2">

<div class="text-blue-300 font-semibold mb-1">ADO.NET</div>

- Vi skriver SQL, binder ID’et og mapper rækken med `ReadPlayer`. Det giver os direkte kontrol over hvert trin.

</div>

<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2">

<div class="text-purple-300 font-semibold mb-1">Dapper · Micro-ORM</div>

- En **Micro-ORM** hjælper med en afgrænset del af arbejdet. Med Dapper beholder vi vores SQL, mens Dapper binder parametre og mapper rækken til en `Player`.

</div>

<div class="bg-teal-900/20 border border-teal-400/60 rounded-lg p-2">

<div class="text-teal-300 font-semibold mb-1">EF Core · ORM-framework</div>

- Vi skriver opslaget i C#. EF Core bruger modellen til at danne SQL og mappe resultatet. Modellen kan også bruges til at gemme ændringer.

</div>

</div>

- Nu prøver vi samme opslag med EF Core mod den eksisterende `RealmQuest.db`.

---
layout: default
---

<div class="text-blue-300">

# Det første EF Core-projekt

</div>

- Vi vil hente Ember fra den samme SQLite-database som på dag 2. Eksemplet viser, hvad et C#-projekt skal have på plads, før EF Core kan lave opslaget.

<div class="grid grid-cols-2 gap-3 mt-3 items-start text-sm">

<div class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2">

<div class="text-blue-300 font-semibold mb-1">Konsolprojektet i Visual Studio</div>

- `RealmQuestEfDemo` er en **Console App** med **.NET 10.0**. Konsollen giver os et sted at vise resultatet.

</div>

<div class="bg-teal-900/20 border border-teal-400/60 rounded-lg p-2">

<div class="text-teal-300 font-semibold mb-1">Pakken til SQLite</div>

- Under **Manage NuGet Packages** kan vi se `Microsoft.EntityFrameworkCore.Sqlite` i version **10.0.16**.

</div>

</div>

- Pakken indeholder SQLite-provideren. Den giver EF Core de funktioner, det skal bruge for at arbejde med SQLite.

---
layout: default
---

<div class="text-blue-300">

# Hvilken database læser vi fra?

</div>

- Demoen bruger en kopi af `RealmQuest.db` fra repository-øvelsen. I DB Browser kan vi se Ember med `PlayerID = 1` i tabellen `Player`.

<div class="grid grid-cols-2 gap-3 mt-3 items-start text-sm">

<div class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2">

<div class="text-blue-300 font-semibold mb-1">I projektet</div>

- SQLite-filen ligger i projektmappen ved siden af `.csproj`. I Visual Studio er den sat til **Copy if newer**.

</div>

<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2">

<div class="text-purple-300 font-semibold mb-1">Når programmet kører</div>

- Visual Studio kopierer filen til outputmappen ved build, når det er nødvendigt. Det er den kopi, programmet læser, ligesom på dag 2.

</div>

</div>

- Vi ved nu, hvilken fil og række vi forventer at læse. Hvordan fortæller vi EF Core, at rækken skal blive til en `Player`?

---
layout: default
---

<div class="text-blue-300">

# Player-modellen passer til tabellen

</div>

- Vi genbruger `Player.cs` fra dag 1. De fire properties passer til tabellen.

<div class="grid grid-cols-[1.25fr_1fr] gap-3 mt-2 items-start text-sm">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|1-3|4-6}
public class Player
{
    public long PlayerID { get; set; }
    public string Username { get; set; } = "";
    public string Email { get; set; } = "";
    public string CreatedDate { get; set; } = "";
}
```

</div>

<div class="grid gap-2">

<div v-click="1" class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2">

- EF Core genkender PlayerID som primary key ud fra mønstret *typenavn + Id*.

</div>

<div v-click="2" class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2">

- De kendte properties har samme navne som kolonnerne. EF Core kan derfor fylde dem ud fra rækken.

</div>

</div>

</div>

---
layout: default
---

<div class="text-blue-300">

# DbContext forbinder modellen og databasefilen

</div>

<div class="grid grid-cols-[1.65fr_1fr] gap-3 items-start">
<div class="min-w-0 [&_.slidev-code]:text-[11px] [&_.slidev-code]:leading-[14px]">

```csharp {all|5|10-11,14|12-13,15-18}
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;
public class RealmQuestContext : DbContext
{
    public DbSet<Player> Player => Set<Player>();

    protected override void OnConfiguring(
        DbContextOptionsBuilder options)
    {
        string path = Path.Combine(
            AppContext.BaseDirectory, "RealmQuest.db");
        var builder = new SqliteConnectionStringBuilder
        {
            DataSource = path,
            Mode = SqliteOpenMode.ReadWrite,
            ForeignKeys = true
        };
        options.UseSqlite(builder.ToString());
    }
}
```

</div>
<div class="grid gap-1 text-xs leading-tight">
<div v-click="1" class="rounded border border-teal-400/60 bg-teal-900/20 px-2 py-1">

- `DbSet<Player>` giver adgang til tabellen `Player`.

</div>
<div v-click="2" class="rounded border border-purple-400/60 bg-purple-900/20 px-2 py-1">

- `DataSource` peger på `RealmQuest.db` ved siden af programmet.

</div>
<div v-click="3" class="rounded border border-blue-400/60 bg-blue-900/20 px-2 py-1">

- `ReadWrite` åbner en eksisterende fil. `ReadOnly` giver læseadgang, og `ReadWriteCreate` kan oprette filen.
- `ForeignKeys = true` aktiverer kontrol af foreign keys.

</div>
</div>
</div>

---
layout: default
---

<div class="text-blue-300">

# Det samme opslag efter Ember med EF Core

</div>

- I `Program.cs` beder vi contexten finde spiller 1. Her er rækken, vi forventer at få tilbage som et `Player`-objekt.

<div class="grid grid-cols-[auto_1fr_2fr_1.2fr] gap-x-3 gap-y-1 mb-2 bg-purple-900/20 border border-purple-400/60 rounded-lg px-2 py-1 text-xs font-mono">
<div class="text-purple-300">PlayerID (PK)</div><div>Username</div><div>Email</div><div>CreatedDate</div>
<div class="text-purple-300">1</div><div>Ember</div><div>ember@example.test</div><div>2026-01-01</div>
</div>

```csharp {all|1|2-3|4}
using var context = new RealmQuestContext();
long playerId = 1;
Player? player = context.Player.Find(playerId);
Console.WriteLine(player?.Username ?? "Ukendt spiller");
```

<div class="grid grid-cols-3 gap-2 mt-2 items-start text-sm">

<div v-click="1" class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2">

- `new RealmQuestContext()` gør adgangen klar. `using var` frigiver contexten bagefter.

</div>

<div v-click="2" class="bg-teal-900/20 border border-teal-400/60 rounded-lg p-2">

- `Find` slår op på `PlayerID`. I den nye context åbner EF Core forbindelsen, læser rækken og danner en `Player`.

</div>

<div v-click="3" class="bg-slate-900 border border-slate-600 rounded-lg p-2">

<div class="text-slate-400 text-xs">Console Output</div>
<div class="font-mono text-green-300">Ember</div>

</div>

</div>

- Hvis vi ændrer ID’et til `-1` i demonstrationen, returnerer `Find` `null`, og konsollen skriver **Ukendt spiller**.

---
layout: default
---

<div class="text-blue-300">

# Følg Ember fra række til objekt

</div>

- `context.Player.Find(playerId)` gav os Ember. Hvordan vidste EF Core, hvilken tabel, nøgle og hvilke kolonner den skulle bruge?

<div class="grid grid-cols-2 gap-3 mt-3 items-start text-sm">

<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2">
<div class="text-purple-300 font-semibold mb-2">SQLite · tabellen Player</div>
<div class="font-mono">Primary key: PlayerID</div>
<div class="font-mono"><span class="text-teal-300">Username</span> = Ember</div>
<div class="font-mono"><span class="text-blue-300">Email</span> = ember@example.test</div>
</div>

<div class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2">
<div class="text-blue-300 font-semibold mb-2">C# · et Player-objekt</div>
<div class="font-mono">PlayerID = 1</div>
<div class="font-mono">player.<span class="text-teal-300">Username</span> = "Ember"</div>
<div class="font-mono">player.<span class="text-blue-300">Email</span> = "ember@example.test"</div>
</div>

</div>

- EF Core bruger sin model til både opslaget og mappingen. Noget kan den udlede af navnene. Resten kan vi angive selv.

---
layout: default
---

<div class="text-blue-300">

# Hvad finder EF Core via conventions?

</div>

- EF Core bruger **conventions** til at finde tabel, kolonner og primary key.

<div class="grid grid-cols-3 gap-3 mt-3 items-start text-sm">

<div class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2">
<div class="text-blue-300 font-semibold mb-1">Tabel</div>
<div class="font-mono">DbSet&lt;Player&gt; Player → tabel Player</div>

- Klassen, `DbSet`-propertyen og tabellen hedder alle `Player`. EF Core finder derfor tabellen automatisk.

</div>

<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2">
<div class="text-purple-300 font-semibold mb-1">Kolonne</div>
<div class="font-mono">Property Username → kolonne Username</div>

- Propertyen og kolonnen hedder begge `Username`. EF Core forbinder dem automatisk.

</div>

<div class="bg-teal-900/20 border border-teal-400/60 rounded-lg p-2">
<div class="text-teal-300 font-semibold mb-1">Primary key</div>
<div class="font-mono">Id eller PlayerId</div>

- EF Core genkender `PlayerID`, fordi navnet matcher `PlayerId` uanset store og små bogstaver.

</div>

</div>

- Til tabelnavnet bruger EF Core som standard navnet på `DbSet`-propertyen. Hvis typen ikke har et `DbSet`, bruger EF Core klassens navn.

---
layout: default
---

<div class="text-blue-300">

# Når tabelnavn og kolonnenavn er anderledes

</div>

- I SQLite hedder tabellen `Spiller` og kolonnen `Brugernavn`. I C# vil vi stadig bruge `Player` og `Username`.

<div class="grid grid-cols-2 gap-3 mt-2 items-start text-sm">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|3|8-9}
using System.ComponentModel.DataAnnotations.Schema;

[Table("Spiller")]
public class Player
{
    public long PlayerID { get; set; }

    [Column("Brugernavn")]
    public string Username { get; set; } = "";
    public string Email { get; set; } = "";
    public string CreatedDate { get; set; } = "";
}
```

</div>

<div class="grid gap-2">

<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg px-2">

<div class="text-purple-300 font-semibold">SQLite · tabellen Spiller</div>

<div class="font-mono text-xs leading-5">
<div>PlayerID = 1</div>
<div><strong>Brugernavn = Ember</strong></div>
<div>Email = ember@example.test</div>
<div>CreatedDate = 2026-01-01</div>
</div>

</div>

<div v-click="1">

- `[Table("Spiller")]` kobler klassen til tabellen.

</div>

<div v-click="2">

- `[Column("Brugernavn")]` kobler kolonnen til `Username`.

</div>

</div>

</div>

---
layout: default
---

<div class="text-blue-300">

# Når nøglen har et andet navn

</div>

- Forestil jer, at både propertyen og primary key-kolonnen hedder `PlayerNumber`. Navnene passer sammen, men `PlayerNumber` følger ikke EF Cores convention for primary keys.

<div class="grid grid-cols-2 gap-3 mt-2 items-start text-sm">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|5-6}
using System.ComponentModel.DataAnnotations;

public class Player
{
    [Key]
    public long PlayerNumber { get; set; }
    public string Username { get; set; } = "";
    public string Email { get; set; } = "";
    public string CreatedDate { get; set; } = "";
}
```

</div>

<div>

<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2">
<div class="text-purple-300 font-semibold">SQLite · tabellen Player</div>
<div class="font-mono">PlayerNumber (PK) = 1</div>
<div class="font-mono">Username = Ember</div>
</div>

<div v-click="1">

- `[Key]` er en attribut over den property, der skal være primary key. Derfor søger `Find(playerId)` på `PlayerNumber`. Med vores oprindelige `PlayerID` finder EF Core selv nøglen.

</div>

</div>

</div>

---
layout: default
---

# Én-til-mange · Player og Character

- Én spiller kan have flere karakterer, og hver karakter tilhører én spiller. Hvordan får vi Arin, Bera og Cato med, når vi henter Ember?

<div class="grid grid-cols-[1fr_2fr] gap-3 mt-4 items-start">
<div class="bg-blue-900/20 border border-blue-400/60 rounded-lg px-3">

**Player**

| PlayerID (PK) | Username |
| --- | --- |
| **1** | Ember |

</div>
<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg px-3">

**Character**

| CharacterID (PK) | PlayerID (FK) | Name | Level |
| --- | --- | --- | --- |
| 1 | **1** | Arin | 1 |
| 2 | **1** | Bera | 2 |
| 3 | **1** | Cato | 3 |

</div>
</div>

- I ADO.NET hentede vi spilleren, lavede et nyt opslag på `Character.PlayerID` og lagde selv hver karakter i `player.Characters`.

---
layout: default
---

# Foreign key og navigation property

- Vi genbruger `Player.Characters` fra dag 2 og tilføjer `PlayerID` på `Character`.

<div class="grid grid-cols-2 gap-3 mt-2 items-start text-sm [&_.slidev-code]:text-[12px]">
<div>

```csharp {all|7}
public class Player
{
    public long PlayerID { get; set; }
    public string Username { get; set; } = "";
    public string Email { get; set; } = "";
    public string CreatedDate { get; set; } = "";
    public List<Character> Characters { get; set; } = new();
}
```

<div v-click="1">

- `Characters` er den navigation property, vi bruger til at gå fra spilleren til karaktererne.

</div>
</div>
<div>

```csharp
public class Character
{
    public long CharacterID { get; set; }
    public long PlayerID { get; set; }
    public string Name { get; set; } = "";
    public int Level { get; set; }
}
```

- `PlayerID` gemmer spillerens ID. EF Core genkender det som foreign key og bruger det til at fylde `Player.Characters` ved opslaget.

</div>
</div>

- Det er den samme én-til-mange-relation set to steder. SQLite forbinder rækkerne via `Character.PlayerID`. I C# kan vi gå fra spilleren til karakterobjekterne via `Player.Characters`.

---
layout: default
---

# Hent Ember med karaktererne

- Med `Include` beder vi EF Core om at hente karaktererne sammen med spilleren gennem navigationen `Player.Characters`.

<div class="grid grid-cols-[1.4fr_1fr] gap-3 mt-2 items-start text-sm">
<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|5|6}
using Microsoft.EntityFrameworkCore;

long playerId = 1;
Player? player = context.Player
    .Include(p => p.Characters)
    .FirstOrDefault(p => p.PlayerID == playerId);
```

<div class="grid gap-2">
<div v-click="1" class="bg-blue-900/20 border border-blue-400/60 rounded-lg px-2">

<div class="py-1"><code>p =&gt; p.Characters</code> læses »for en spiller p, vælg dens karakterer«. <code>Include</code> henter dem med.</div>

</div>
<div v-click="2" class="bg-purple-900/20 border border-purple-400/60 rounded-lg px-2">

<div class="py-1"><code>FirstOrDefault</code> finder spilleren med det valgte ID eller returnerer <code>null</code>.</div>

</div>
</div>
</div>
<div class="bg-teal-900/20 border border-teal-400/60 rounded-lg p-3">

<div class="font-semibold text-teal-300 mb-2">Player-objektet efter opslaget</div>
<div class="font-mono text-xs leading-5">
<div>PlayerID = 1</div>
<div>Username = Ember</div>
<div>Email = ember@example.test</div>
<div>CreatedDate = 2026-01-01</div>
<div class="mt-2 text-teal-300">Characters</div>
<div class="pl-3">Arin · ID 1 · Level 1</div>
<div class="pl-3">Bera · ID 2 · Level 2</div>
<div class="pl-3">Cato · ID 3 · Level 3</div>
</div>

</div>
</div>

- EF Core kender allerede `Character` fra `Player.Characters`. Derfor virker `Include` uden en separat `DbSet<Character>`-property.

---
layout: default
---

# Mange-til-mange · Character og Quest

- Én karakter kan have flere quests, og én quest kan høre til flere karakterer. Arin og Bera har begge startet **Forest Patrol**, og Arin har også startet **Forest Rescue**.

<div class="grid grid-cols-[1.5fr_1fr] gap-3 mt-3 items-start text-sm">
<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg px-3">

**CharacterQuest**

| CharacterID (FK) | QuestCode (FK) | Status |
| --- | --- | --- |
| 1 (Arin) | **Q001** | Completed |
| 1 (Arin) | Q002 | InProgress |
| 2 (Bera) | **Q001** | InProgress |

</div>
<div class="bg-blue-900/20 border border-blue-400/60 rounded-lg px-3">

**Quest**

| QuestCode (PK) | Title |
| --- | --- |
| **Q001** | Forest Patrol |
| Q002 | Forest Rescue |

</div>
</div>

- `CharacterQuest` forbinder en karakter med en quest. Kombinationen af `CharacterID` og `QuestCode` er primary key. `Status` og datoerne beskriver den enkelte karakters questforløb.

---
layout: default
---

# En model til selve questforløbet

<div class="grid grid-cols-[1.35fr_1fr] gap-3 mt-2 items-start text-sm">
<div class="min-w-0 [&_.slidev-code]:text-[12px]">

```csharp {all|4|12-13}
using Microsoft.EntityFrameworkCore;
using System.ComponentModel.DataAnnotations.Schema;

[PrimaryKey(nameof(CharacterID), nameof(QuestCode))]
public class CharacterQuest
{
    public long CharacterID { get; set; }
    public string QuestCode { get; set; } = "";
    public string Status { get; set; } = "";
    // Datoerne er udeladt i dette udsnit

    [ForeignKey(nameof(QuestCode))]
    public Quest Quest { get; set; } = null!;
}
```

</div>
<div>

<div v-click="1">

- `[PrimaryKey]` angiver de to properties, der tilsammen identificerer et questforløb.

</div>
<div v-click="2">

- `[ForeignKey]` gør det tydeligt, at `Quest` findes via `QuestCode`, fx `"Q001"`. En foreign key kan godt være en `string`. Her angiver vi den eksplicit for at gøre valget af property tydeligt.

</div>

```csharp
using System.ComponentModel.DataAnnotations;

public class Quest
{
    [Key]
    public string QuestCode { get; set; } = "";
    public string Title { get; set; } = "";
}
```

</div>
</div>

---
layout: default
---

# Hent Arins questforløb og questtitler

- Vi går fra `Character` til karakterens questforløb og videre til hver quests titel.

<div class="grid grid-cols-2 gap-3 mt-2 items-start text-sm [&_.slidev-code]:text-[12px]">
<div>

**Character.cs · navigation til questforløb**

```csharp
public List<CharacterQuest> CharacterQuests { get; set; }
    = new();
```

</div>
<div>

**RealmQuestContext.cs · direkte opslag på Character**

```csharp
public DbSet<Character> Character => Set<Character>();
```

</div>
<div>

**Program.cs · opslaget**

```csharp
using Microsoft.EntityFrameworkCore;

Character? arin = context.Character
    .Include(character => character.CharacterQuests)
    .ThenInclude(characterQuest => characterQuest.Quest)
    .FirstOrDefault(character => character.CharacterID == 1);
```

</div>
<div class="bg-teal-900/20 border border-teal-400/60 rounded-lg px-3">

**Arins questforløb**

| Quest.Title | Status |
| --- | --- |
| Forest Patrol | Completed |
| Forest Rescue | InProgress |

</div>
</div>

- `character` er én karakter i opslaget. `characterQuest` er ét af karakterens questforløb. `ThenInclude` henter den quest, der hører til forløbet.

---
layout: default
---

# Ét EF Core-opslag henter og mapper Arins quests

<div class="grid grid-cols-[1.15fr_1fr] gap-3 mt-2 items-start text-sm [&_.slidev-code]:text-[12px]">
<div class="min-w-0">

**EF Core · Ét opslag**

```csharp
Character? arin = context.Character
    .Include(character => character.CharacterQuests)
    .ThenInclude(characterQuest => characterQuest.Quest)
    .FirstOrDefault(character => character.CharacterID == 1);
```

- Vi skriver én kædet forespørgsel. EF Core genererer SQL, henter rækkerne og mapper dem til modellen med questforløb og quests.

</div>
<div class="min-w-0">

**ADO.NET · Trin 1: Skriv og kør SQL**

```sql
SELECT c.Name, cq.Status, q.Title
FROM Character AS c
LEFT JOIN CharacterQuest AS cq
    ON cq.CharacterID = c.CharacterID
LEFT JOIN Quest AS q
    ON q.QuestCode = cq.QuestCode
WHERE c.CharacterID = 1;
```

- **Trin 2: Map rækkerne selv.** Opret Arin én gang, og tilføj et questforløb med sin `Quest` for hver række.

</div>
</div>
<div class="grid gap-1 mt-2 text-sm leading-tight">
<div class="bg-blue-900/20 border border-blue-400/60 rounded-lg px-2 py-1"><code>Include</code> følger <code>CharacterID</code>. Et LEFT JOIN bevarer karakterer uden questforløb.</div>
<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg px-2 py-1"><code>ThenInclude</code> følger <code>QuestCode</code> videre til selve questen.</div>
</div>

---
layout: default
---

# Fra at hente en spiller til at ændre den

- Ember skifter brugernavn til **EmberFox**. På dag 1 sendte vi en `UPDATE` med brugerens nye navn og spillerens ID.

<div class="grid grid-cols-2 gap-3 mt-4 items-start text-sm">
<div class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-3">

**C# · det vi ændrer**

```csharp
player.Username = "EmberFox";
```

</div>
<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-3">

**SQLite · den række vi vil opdatere**

| PlayerID (PK) | Username |
| --- | --- |
| 1 | Ember |

</div>
</div>

- Hvordan går ændringen fra det indlæste objekt til rækken i databasen?

---
layout: default
---

# Hent, ændr og gem Ember

<div class="grid grid-cols-[1.4fr_1fr] gap-3 mt-2 items-start text-sm">
<div>

**Program.cs**

```csharp {all|1-4|5-6|7}
using var context = new RealmQuestContext();
long playerId = 1;
Player? player = context.Player.Find(playerId);
if (player is null) return;
player.Username = "EmberFox";
Console.WriteLine(player.Username);
context.SaveChanges();
```

<div v-click="1" class="mt-2">

- `Find` henter spilleren. Contexten holder nu styr på det indlæste objekt.

</div>
<div v-click="2">

- Vi ændrer `Username` i hukommelsen. Konsollen læser værdien direkte fra objektet.

</div>
<div v-click="3">

- `SaveChanges()` får EF Core til at generere og sende en parametriseret `UPDATE`.

</div>
</div>
<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg px-3">

| Ved `PlayerID = 1` | `Username` |
| --- | --- |
| Konsoloutput | EmberFox |
| SQLite før `SaveChanges()` | Ember |
| SQLite efter `SaveChanges()` | EmberFox |

</div>
</div>

---
layout: default
---

# Change Tracking

- `DbContext` holder styr på de objekter, den har hentet, og kan registrere, hvilke værdier vi ændrer inden `SaveChanges()`.

| Trin | Player-objekt i C# | Række i SQLite |
| --- | --- | --- |
| `Find(playerId)` | Ember | Ember |
| `player.Username = "EmberFox"` | EmberFox | Ember |
| `context.SaveChanges()` | EmberFox | EmberFox |

- I eksemplet er spilleren allerede hentet af den context, der gemmer. Derfor er det nok at ændre `Username` og kalde `SaveChanges()`.

---
layout: default
---

# Ændr spilleren og en af hendes karakterer

- I samme context henter vi spilleren og hendes karakterer. Derefter ændrer vi begge navne og gemmer én gang.

```csharp {all|1-4|5-8|9}
long playerId = 1;
Player? player = context.Player
    .Include(player => player.Characters)
    .FirstOrDefault(player => player.PlayerID == playerId);
Character? arin = player?.Characters.Find(character => character.CharacterID == 1);
if (player is null || arin is null) return;
player.Username = "EmberRaven";
arin.Name = "ArinStorm";
context.SaveChanges();
```

<div v-click="1">

- `Include` henter de relaterede karakterer, som vi så tidligere.

</div>
<div v-click="2">

- `Find` på listen `Characters` finder karakteren i hukommelsen. Vi ændrer ét felt på hvert objekt.

</div>
<div v-click="3">

- Ét kald til `SaveChanges()` gemmer begge ændringer.

</div>

---
layout: default
---

# Ét SaveChanges · to UPDATE-kommandoer

- EF Core finder begge ændrede objekter, genererer SQL med parametre og sender kommandoerne til SQLite. Her er tilsvarende SQL for selve opdateringerne.

<div class="grid grid-cols-[1.35fr_1fr] gap-3 mt-2 items-start text-sm">
<div>

**SQL · det SQLite udfører**

```sql
UPDATE Player
SET Username = @username
WHERE PlayerID = @playerId;

UPDATE Character
SET Name = @name
WHERE CharacterID = @characterId;
```

</div>
<div>

**C# · det vi skriver efter opslaget**

```csharp
player.Username = "EmberRaven";
arin.Name = "ArinStorm";
context.SaveChanges();
```

- ID’erne kommer fra de indlæste objekter. De nye navne bliver værdierne til SQL-parametrene.

</div>
</div>

- EF Core kører begge `UPDATE`-kommandoer i én transaction. Den gennemføres først, når begge er lykkedes. Fejler én, rulles begge ændringer tilbage.

---
layout: default
---

# Hvad hvis én ændring fejler?

- Vi omdøber Ember og Arin. Brugernavnet `Frost` er allerede taget, så SQLite afviser ændringen.

<div class="grid grid-cols-[1.4fr_1fr] gap-3 mt-2 items-start text-sm">
<div class="min-w-0 [&_.slidev-code]:text-[12px]">

```csharp
player.Username = "Frost";
arin.Name = "ArinStorm";

try
{
    context.SaveChanges();
}
catch (DbUpdateException)
{
    Console.WriteLine("Ændringerne kunne ikke gemmes.");
}
```

</div>
<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg px-2">

**Ét `SaveChanges()` er atomisk**

- SQLite ruller begge ændringer tilbage. Objekterne beholder deres nye værdier i C#.
- Fang evt. `DbUpdateConcurrencyException` først, hvis en slettet række skal håndteres særskilt.

</div>
</div>

- **Standard:** Saml ændringer, der skal lykkes sammen, i ét `SaveChanges()`. EF Core styrer transactionen.
- **Mere kontrol:** Brug `BeginTransaction()` og `Commit()` til fx at samle flere gemninger. [Fordybelse om transactions](https://learn.microsoft.com/en-us/ef/core/saving/transactions#controlling-transactions)

<!--
I demoen håndterer EF Core transactionen. Hvis vi selv starter en
transaction, kalder vi SaveChanges inde i den og Commit, når alle
operationer er lykkedes.
-->

---
layout: default
---

# Hvordan finder vi karakterer på mindst level 2?

- Vi har allerede hentet Ember og hendes karakterer. Hvilke elementer fra `player.Characters` opfylder betingelsen `Level >= 2`?

<div class="grid grid-cols-[1.4fr_1fr] gap-3 mt-2 items-start text-sm">
<div>

```csharp {all|2-4|5-6}
var experiencedCharacters = new List<Character>();
foreach (Character character in player.Characters)
{
    if (character.Level >= 2)
        experiencedCharacters.Add(character);
}
```

<div v-click="1">

- For hver karakter tester vi, om `Level` er mindst 2.

</div>
<div v-click="2">

- Hvis testen er sand, tilføjer vi karakteren til resultatlisten. Vi får Bera og Cato.

</div>
</div>
<div class="bg-blue-900/20 border border-blue-400/60 rounded-lg px-3">

**Før filtrering · `player.Characters`**

| CharacterID | Name | Level |
| --- | --- | --- |
| 1 | Arin | 1 |
| 2 | Bera | 2 |
| 3 | Cato | 3 |

</div>
</div>

---
layout: default
---

# Hvad er LINQ?

- **LINQ** står for *Language Integrated Query*. Det er en måde at skrive forespørgsler i C# med metoder til fx filtrering, sortering og valg af felter.

<div class="grid grid-cols-2 gap-3 mt-4 items-start text-sm">
<div class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-3">

**En liste i C#**

`player.Characters` indeholder objekter, vi allerede har hentet. LINQ gennemløber dem i hukommelsen.

</div>
<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-3">

**Et DbSet i EF Core**

`context.Character` er udgangspunktet for en databaseforespørgsel. Når EF Core kan oversætte vores LINQ-udtryk til SQL, kan databasen fx filtrere rækkerne, før de sendes tilbage.

</div>
</div>

---
layout: default
---

# Et lambdaudtryk beskriver testen

- I løkken var `character` den karakter, vi kiggede på, og `character.Level >= 2` var testen. Et **lambdaudtryk** samler de to dele, så vi kan give testen til en metode.

```csharp
character => character.Level >= 2
```

| Del | Sådan læser vi den |
| --- | --- |
| `character` | Parameteren. Her får den én `Character` ad gangen. |
| `=>` | Adskiller parameteren fra det udtryk, der beregner svaret. |
| `character.Level >= 2` | Udtrykket giver `true` for fx Bera (level 2) og `false` for Arin (level 1). |

- Navnet `character` vælger vi selv. C# udleder typen fra listen, når vi giver udtrykket til `Where`.

---
layout: default
---

# LINQ · fra en liste til et resultat

- Begge eksempler bruger de samme karakterer og den samme test. Resultatet er **Bera og Cato**.

<div class="grid grid-cols-2 gap-3 mt-2 items-start text-sm [&_.slidev-code]:text-[12px]">
<div>

**Med `foreach` og `if`**

```csharp
var experiencedCharacters = new List<Character>();
foreach (Character character in player.Characters)
{
    if (character.Level >= 2)
        experiencedCharacters.Add(character);
}
```

</div>
<div>

**Med LINQ**

```csharp {all|2|3}
List<Character> experiencedCharacters = player.Characters
    .Where(character => character.Level >= 2)
    .ToList();
```

<div v-click="1">

- `Where` sætter filteret op. Kun de elementer, hvor testen giver `true`, kommer med.

</div>
<div v-click="2">

- `ToList()` gennemløber resultatet og samler **Bera og Cato** i en ny liste.

</div>
</div>
</div>

---
layout: default
---

# Sortér resultatet, og vælg hvad der skal med

- Vi kan kæde metoderne sammen. Det kaldes **method chaining**. Her bruger hvert kald resultatet fra det forrige.

```csharp {all|2-3|4-5}
List<string> names = player.Characters
    .Where(character => character.Level >= 2)
    .OrderByDescending(character => character.Level)
    .Select(character => character.Name)
    .ToList();
```

<div v-click="1">

- Vi beholder Bera og Cato og sorterer med højeste level først. `OrderBy` sorterer stigende, og `OrderByDescending` sorterer faldende.

</div>
<div v-click="2">

- `Select` vælger navnet fra hvert objekt. Resultatet er nu listen **Cato, Bera** af typen `List<string>`.

</div>

---
layout: default
---

# Vælg den operation, der giver det ønskede svar

| Spørgsmål til Embers karakterliste | C# | Resultat |
| --- | --- | --- |
| Findes der en karakter på level 2 eller højere? | `Any(c => c.Level >= 2)` | `true` |
| Hvor mange opfylder betingelsen? | `Count(c => c.Level >= 2)` | `2` |
| Hvem er den første på listen, der opfylder betingelsen? | `FirstOrDefault(c => c.Level >= 2)` | Bera, hvis listen har rækkefølgen Arin, Bera, Cato |
| Hvem opfylder betingelsen? | `Where(c => c.Level >= 2).ToList()` | Bera og Cato |

- Ved et opslag i databasen skal vi sortere eksplicit, hvis rækkefølgen eller betydningen af »første« er vigtig.

- [Flere LINQ-metoder · Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/linq/standard-query-operators/)

---
layout: default
---

# Den samme forespørgsel kan køre i databasen

<div class="grid grid-cols-[1.4fr_1fr] gap-3 mt-2 items-start text-sm">
<div class="min-w-0 [&_.slidev-code]:text-[12px]">

```csharp {all|1-5|7-8}
var query = context.Character
    .Where(character => character.PlayerID == 1
        && character.Level >= 2)
    .OrderByDescending(character => character.Level)
    .Select(character => character.Name);

Console.WriteLine(query.ToQueryString());
List<string> names = query.ToList();
```

</div>
<div class="min-w-0 [&_.slidev-code]:text-[12px]">

**Tilsvarende SQL**

```sql
SELECT Name
FROM Character
WHERE PlayerID = 1 AND Level >= 2
ORDER BY Level DESC
```

</div>
</div>
<div v-click="1">

- Forespørgslen starter på et `DbSet`. EF Core kan oversætte filter, sortering og valg af kolonne til SQL.

</div>
<div v-click="2">

- `ToQueryString()` viser SQL'en. Når vi kalder `ToList()` til sidst, filtrerer og sorterer SQLite og sender kun de valgte navne tilbage: **Cato, Bera**. Kalder vi `ToList()` først, henter vi alle karakterrækker, og C# skal selv filtrere og sortere.

</div>

---
layout: default
---

# GetPlayerById · ADO.NET og EF Core

<div class="grid grid-cols-[1.25fr_1fr] gap-3 items-start text-sm">
<div class="min-w-0 [&_.slidev-code]:text-[11px] [&_.slidev-code]:leading-tight">

**SqlitePlayerRepository.cs · dag 2**

```csharp
public Player? GetPlayerById(long id)
{
    using var connection = new SqliteConnection(connectionString);
    connection.Open();
    using var command = connection.CreateCommand();
    command.CommandText = """
        SELECT PlayerID, Username, Email, CreatedDate
        FROM Player
        WHERE PlayerID = @id;
        """;
    command.Parameters.AddWithValue("@id", id);
    using var reader = command.ExecuteReader();
    if (reader.Read())
    {
        return ReadPlayer(reader);
    }
    return null;
}
```

- Vi åbner forbindelsen, skriver SQL og mapper rækken med `ReadPlayer`.

</div>
<div class="min-w-0 [&_.slidev-code]:text-[12px]">

**EfPlayerRepository.cs · dag 3**

```csharp
public Player? GetPlayerById(long id)
{
    using var context = new RealmQuestContext();
    return context.Player.Find(id);
}
```

- EF Core håndterer forbindelsen, SQL og mapping. Repositoriet frigiver contexten efter opslaget.
- Brug én kortlivet context pr. logisk handling. Flere repository-kald kan dele den, hvis de indgår i samme handling. [Microsoft Learn · DbContext-levetid](https://learn.microsoft.com/en-us/ef/core/dbcontext-configuration/#the-dbcontext-lifetime)
- `Program.cs` bruger samme metode gennem interfacet.

</div>
</div>

---
layout: default
---

# Samme kaldested, to måder at hente data på

```mermaid {scale: 0.8}
classDiagram
    direction LR
    class IPlayerRepository {
        <<interface>>
    }
    Program ..> IPlayerRepository
    SqlitePlayerRepository ..|> IPlayerRepository
    EfPlayerRepository ..|> IPlayerRepository
    EfPlayerRepository ..> RealmQuestContext
    RealmQuestContext --|> DbContext
    SqlitePlayerRepository ..> SqliteConnection
```

- Programmet kalder `IPlayerRepository`. Ved opstart vælger vi implementationen.
- ADO.NET bruger `SqliteConnection` direkte. EF Core bruger `RealmQuestContext`.
- `DbSet` giver adgang til data. `DbContext` samler ændringer til én gemning som en **Unit of Work**.

---
layout: default
---

# To repository-kald · to contexts

| Hvor? | Hvad sker der med spilleren? |
| --- | --- |
| **Context A** · `GetPlayerById(id)` | Henter og tracker spilleren. Metoden returnerer objektet og frigiver contexten. |
| **Program.cs** | Ændrer den returnerede spillers `Username`. Objektet findes stadig i hukommelsen. |
| **Context B** · `UpdatePlayer(player)` | Finder rækken igen og tracker det nye objekt. Kopiér `Username` og `Email` til det, og kald `SaveChanges()`. |

- En ny context kender kun de objekter, den selv er sat til at tracke. Derfor overfører `UpdatePlayer` værdierne, før den gemmer.

---
layout: default
---

# Øvelse 1 · Skift dataadgangen til EF Core

- Fortsæt med repository-løsningen fra **øvelse 2 på dag 2**. Genbrug `RealmQuest.db` og de fælles `Player`- og `Character`-modeller. Behold `Player.Characters`, og tilføj `Character.PlayerID` som vist i relationsafsnittet.
- Lav `EfPlayerRepository` med `RealmQuestContext`. Implementér alle seks metoder i den eksisterende `IPlayerRepository`-kontrakt med samme signaturer og adfærd som `SqlitePlayerRepository`.

**Repositories/IPlayerRepository.cs · kontrakten fra dag 2**

```csharp
public interface IPlayerRepository
{
    List<Player> GetAllPlayers();
    Player? GetPlayerById(long id);
    Player? GetPlayerWithCharacters(long playerId);
    long CreatePlayer(Player player);
    bool UpdatePlayer(Player player);
    bool DeletePlayer(long id);
}
```

---
layout: default
---

# Øvelse 1 · Bevar adfærden fra dag 2

<div class="text-sm [&_td]:py-1 [&_th]:py-1">

| Metode | Hvad skal EF Core-versionen gøre? |
| --- | --- |
| `GetAllPlayers` | Bevar rækkefølgen fra ADO.NET-versionen. |
| `GetPlayerById` | Hent én spiller eller returnér `null`. |
| `GetPlayerWithCharacters` | Hent spilleren med karaktererne. |
| `CreatePlayer` | Registrér med `Add`, gem, og aflæs det nye `PlayerID`. |
| `UpdatePlayer` | Find spilleren, overfør `Username` og `Email`, og gem. |
| `DeletePlayer` | Registrér med `Remove`, og gem. Ukendt ID giver `false`. |

</div>

- `SaveChanges()` udfører ændringerne. Test oprettelse og sletning med en testspiller i begge implementationer.

---
layout: default
---

# Øvelse 1 · Hent spilleren med karaktererne

- Implementér `GetPlayerWithCharacters` i `Repositories/EfPlayerRepository.cs`. Brug en kortlivet context, `Include` og et opslag på spiller-ID. Bevar rækkefølgen fra dag 2 ved at sortere karaktererne efter `CharacterID`.

| Slå op på | Forventet resultat |
| --- | --- |
| ID `1` | Ember med Arin, Bera og Cato |
| ID `5` | Idle med en tom karakterliste |
| ID `-1` | `null` |

- Kør de samme opslag med ADO.NET og EF Core. Vis, hvor EF Core overtager arbejdet med at læse og mappe karaktererne.

---
layout: default
---

# Øvelse 1 · Opdatér spilleren og skift implementation

- Hent Ember, og ændr spillerens `Username` i `Program.cs`. Lav et nyt opslag, og kontrollér, at den gamle værdi stadig står i databasen.
- Implementér `UpdatePlayer` i EF Core-repositoriet. Find den eksisterende spiller i en ny context. Returnér `false` ved ukendt ID. Overfør `Username` og `Email` som i dag 2, gem med `SaveChanges()`, og returnér `true`, når gemningen lykkes.
- Kontrollér med et nyt databaseopslag, at navnet er gemt. Gendan det oprindelige navn, før I gentager scenariet med den anden implementation.

**Program.cs · skift ved opstart**

```csharp
IPlayerRepository players = new EfPlayerRepository();
// IPlayerRepository players = new SqlitePlayerRepository(connectionString);
```

- Skift mellem startlinjerne, og kør samme kode til opslag, opdatering og kontrol. Forklar, hvilket objekt EF Core tracker i opdateringen.

---
layout: section
---

# Fra database til model og tilbage

Database First, Code First og scaffolding

---
layout: default
---

# Hvad starter vi med?

<div class="grid grid-cols-2 gap-3 mt-4 items-start text-sm">
<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg px-3 py-2">

**Database First**

<div class="grid grid-cols-[1fr_auto_1fr] items-center gap-2 text-center font-mono my-3">
<div class="rounded border border-purple-400 bg-purple-900/40 px-2 py-2">SQLite<br>RealmQuest.db</div>
<div class="text-xl" aria-hidden="true">→</div>
<div class="rounded border border-blue-400 bg-blue-900/40 px-2 py-2">C#-model<br>Player, Character</div>
</div>

Tabellerne i `RealmQuest.db` fandtes allerede. Vi skrev vores EF Core-model, så den passede til databasen.

</div>
<div class="bg-blue-900/20 border border-blue-400/60 rounded-lg px-3 py-2">

**Code First**

<div class="grid grid-cols-[1fr_auto_1fr] items-center gap-2 text-center font-mono my-3">
<div class="rounded border border-blue-400 bg-blue-900/40 px-2 py-2">C#-model<br>Player, Character</div>
<div class="text-xl" aria-hidden="true">→</div>
<div class="rounded border border-purple-400 bg-purple-900/40 px-2 py-2">SQLite<br>Player, Character</div>
</div>

Vi starter med at definere modellen i C#. EF Core kan bruge den til at oprette og ændre databaseskemaet med migrations.

</div>
</div>

- Vi har allerede prøvet Database First med manuel mapping. Hvor meget af den mapping kunne vi have fået fra databaseskemaet?

---
layout: default
---

# RealmQuest kender allerede relationen

<div class="grid grid-cols-2 gap-3 mt-4 items-start text-sm">
<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg px-3 py-2">

**SQLite · strukturen er allerede beskrevet**

| Tabel | Kolonne | Rolle |
| --- | --- | --- |
| `Player` | `PlayerID` | Primary key |
| `Character` | `CharacterID` | Primary key |
| `Character` | `PlayerID` | Foreign key til `Player.PlayerID` |

</div>
<div class="bg-blue-900/20 border border-blue-400/60 rounded-lg px-3 py-2">

**C# · det vi skrev i `Player.cs`**

```csharp
public List<Character> Characters { get; set; }
    = new();
```

I C# bruger vi samlingen til at gå fra én spiller til flere karakterer.

</div>
</div>

- En foreign key i SQLite giver EF Core information nok til at udlede én-til-mange-relationen, når modellen genereres.

---
layout: default
---

# Scaffolding · generér en model fra databasen

- **Scaffolding** er EF Cores værktøj til at læse et eksisterende databaseskema og generere C#-kode. At udlede modellen fra skemaet kaldes **reverse engineering**.

<div class="grid grid-cols-2 gap-3 mt-4 items-start text-sm">
<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg px-3 py-2">

**Input · `RealmQuest.db`**

- Tabeller og kolonner
- Primary keys og foreign keys

</div>
<div class="bg-teal-900/20 border border-teal-400/60 rounded-lg px-3 py-2">

**Output · genereret C#**

- Entity-klasser med properties og navigationer
- En `DbContext` med `DbSet`-properties og mapping

</div>
</div>

- Databaseskemaet beskriver dataene. Vi vælger stadig selv, hvilke metoder vores repositories skal tilbyde, og hvilke regler programmet skal følge.

---
layout: default
---

# Demo · scaffold RealmQuest i Visual Studio

- I et separat consoleprojekt installerer vi `Microsoft.EntityFrameworkCore.Sqlite` og `Microsoft.EntityFrameworkCore.Tools`. Vi vælger projektet som **Default project** i **Package Manager Console**.

```powershell
$database = 'Data Source=C:\Demo\RealmQuest.db;Mode=ReadWrite'
$provider = 'Microsoft.EntityFrameworkCore.Sqlite'
Scaffold-DbContext $database $provider -OutputDir Models `
    -Context RealmQuestContext -NoOnConfiguring
```

- Stien peger på den eksisterende databasefil. `-OutputDir Models` lægger de genererede filer i `Models`.
- `-NoOnConfiguring` er valgfri. Uden den genererer værktøjet også `OnConfiguring` med forbindelsesstrengen fra kommandoen.

---
layout: default
---

# Hvad fik vi ud af RealmQuest.db?

<div class="grid grid-cols-2 gap-3 mt-3 items-start text-sm">
<div>

**Genereret · udsnit af `Models/`**

```text
Models/
├── RealmQuestContext.cs
├── Player.cs
├── Character.cs
├── CharacterQuest.cs
├── Quest.cs
└── fem andre entity-klasser
```

</div>
<div>

**Genereret · udsnit af `Player.cs`**

```csharp
public int PlayerId { get; set; }
public DateOnly CreatedDate { get; set; }

public virtual ICollection<Character> Characters
    { get; set; } = new List<Character>();
```

</div>
</div>

- Vi genkender `Characters`. Den genererede model bruger `int PlayerId` og `DateOnly CreatedDate`. Repository-modellen bruger `long PlayerID` og `string CreatedDate`.

---
layout: default
---

# Den genererede relation kan læses begge veje

<div class="grid grid-cols-2 gap-3 mt-4 items-start text-sm">
<div>

**Player.cs · én spiller har flere karakterer**

```csharp
public virtual ICollection<Character> Characters
    { get; set; } = new List<Character>();
```

</div>
<div>

**Character.cs · hver karakter har én spiller**

```csharp
public int PlayerId { get; set; }
public virtual Player Player { get; set; } = null!;
```

</div>
</div>

- `PlayerId` er foreign key. `Player` og `Characters` er navigation properties på hver sin side af relationen.

---
layout: default
---

# Den genererede context beskriver relationen

**Udsnit af `OnModelCreating` for `Character`**

```csharp {all|1-2|4-6}
entity.ToTable("Character");
entity.Property(e => e.PlayerId).HasColumnName("PlayerID");

entity.HasOne(d => d.Player).WithMany(p => p.Characters)
    .HasForeignKey(d => d.PlayerId)
    .OnDelete(DeleteBehavior.ClientSetNull);
```

<div v-click="1">

- `PlayerId` er propertyens navn i C#. `HasColumnName("PlayerID")` peger på kolonnen i SQLite.

</div>
<div v-click="2">

- `HasOne` og `WithMany` beskriver den samme én-til-mange-relation, vi skrev manuelt. `HasForeignKey` udpeger den foreign key, der bruges på `Character`.

</div>

- **Conventions** udleder mapping fra navnene. **Data Annotations** beskriver den med attributter på klasserne. **Fluent API** beskriver den med metodekald i `OnModelCreating`.

---
layout: default
---

# Hvor meget af skemaet har vi brug for?

- Scaffolding tager udgangspunkt i det valgte databaseskema. Når vi tager hele RealmQuest med, får vi også navigationer til de relationer, som vores aktuelle opgave aldrig bruger.

| Model | Hvad indeholder den? |
| --- | --- |
| Genereret `Character` | Navigationer til `Player`, `CharacterItems`, `CharacterQuests`, `Guild` og `GuildMembership`. |
| Vores spilleropslag | Vi går fra `Player` til `Characters`. Det er den eneste navigation, opslaget bruger. |

- Navigationerne gør relationerne tilgængelige. Når vi fx bruger `Include(player => player.Characters)`, vælger vi, hvilke relaterede data opslaget henter.
- Brug de genererede entities direkte, tilpas modellen, eller map til separate klasser, hvis applikationen har brug for en anden model.
- Repositories, services og forretningsregler er stadig vores ansvar.

---
layout: section
---

# Code First og migrations

Det kendte filmeksempel fra tidligere i forløbet

---
layout: default
---

# Det filmskema, vi vil oprette

- Vi genbruger den lille IMDb-model fra starten. **Krav → konceptuel model → logisk model → fysisk skema.** Vi designer stadig entiteter, nøgler, kardinalitet og normalisering. EF Core omsætter vores C#-model til et fysisk skema.

```mermaid {scale: 0.48}
erDiagram
    direction LR
    Director ||--o{ Movie : directs
    Movie ||--o{ MovieActor : has
    Actor ||--o{ MovieActor : appears_in
    Director {
        int DirectorID PK
        string Name
        date BirthDate
    }
    Movie {
        int MovieID PK
        string Title
        int ReleaseYear
        int Runtime
        int DirectorID FK
    }
    Actor {
        int ActorID PK
        string Name
        date BirthDate
    }
    MovieActor {
        int MovieID PK, FK
        int ActorID PK, FK
        string Role
    }
```

---
layout: default
---

# C# · Director og Movie

<div class="grid grid-cols-[1fr_auto_1fr] items-center gap-2 mt-2 text-xs">
<div class="rounded border border-blue-400/60 bg-blue-900/20 px-2 py-1"><strong>Director</strong> · <code>DirectorID</code> (PK)</div>
<div class="text-blue-300 font-semibold">1 ───── 0..*</div>
<div class="rounded border border-blue-400/60 bg-blue-900/20 px-2 py-1"><strong>Movie</strong> · <code>MovieID</code> (PK) · <code>DirectorID</code> (FK)</div>
</div>

<div class="grid grid-cols-2 gap-3 mt-2 text-sm [&_.slidev-code]:text-[12px]">
<div>

**Director.cs**

```csharp
public class Director
{
    public int DirectorID { get; set; }
    public string Name { get; set; } = "";
    public DateOnly BirthDate { get; set; }

    public List<Movie> Movies { get; set; } = new();
}
```

</div>
<div>

**Movie.cs**

```csharp
public class Movie
{
    public int MovieID { get; set; }
    public string Title { get; set; } = "";
    public int ReleaseYear { get; set; }
    public int Runtime { get; set; }

    public int DirectorID { get; set; }
    public Director Director { get; set; } = null!;
    public List<MovieActor> MovieActors { get; set; } = new();
}
```

</div>
</div>

- Hver film har én instruktør. En instruktør kan have nul eller flere film. `MovieActors` fører videre til filmens rolleliste.

---
layout: default
---

# C# · Actor og MovieActor

<div class="grid grid-cols-[1fr_auto_1.7fr_auto_1fr] items-center gap-2 mt-2 text-xs">
<div class="rounded border border-blue-400/60 bg-blue-900/20 px-2 py-1"><strong>Actor</strong> · <code>ActorID</code> (PK)</div>
<div class="text-blue-300 font-semibold">1 ── 0..*</div>
<div class="rounded border border-purple-400/60 bg-purple-900/20 px-2 py-1"><strong>MovieActor</strong><br><code>ActorID</code> + <code>MovieID</code> (PK, FK)<br><code>Role</code></div>
<div class="text-blue-300 font-semibold">0..* ── 1</div>
<div class="rounded border border-blue-400/60 bg-blue-900/20 px-2 py-1"><strong>Movie</strong> · <code>MovieID</code> (PK)</div>
</div>

<div class="grid grid-cols-2 gap-3 mt-2 text-sm [&_.slidev-code]:text-[12px]">
<div>

**Actor.cs**

```csharp
public class Actor
{
    public int ActorID { get; set; }
    public string Name { get; set; } = "";
    public DateOnly BirthDate { get; set; }

    public List<MovieActor> MovieActors { get; set; } = new();
}
```

</div>
<div>

**MovieActor.cs**

```csharp
public class MovieActor
{
    public int MovieID { get; set; }
    public int ActorID { get; set; }
    public string Role { get; set; } = "";

    public Movie Movie { get; set; } = null!;
    public Actor Actor { get; set; } = null!;
}
```

</div>
</div>

- Hver `MovieActor` peger på én film via `MovieID` og én skuespiller via `ActorID`. Tilsammen danner de en mange-til-mange-relation mellem film og skuespillere. `Role` hører til forbindelsen.

---
layout: default
---

# MovieContext samler modellen

<div class="grid grid-cols-[1.4fr_1fr] gap-3 mt-2 items-start text-sm">
<div class="min-w-0 [&_.slidev-code]:text-[11px]">

```csharp {all|3-6|8-11|13-18}
public class MovieContext : DbContext
{
    public DbSet<Director> Director => Set<Director>();
    public DbSet<Movie> Movie => Set<Movie>();
    public DbSet<Actor> Actor => Set<Actor>();
    public DbSet<MovieActor> MovieActor => Set<MovieActor>();

    protected override void OnConfiguring(
        DbContextOptionsBuilder options)
        => options.UseSqlite(
            "Data Source=Movies.db;Mode=ReadWriteCreate");

    protected override void OnModelCreating(
        ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<MovieActor>()
            .HasKey(role => new { role.MovieID, role.ActorID });
    }
}
```

</div>
<div class="min-w-0">
<div v-click="1">

- De fire `DbSet`-navne matcher tabellerne i diagrammet.

</div>
<div v-click="2">

- `UseSqlite` vælger databasefilen og åbningstilstanden.

</div>
<div v-click="3">

- `HasKey` angiver den sammensatte nøgle på `MovieActor`. Conventions klarer de øvrige nøgler og relationer.
- Vi kan også tilføje faste startdata med `HasData` i `OnModelCreating`. Denne demo opretter et tomt katalog.

</div>
</div>
</div>

---
layout: default
---

# EF Core opretter databasen fra modellen

- I Visual Studios **Package Manager Console** bruger vi EF Core-værktøjerne til at oprette og anvende den første migration.

```powershell {all|1|2}
Add-Migration InitialCreate
Update-Database
```

<div v-click="1">

- `Add-Migration` genererer C#-koden til ændringen ud fra modellerne og `MovieContext`.

</div>
<div v-click="2">

- `Update-Database` anvender migrationen. EF Core genererer den DDL, SQLite skal bruge, og opretter tabellerne i `Movies.db`.

- **Resultat:** `Director`, `Movie`, `Actor` og `MovieActor` er nu oprettet. EF Core registrerer migrationen i `__EFMigrationsHistory`.

</div>

---
layout: default
---

# Fra genereret migration til SQLite

<div class="grid grid-cols-2 gap-3 mt-2 text-sm [&_.slidev-code]:text-[12px]">
<div>

**InitialCreate · uddrag af `Up`**

```csharp
migrationBuilder.CreateTable(
    name: "Director",
    columns: table => new
    {
        DirectorID = table.Column<int>(
            type: "INTEGER", nullable: false)
            .Annotation("Sqlite:Autoincrement", true),
        Name = table.Column<string>(
            type: "TEXT", nullable: false),
        BirthDate = table.Column<DateOnly>(
            type: "TEXT", nullable: false)
    },
    constraints: table =>
        table.PrimaryKey("PK_Director", x => x.DirectorID));
```

</div>
<div>

**SQLite · den tilsvarende DDL**

```sql
CREATE TABLE "Director" (
    "DirectorID" INTEGER NOT NULL
        CONSTRAINT "PK_Director"
        PRIMARY KEY AUTOINCREMENT,
    "Name" TEXT NOT NULL,
    "BirthDate" TEXT NOT NULL
);
```

- `Add-Migration` opretter C#-koden til venstre. Først når vi kører `Update-Database`, anvender EF Core ændringen i SQLite.

</div>
</div>

---
layout: default
---

# Gem en film, vi skal bevare

- Den første migration har oprettet tabellerne. Nu indsætter vi *Jaws*, så vi har data før den næste skemaændring.

```csharp
using var context = new MovieContext();
var movie = new Movie
{
    Title = "Jaws",
    ReleaseYear = 1975,
    Runtime = 124,
    Director = new Director
    {
        Name = "Steven Spielberg",
        BirthDate = new DateOnly(1946, 12, 18)
    }
};
context.Movie.Add(movie);
context.SaveChanges();
```

- EF Core indsætter både instruktøren og filmen og sætter filmens foreign key. SQLite har nu en rigtig filmrække, vi skal bevare.

---
layout: default
---

# Hvad hvis den eksisterende database skal ændres?

- Vi skrev modellerne i C# først, og EF Core oprettede filmskemaet ud fra dem. Det er **Code First**.
- Nu har brugerne gemt film i databasen. Vi opdager en fejl i designet, eller der kommer et nyt krav. Skemaet skal ændres, og de eksisterende data skal med videre.

<div class="grid grid-cols-[1fr_auto_1fr] items-center gap-3 mt-4 text-sm">
<div class="rounded border border-purple-400/60 bg-purple-900/20 p-3"><strong>Før</strong><br>Eksisterende skema med gemte film</div>
<div class="text-xl" aria-hidden="true">→</div>
<div class="rounded border border-blue-400/60 bg-blue-900/20 p-3"><strong>Efter</strong><br>Ændret skema med de samme film</div>
</div>

- En **databasemigration** flytter databasen fra én version til en anden. Opgaven opstår også, når vi bruger ADO.NET og selv skriver ændringerne i SQL.

---
layout: default
---

# Hvad overtager EF Core?

- Med ADO.NET kan vi selv skrive og køre et versionsstyret SQL-script. Med EF Core kan vi generere en migration ud fra forskellen mellem den tidligere og den nuværende C#-model.
- Vi gennemgår stadig ændringen, afprøver den med eksisterende data og angiver selv, hvordan data skal flyttes eller udfyldes.
- Filmkataloget skal nu kunne vise en films originale titel. Vi vælger den enkle strategi med en valgfri kolonne.

---
layout: default
---

# Når modellen ændrer sig efter første version

- Kataloget skal nu kunne vise en films originale titel. Vi tilføjer en valgfri property i `Movie.cs`, så eksisterende film stadig kan læses.

<div class="grid grid-cols-2 gap-3 mt-2 items-start text-sm">
<div>

**Movie.cs · ny property**

```csharp
public string? OriginalTitle { get; set; }
```

</div>
<div>

**Package Manager Console**

```powershell
Add-Migration AddOriginalTitle
Update-Database
```

</div>
</div>

- `Add-Migration` sammenligner den aktuelle EF Core-model med den tidligere **model snapshot** i projektet. `Update-Database` anvender migrationer, der endnu ikke er kørt på databasen.

---
layout: default
---

# Hvad gør migrationen ved de eksisterende film?

<div class="grid grid-cols-2 gap-3 mt-2 items-start text-sm">
<div>

**Genereret C# · migrationens `Up`**

```csharp
migrationBuilder.AddColumn<string>(
    name: "OriginalTitle",
    table: "Movie",
    type: "TEXT",
    nullable: true);
```

- Når vi kører `Update-Database`, omsætter EF Core ændringen til en `ALTER TABLE` og registrerer migrationen i `__EFMigrationsHistory`.

</div>
<div>

**SQLite før**

| Title |
| --- |
| Jaws |

**SQLite efter**

| Title | OriginalTitle |
| --- | --- |
| Jaws | `NULL` |

</div>
</div>

- Vi valgte en valgfri kolonne, så den eksisterende film kan bevares, selv om vi endnu mangler dens originale titel.

---
layout: default
---

# Vælg strategi ud fra ændringen

| Ændring | Mulig strategi |
| --- | --- |
| Tilføj en valgfri kolonne | Tilføj den direkte. Eksisterende rækker kan have `NULL` i den nye kolonne. |
| Gør en ny kolonne obligatorisk | Tilføj den som valgfri, udfyld den for eksisterende rækker, og gør den derefter obligatorisk. |
| Flyt data til en ny tabel, fx ved normalisering | Tilføj den nye struktur, flyt og kontrollér dataene, og fjern først derefter de gamle felter. |

- Hvis flere versioner af programmet kører samtidig, skal begge kunne bruge databasen under overgangen. Behold fx den gamle kolonne, indtil alle bruger den nye.

---
layout: default
---

# Før, under og efter en migration

| Trin | Hvad gør vi? |
| --- | --- |
| **Før** | Gem ændringen som et versionsstyret script. Afprøv det på en kopi med eksisterende data, og aftal, hvordan vi kommer tilbage til en fungerende tilstand. |
| **Under** | Tag backup. Anvend ændringerne i rækkefølge. Brug en transaction, hvis databasen understøtter det for de relevante ændringer. |
| **Efter** | Kontrollér både data og program. I filmkataloget skal de eksisterende film stadig kunne findes med deres instruktører og roller. |

- En transaction kan rulle ændringer tilbage under kørslen. Hvis migrationen allerede er gennemført, afhænger vejen tilbage af ændringen. Vi kan fx rette fremad eller gendanne en backup efter en aftalt plan.

---
layout: default
---

# Hvad starter projektet med?

| Database First · RealmQuest | Code First · filmkataloget |
| --- | --- |
| Databasen findes allerede. | Vi har et design og starter med C#-modellen. |
| Vi tilpasser modellen til skemaet eller genererer den med scaffolding. | Vi anvender migrations til at oprette og videreudvikle skemaet. |

- Udgangspunktet afgør, hvilken arbejdsgang der passer. I begge tilfælde skal C#-modellen og databaseskemaet stemme overens.

---
layout: section
---

# Hvad vinder vi med en ORM, og hvad koster det?

---
layout: default
---

# Mindre databasekode i C# · stadig arbejde i databasen

| Vi får | Vi skal stadig vurdere |
| --- | --- |
| EF Core genererer SQL og mapper rækker til objekter. | Hvilken SQL bliver kørt? Hvor mange rækker og kolonner henter vi? |
| Vi kan hente relaterede data med `Include`. | Hvilke relationer har vi brug for, og hvor mange opslag bliver der kørt? |
| Change Tracking finder ændringer til `SaveChanges()`. | Skal vi gemme ændringer, eller skal vi kun vise resultatet? |

- En ORM kan spare kode og give ekstra arbejde med at oprette og tracke objekter. Med ADO.NET kan vi styre SQL'en og mappingen direkte. I de næste eksempler ser vi, hvordan vores valg ændrer arbejdet i både C# og SQLite.

---
layout: default
---

# Samme opslag · med og uden tracking

- Begge opslag henter Ember og hendes karakterer. Vi kører hvert eksempel i en ny context.

<div class="grid grid-cols-2 gap-3 mt-2 items-start text-sm [&_.slidev-code]:text-[12px]">
<div>

**Standard · med tracking**

```csharp
var player = context.Player
    .Include(player => player.Characters)
    .FirstOrDefault(player => player.PlayerID == 1);
```

- Hvis vi ændrer `player.Username`, kan `SaveChanges()` i samme context gemme ændringen.

</div>
<div>

**Med `AsNoTracking()`**

```csharp
var player = context.Player
    .AsNoTracking()
    .Include(player => player.Characters)
    .FirstOrDefault(player => player.PlayerID == 1);
```

- Vi får de samme data. Hvis vi ændrer `player.Username`, opdager `SaveChanges()` det ikke, fordi contexten ikke tracker spilleren.

</div>
</div>

- Brug `AsNoTracking()`, når resultatet fx kun skal vises.

---
layout: default
---

# Når vi kun skal vise questens titel og status

- Vi hentede tidligere Arin med `Include` og `ThenInclude`. Til en liste på skærmen skal vi kun bruge titel og status fra hvert questforløb.

```csharp {all|1-2|3-7|9-10}
var query = context.Set<CharacterQuest>()
    .Where(characterQuest => characterQuest.CharacterID == 1)
    .Select(characterQuest => new
    {
        Title = characterQuest.Quest.Title,
        characterQuest.Status
    });

Console.WriteLine(query.ToQueryString());
var quests = query.ToList();
```

<div v-click="1" class="text-sm">

- `Where` finder questforløbene for Arin (`CharacterID = 1`).

</div>
<div v-click="2" class="text-sm">

- `Select` vælger kun titel og status for hvert forløb. Det kaldes **projection**.

</div>
<div v-click="3" class="text-sm">

- `ToQueryString()` viser SQL'en. `ToList()` udfører forespørgslen og giver de værdier, vi vil vise.

</div>

---
layout: default
---

# Hvad sender SQLite tilbage?

<div class="grid grid-cols-2 gap-3 mt-2 items-start text-sm">
<div>

**Tilsvarende SQL · titel og status**

```sql
SELECT q.Title, cq.Status
FROM CharacterQuest AS cq
JOIN Quest AS q
    ON q.QuestCode = cq.QuestCode
WHERE cq.CharacterID = 1;
```

</div>
<div>

| Title | Status |
| --- | --- |
| Forest Patrol | Completed |
| Forest Rescue | InProgress |

</div>
</div>

- Med `Include` hentede vi Arin med en samling af questforløb og quests. Med `Select` får vi en liste med kun titel og status.
- Her indeholder resultatet kun værdier. Der er ingen entity-objekter, som EF Core skal tracke.

---
layout: default
---

# N+1 · Hvor mange opslag laver vi?

- Vi vil vise alle spillere og deres karakterer. Hvad sker der, hvis vi lægger karakteropslaget inde i en løkke?

| Fremgangsmåde | Databasearbejdet |
| --- | --- |
| Hent spillere, og slå karaktererne op i en løkke | Ét opslag efter spillere + ét pr. spiller. Ved 10 spillere bliver det **11 opslag**. |
| Hent spillere med `Include(player => player.Characters)` | Med en enkelt forespørgsel kan SQLite hente de nødvendige rækker samlet. |

- N+1 kan opstå med både ADO.NET og EF Core. En stor JOIN kan til gengæld gentage spillerdata for mange rækker. Undersøg antallet af opslag og mængden af data.

---
layout: default
---

# Hvornår vælger vi ADO.NET eller EF Core?

| | ADO.NET | EF Core |
| --- | --- | --- |
| **Udvikling** | Vi skriver SQL og mapper selv. | LINQ, automatisk mapping og relationer kan spare udviklingstid. |
| **Kørsel** | Vi styrer kommandoer og mapping direkte. | Oversættelse, oprettelse af objekter og tracking kan koste ekstra. |
| **Vedligeholdelse** | Vi vedligeholder SQL, mapping og skemaændringer. | Models og migrations kan samle ændringerne. Vi skal stadig gennemgå SQL og migrations. |

- Brug `ToQueryString()` til at undersøge EF Cores SQL. Ved behov kan vi også bruge SQL direkte i EF Core.
- Vælg ud fra de faktiske opslag, datamængder og projektets behov. Mindre C#-kode betyder ikke nødvendigvis mindre arbejde i databasen.

---
layout: section
---

# Perspektivering

Databasernes muligheder, datamodeller og større systemer

---
layout: default
clicks: 4
---

# Hvordan finder SQLite Embers karakterer?

```sql
SELECT Name FROM Character WHERE PlayerID = 1;
```

- SQL beskriver, hvilke data vi vil have. SQLite vælger, hvordan opslaget udføres.

<CharacterIndexDiagram mode="scan" :step="$clicks" />

<div class="text-sm">

- **Table scan:** Uden et egnet index kan SQLite undersøge hele tabellen. Hvor meget arbejde bliver det ved en million rækker? Rækkefølgen her er konstrueret for at vise opslaget.

</div>

---
layout: default
clicks: 2
---

# Hvordan hjælper et index på PlayerID?

- Et **index** er adskilt fra tabellen. Hver entry her har en værdi af `PlayerID` og en henvisning til én række.

<CharacterIndexDiagram mode="index" :step="$clicks" />

<div class="text-sm">

- SQLite kan navigere gennem indexets **B-tree** til `PlayerID = 1` og følge matchene til Arin, Bera og Cato. Figuren viser de sorterede entries i forenklet form.

</div>

---
layout: default
---

# Hvem håndterer indexet?

<div class="grid grid-cols-2 gap-3 items-start text-sm">
<div>

**Vi vælger ud fra vores opslag**

```sql
CREATE INDEX IX_Character_PlayerID
ON Character(PlayerID);
```

- SQL-opslaget og C#-koden kan bruges som før.

</div>
<div>

**SQLite vedligeholder strukturen**

- SQLite bygger indexet, holder det ajour og vælger, om opslaget skal bruge det.
- På en kopi af RealmQuest viste `EXPLAIN QUERY PLAN` først `SCAN Character` og derefter `SEARCH Character USING INDEX IX_Character_PlayerID`.

</div>
</div>

<div class="text-sm">

- `INTEGER PRIMARY KEY` giver effektiv adgang. SQLite opretter normalt indexes til `UNIQUE`, mens en foreign key alene ikke opretter et index på den refererende kolonne.
- Ved Code First kan EF Core definere foreign key-indexes via conventions og oprette dem med migrations. Vi kan også vælge flere med Fluent API.
- Relevante opslag kan blive hurtigere. Indexes bruger plads og koster arbejde, når vi skriver data.

</div>

---
layout: default
---

# Views · Giv questopslaget et navn

- Questoversigten og spillerprofilen skal begge vise titel og status. Vi har allerede skrevet den JOIN, der kombinerer de to tabeller.

<RelationalFeatureDiagram mode="view" />

- Et **view** gemmer forespørgslen. Hvis vi gemmer `Completed` for `Q002` i `CharacterQuest`, viser næste opslag i viewet den nye status. Vi skal kun ændre data i den underliggende tabel.

---
layout: default
---

# Samme questopslag fra flere steder

<div class="grid grid-cols-2 gap-3 items-start text-sm">
<div>

**Definér viewet én gang**

```sql
CREATE VIEW CharacterQuestSummary AS
SELECT cq.CharacterID, q.Title, cq.Status
FROM CharacterQuest AS cq
JOIN Quest AS q ON q.QuestCode = cq.QuestCode;
```

</div>
<div>

**Brug det til Arins questliste**

```sql
SELECT Title, Status
FROM CharacterQuestSummary
WHERE CharacterID = 1;
```

| Title | Status |
| --- | --- |
| Forest Patrol | Completed |
| Forest Rescue | InProgress |

</div>
</div>

- `CREATE VIEW` gemmer forespørgslen som en del af databaseskemaet. Begge dele af applikationen kan bruge den samme JOIN gennem viewets navn.
- Et almindeligt SQLite-view giver genbrug af SQL. SQLite udfører stadig forespørgslen ved opslag, så et view giver i sig selv ingen garanti for bedre performance.

---
layout: default
---

# Triggers · Bevar Arins statushistorik

- I den nuværende database overskriver et statusskift den gamle status. Forestil jer, at vi tilføjer en historiktabel, så vi kan se, at *Forest Rescue* gik fra `InProgress` til `Completed`.

<RelationalFeatureDiagram mode="trigger" />

- Programmet udfører sin `UPDATE`. SQLite aktiverer triggeren og skriver historikrækken, også hvis ændringen kommer fra et andet program.
- Reglen kan dermed ligge ét sted i databasen. Det betyder også, at vi skal kende triggeren for at forstå alt, hvad en ændring gør.

---
layout: default
---

# Hvor skal reglen om statushistorik ligge?

- `CREATE TRIGGER` gemmer reglen i databaseskemaet. Her har vi først tilføjet historiktabellen `QuestStatusHistory`.

<div class="grid grid-cols-[1.25fr_1fr] gap-3 items-start text-sm">
<div class="min-w-0 [&_.slidev-code]:text-[12px]">

```sql
CREATE TRIGGER LogQuestStatus
AFTER UPDATE OF Status ON CharacterQuest
FOR EACH ROW
WHEN OLD.Status <> NEW.Status
BEGIN
    INSERT INTO QuestStatusHistory (
        CharacterID, QuestCode, OldStatus, NewStatus
    )
    VALUES (
        NEW.CharacterID, NEW.QuestCode,
        OLD.Status, NEW.Status
    );
END;
```

</div>
<div>

**I databasen · Trigger**

- Alle programmer, der ændrer status i tabellen, får samme historik. Adfærden skal findes i databaseskemaet.

**I C# · Applikationslogik**

- Opdatering og logning er synlige i samme kode. Alle kaldesteder skal bruge den regel, og begge ændringer bør gemmes i samme transaction.

</div>
</div>

- Vælg ét sted med ansvar for den samme historikregel, så et statusskift logges én gang.

---
layout: default
---

# Stored Procedures · Hvor udføres salget?

- På dag 2 stod salgskommandoerne i repositoriet. I et DBMS med Stored Procedures kan repositoriet kalde en procedure med de samme trin.

<RelationalFeatureDiagram mode="procedure" />

- Et view læses, en trigger aktiveres automatisk, og en procedure kaldes eksplicit. PostgreSQL har Stored Procedures. SQLite understøtter triggers og views.
- Proceduren samler databasearbejdet. En transaction skal stadig sikre, at inventory og gold ændres sammen.

---
layout: default
---

# PostgreSQL · Kald en Stored Procedure

<div class="grid grid-cols-[1.4fr_1fr] gap-3 items-start text-sm">
<div class="min-w-0 [&_.slidev-code]:text-[12px]">

```sql
CREATE PROCEDURE SellItem(character_id int, item_id int)
LANGUAGE plpgsql AS $$
BEGIN
    UPDATE CharacterItem SET Quantity = Quantity - 1
    WHERE CharacterID = character_id
      AND ItemID = item_id AND Quantity >= 2;
    IF NOT FOUND THEN
        RAISE EXCEPTION 'Item cannot be sold';
    END IF;

    UPDATE Character
    SET Gold = Gold + (
        SELECT SellPrice FROM ItemType WHERE ItemID = item_id
    )
    WHERE CharacterID = character_id;
END;
$$;
```

</div>
<div>

- `CREATE PROCEDURE` gemmer koden i PostgreSQL. Her bruger eksemplet de kendte RealmQuest-tabeller og forudsætter deres foreign keys.
- Programmet kalder proceduren med et karakter-ID og et item-ID.

```sql
BEGIN;
CALL SellItem(1, 1);
COMMIT;
```

- Hvis salget fejler, rulles transactionen tilbage med `ROLLBACK`.

</div>
</div>

---
layout: default
---

# Tabeller passer til RealmQuest. Hvad passer til andre behov?

- Gennem forløbet har vi organiseret data i tabeller og brugt SQL til at kombinere dem. Det passer fx til inventory, hvor spillere kan have mange items, og det samme item kan findes hos mange spillere.
- Andre opgaver har andre adgangsmønstre. Hvilket af de her opslag laver programmet oftest?

| Behov i spillet | En datamodel, der passer til opslaget |
| --- | --- |
| Vis hele spillerprofilen med karakterer | **Document** · læs en samlet profil. |
| Find en session, når vi kender dens nøgle | **Key-value** · slå nøglen op og få værdien. |
| Find venner gennem flere forbindelser | **Graph** · følg relationer mellem spillere. |

- **NoSQL** er en samlebetegnelse for flere databasetyper. De tre næste eksempler viser, hvad vi får ud af at organisere data forskelligt.

---
layout: default
---

# Document · Hent hele Embers profil

- Profilskærmen viser næsten altid Ember sammen med Arin, Bera og Cato. En document database som MongoDB kan gemme dem som ét dokument med indlejrede karakterer.

<AlternativeDataDiagram mode="document" />

- En samlet profil kan læses direkte. Hvis vi ofte søger efter eller ændrer karakterer på tværs af spillere, skal vi også designe og indeksere til de opslag. Så kan separate dokumenter eller tabeller passe bedre.

---
layout: default
---

# Key-value · Find den session, vi allerede kender

- Spilserveren kender nøglen `session:ember`. Den skal bruge sessionens spiller-ID og det område, spilleren befinder sig i.

<AlternativeDataDiagram mode="key-value" />

- Tænk på et `Dictionary`: En kendt nøgle giver en værdi. Når en key-value store kører på en server, kan flere programmer eller maskiner slå op i den samme samling over netværket.
- En key-value store kan gemme værdier på disk. I Redis afhænger persistence af opsætningen. Vil vi finde alle sessioner i **Forest**, skal vi organisere data til det opslag.

---
layout: default
---

# Graph · Hvem er forbundet gennem fælles venner?

- Venneforslag skal finde spillere to forbindelser væk. Vi følger relationerne fra Ember via Frost til Moon.

<AlternativeDataDiagram mode="graph" />

- I en graph database som Neo4j er spillere **nodes**, og venskaber er **relationships**. Databasen er designet til at følge dem direkte fra node til node, fx **Ember → Frost → Moon**.
- I en relationel database kan vi også finde venner gennem flere led, fx med en forbindelsestabel og JOINs. Graph-modellen er især relevant, når den type opslag fylder meget i applikationen.

---
layout: default
---

# Hvilke opslag skal jeres database gøre nemme?

| Datamodel | Organiserer data som | Kan passe til |
| --- | --- | --- |
| **Relational** | Tabeller, rækker og nøgler | Kombinér spillere, inventory og itempriser på flere måder. |
| **Document** | Dokumenter med felter og indlejrede værdier | Hent en hel spillerprofil samlet. |
| **Key-value** | Nøgler med tilhørende værdier | Find sessionen for en kendt nøgle. |
| **Graph** | Nodes og relationships | Følg venskaber gennem flere led. |

- Valget afhænger af dataene og de vigtigste opslag. Struktur, constraints og transactions afhænger af det konkrete DBMS.

---
layout: default
---

# Embedded Database · SQLite ligger i applikationen

- Når RealmQuest henter en spiller, går kaldet gennem vores repository, videre til ADO.NET eller EF Core og derfra til SQLite.

<DatabaseArchitectureDiagram mode="embedded" />

- SQLite Engine kører i applikationens proces og håndterer SQL, constraints og transactions. Engine læser og skriver `RealmQuest.db` på disken. Det kræver ingen separat databaseserver.

---
layout: default
---

# Client-server Database · DBMS'et får sin egen proces

<DatabaseArchitectureDiagram mode="server" />

- PostgreSQL håndterer databasefilerne. Applikationen sender forespørgsler gennem en forbindelse. Processerne kan køre på samme computer eller på forskellige computere.
- ADO.NET og EF Core bruger providers. Ved et skift fra SQLite skal vi også kontrollere connection string, SQL, datatyper og skema.

---
layout: default
---

# Flere applikationer · ét fælles datasæt

- Forestil jer et RealmQuest-administrationsværktøj og andre interne programmer, der skal læse og opdatere fælles profiler.

<DatabaseArchitectureDiagram mode="shared" />

- Databaseserveren håndterer forbindelserne. Transactions og constraints gælder fortsat, når flere arbejder med de samme data. SQLite kan også håndtere flere forbindelser. Her er forskellen, at et separat DBMS modtager forespørgslerne.

---
layout: default
---

# Singleplayer · Hvornår læser og gemmer spillet?

<DatabaseArchitectureDiagram mode="runtime" />

- Ved karaktervalg indlæser MonoGame fx inventory, gold og questforløb. Under `Update` og `Draw` arbejder spillet med C#-objekter i hukommelsen.
- Ved fx et item-salg eller et checkpoint gemmer vi via repositoryet. Game Loop behøver derfor ingen databaseoperation for hver frame.

---
layout: default
---

# Multiplayer · Hvem kontrollerer salget?

- Tænk, hvis hver Game Client selv kunne opdatere sit inventory og gold i den fælles database. Hvem kontrollerer, at spilleren ejer det item, der bliver solgt?

<DatabaseArchitectureDiagram mode="direct" />

- Klienterne får direkte databaseadgang og skal håndtere credentials. En ændret klient med skriverettigheder kan forsøge at gå uden om de regler, der kun ligger i klientkoden. Constraints og transactions dækker ikke nødvendigvis alle spillets regler.

---
layout: default
---

# Multiplayer · Game Server håndhæver reglerne

<DatabaseArchitectureDiagram mode="game-server" />

- Klienten anmoder om `SellItem(itemId)`. Serveren identificerer spilleren, kontrollerer ejerskab og antal og finder salgsprisen.
- Serverens repository gemmer inventory og gold i én transaction og returnerer udfaldet. Databaseadgang og credentials bliver på serversiden. Game Server kan også bruge SQLite, hvis projektet passer til det.

---
layout: section
---

# Øvelse 2 · Achievement System

Code First og migrations

<div class="mx-auto mt-4 max-w-[640px] text-base">

Byg et lille achievement-system som en .NET 10-konsolapplikation med EF Core 10 og SQLite. En spiller kan opnå flere achievements, men kun hvert achievement én gang. Gem også tidspunktet.

1. **Opret databasen** ud fra den logiske datamodel med Code First.
2. **Gem eksempeldata**, og vis, hvem der har opnået hvilke achievements.
3. **Tilføj points** med en migration, og kontrollér, at de gamle data stadig findes.
4. **Beregn og vis** spillernes samlede score med LINQ.

</div>

---
layout: default
---

# Øvelse 2 · Del 1 · Opret databasen

<AchievementExerciseDiagram mode="model" />

- `PlayerAchievement` forbinder `Player` og `Achievement` i en many-to-many-relation. De to ID’er udgør tilsammen dens primary key.
- Installér `Microsoft.EntityFrameworkCore.Sqlite` og `Microsoft.EntityFrameworkCore.Tools` i version 10. Implementér klasser, navigation properties og en `DbContext` med den sammensatte nøgle.
- Generér og anvend `InitialCreate`. Kontrollér de tre tabeller, primary keys og foreign keys i DB Browser.

---
layout: default
---

# Øvelse 2 · Del 2 · Gem eksempeldata

<div class="grid grid-cols-2 gap-3 items-start text-sm">
<div class="border-l-2 border-purple-400 pl-3">

**Achievement · kataloget**

| Achievement | Description |
| --- | --- |
| First Steps | Complete the tutorial |
| Treasure Hunter | Find a hidden treasure |
| Dragon Slayer | Defeat a dragon |
| Explorer | Discover five areas |

</div>
<div class="border-l-2 border-teal-400 pl-3">

**PlayerAchievement · hvem har opnået hvad?**

| Player | Opnåede achievements |
| --- | --- |
| Ember | First Steps, Treasure Hunter, Dragon Slayer |
| Frost | First Steps, Explorer |
| Shadow | First Steps |

</div>
</div>

- Opret de tre spillere, fire achievements og seks forbindelser i EF Core. Vælg selv værdier til `UnlockedAt`.
- Knyt hver `PlayerAchievement` til de `Player`- og `Achievement`-objekter, I har oprettet, via navigation properties. Fx forbinder én post **Ember** med **First Steps**.
- Kald `SaveChanges()`. EF Core bruger de ID’er, databasen tildeler, til at gemme forbindelserne.

---
layout: default
---

# Øvelse 2 · Del 2 · Kontrollér data med LINQ

| Forespørgsel | Forventet resultat |
| --- | --- |
| Hvilke achievements har Ember opnået? | First Steps, Treasure Hunter og Dragon Slayer |
| Hvem har opnået First Steps? | Ember, Frost og Shadow |
| Hvor mange achievements har hver spiller? | Ember: 3 · Frost: 2 · Shadow: 1 |

- Brug navigation properties og vælg selv, om du vil hente relaterede objekter med `Include` og `ThenInclude` eller forme resultatet med `Select`.

---
layout: default
---

# Øvelse 2 · Del 3 · Tilføj achievement points

- Hvert achievement skal have et heltal som pointværdi. Udvid den eksisterende database og bevar alle rækker.

<AchievementExerciseDiagram mode="migration" />

- Tilføj `Points` i C# og generér en migration. Undersøg, hvad der giver eksisterende rækker en gyldig værdi i den nye `NOT NULL`-kolonne. `0` er acceptabel som midlertidig værdi.
- Anvend migrationen. Kontrollér kolonnen i DB Browser, og tjek, at de tre spillere, fire achievements og seks forbindelser stadig findes.

---
layout: default
---

# Øvelse 2 · Del 4 · Beregn hver spillers score

<div class="grid grid-cols-2 gap-3 items-start text-sm">
<div>

| Achievement | Points |
| --- | ---: |
| First Steps | 10 |
| Treasure Hunter | 25 |
| Dragon Slayer | 100 |
| Explorer | 50 |

</div>
<div>

| Player | Forventet score |
| --- | ---: |
| Ember | 135 |
| Frost | 60 |
| Shadow | 10 |

</div>
</div>

- Opdatér pointværdierne med EF Core. Beregn summen for hver spiller med LINQ, og sortér efter score i faldende rækkefølge.
- Scoren er en beregnet værdi og skal kun vises. Kør til sidst de tre oprindelige forespørgsler igen.

---
layout: default
---

# Øvelse 2 · Ekstraopgave · Scaffolding

<AchievementExerciseDiagram mode="scaffolding" />

- Scaffold den færdige SQLite-database i et separat konsolprojekt, så de oprindelige klasser bevares.
- Vælg det separate projekt som **Default project** i Package Manager Console. Installér `Microsoft.EntityFrameworkCore.Sqlite` og `Microsoft.EntityFrameworkCore.Tools` i samme EF Core 10-version. `Tools` trækker `Design` med som afhængighed.
- Brug filnavnet, hvis `Achievements.db` ligger i værktøjets arbejdsmappe. Ellers angiv stien til filen.

```powershell
Scaffold-DbContext "Data Source=Achievements.db" Microsoft.EntityFrameworkCore.Sqlite -OutputDir Models
```

- Sammenlign den genererede model med jeres egen. Find den sammensatte nøgle, navigation properties og mappingen i `OnModelCreating`.
