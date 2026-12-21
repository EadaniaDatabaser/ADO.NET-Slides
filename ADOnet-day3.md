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
ORM og Entity Framework Core
</div>

<div class="text-slate-400 text-lg mt-4">
Dag 3 · Databaseprogrammering på et højere abstraktionsniveau
</div>

<div class="grid grid-cols-3 gap-3 mt-10 text-sm">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold mb-1">Object-Relational Mapping</div>

- Automatisering af databaseprogrammering
- Abstraktionsniveauer og tradeoffs

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold mb-1">Entity Framework Core</div>

- Entity Models og Migrations
- LINQ, CRUD og Relationships
- Integration i applikationer

</div>

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-3">

<div class="text-teal-300 font-semibold mb-1">Perspektivering</div>

- Databasefunktionalitet
- Alternative databasetyper
- Client-Server Architecture

</div>

</div>

</div>

---
layout: default
---

<div class="text-blue-300">

# Den samme spiller i C# og i databasen

</div>

- På dag 1 skrev vi SQL og oversatte rækker til C#-objekter. På dag 2 samlede vi relaterede data og gemte ændringer med Transactions.
- I dag undersøger vi, om en fælles beskrivelse af sammenhængen mellem objekter og tabeller kan genbruges på tværs af opslag og ændringer.

<div class="grid grid-cols-2 gap-3 mt-2 items-start">

<div class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2 text-sm">

<div class="text-blue-300 font-semibold mb-1">Applikationen</div>

- Viser en spillerprofil.
- Viser spillerens karakterer.
- Gemmer et ændret profilnavn.

</div>

<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2 text-sm">

<div class="text-purple-300 font-semibold mb-1">Databasen</div>

- Gemmer profiloplysninger i `Player`.
- Forbinder `Character` med `PlayerID`.
- Opdaterer profilnavnet i den relevante række.

</div>

</div>

- Når vi tilføjer et profilfelt, hvilke af de tre handlinger skal kende sammenhængen mellem den nye kolonne og den nye property?

---
layout: default
clicks: 1
---

<div class="text-blue-300">

# Hvorfor gentager vi mappingen?

</div>

- JOIN-resultatet gentager Ember. I C# skal én `Player` have begge karakterer.

<div class="grid grid-cols-[1.3fr_auto_1fr] gap-2 mt-2 items-start text-sm">

<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2">

<div class="text-purple-300 font-semibold mb-2">Relationelt Result Set</div>

| PlayerID | Username | CharacterID | Name |
|---|---|---|---|
| <span v-mark.circle.blue="1">1</span> | Ember | 1 | <span v-mark.underline.purple="1">Arin</span> |
| <span v-mark.circle.blue="1">1</span> | Ember | 2 | <span v-mark.underline.purple="1">Bera</span> |

</div>

<div class="self-center text-slate-400 text-xl">→</div>

<div class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2">

<div class="text-blue-300 font-semibold mb-2">Object Graph</div>

<div class="font-mono text-sm">
<div>Player <span v-mark.circle.blue="1">1</span> · Ember</div>
<div class="ml-3 text-purple-300">Characters</div>
<div class="ml-6">├─ <span v-mark.underline.purple="1">Arin</span></div>
<div class="ml-6">└─ <span v-mark.underline.purple="1">Bera</span></div>
</div>

</div>

</div>

<div class="mt-2 bg-slate-800/60 border border-slate-600 rounded-lg p-2 text-sm">

<div class="text-amber-300 font-semibold mb-1">Object-Relational Impedance Mismatch</div>

- Databasen forbinder rækker med nøgler. C# forbinder objekter med referencer og samlinger.
- Ved et nyt profilfelt skal SELECT, mapping og UPDATE stadig passe sammen. Kunne flere operationer bruge den samme beskrivelse af modellen?

</div>

---
layout: default
---

<div class="text-blue-300">

# Hvad kan en ORM overtage?

</div>

- **Object-Relational Mapping** er at beskrive sammenhængen mellem en objektmodel og en relationel database. Fx at `Player` svarer til en tabel, `Username` til en kolonne, og `PlayerID` forbinder en spiller med dens karakterer.
- Et **ORM-framework** bruger modellen til at oversætte mellem objekter og databasen på tværs af opslag og opdateringer.

<div class="flex items-center justify-center gap-2 mt-3 text-sm">

<div class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2 text-blue-300">C# · forespørgsel og objekter</div>
<div class="text-teal-300">→</div>
<div class="bg-teal-900/20 border border-teal-400/60 rounded-lg p-2 text-teal-300">ORM · bruger den konfigurerede model</div>
<div class="text-teal-300">→</div>
<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2 text-purple-300">Database · SQL og rækker</div>

</div>

<div class="grid grid-cols-3 gap-3 mt-2 items-start">

<div class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2 text-sm">

<div class="text-blue-300 font-semibold mb-1">Læs data</div>

- En ORM kan danne parameteriseret SQL fra en forespørgsel og mappe resultatet til objekter og de relationer, vi beder om.

</div>

<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2 text-sm">

<div class="text-purple-300 font-semibold mb-1">Gem ændringer</div>

- Et framework med Change Tracking kan registrere ændringer på objekterne og danne SQL, når vi beder om at gemme.

</div>

<div class="bg-teal-900/20 border border-teal-400/60 rounded-lg p-2 text-sm">

<div class="text-teal-300 font-semibold mb-1">Opdatér schemaet</div>

- Nogle frameworks kan danne Migrations ud fra ændringer i modellen. Udvikleren skal stadig gennemgå og anvende dem.

</div>

</div>

- Vi designer stadig datamodellen, vælger hvilke data der skal hentes, beslutter hvornår ændringer gemmes og vurderer, om forespørgslerne passer til opgaven.

---
layout: default
---

<div class="text-blue-300">

# To værktøjer med forskellige roller

</div>

- Vi kan lade et værktøj hjælpe med en del af arbejdet eller give det en model, det kan bruge ved både opslag og gemning.

<div class="grid grid-cols-2 gap-3 mt-2 items-start">

<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2 text-sm">

<div class="text-purple-300 font-semibold mb-1">Dapper · Micro-ORM</div>

- Et lille bibliotek til databaseadgang i .NET. Vi giver det den SQL, vi vil køre. Det binder parametre og mapper resultatrækker til C#-objekter.
- Ved opslaget på Ember styrer vi stadig selv, hvordan JOIN-rækkerne samles til én spiller med karakterer.

</div>

<div class="bg-teal-900/20 border border-teal-400/60 rounded-lg p-2 text-sm">

<div class="text-teal-300 font-semibold mb-1">Entity Framework Core · ORM-framework</div>

- Et framework til .NET, der bruger en model af objekter, tabeller og relationer. Det kan oversætte forespørgsler til SQL og bruge modellen til at læse og gemme data.
- Ved opslaget på Ember angiver vi, om vi vil have karaktererne med. EF Core kan opbygge spillerens samling ud fra modellen.

</div>

</div>

- Dapper er med som sammenligning. Vi bruger EF Core i dagens kode og øvelser.

---
layout: default
---

<div class="text-blue-300">

# Samme opslag med ADO.NET, Dapper og EF Core

</div>

- Opgaven er den samme i alle tre tilfælde. Find Ember ud fra spillerens ID, og giv applikationen en `Player`.

<div class="mt-3 text-sm">

| Trin | ADO.NET | Dapper · Micro-ORM | EF Core · ORM |
|---|---|---|---|
| Find spilleren | Vi skriver `SELECT` og binder spillerens ID. | Vi skriver samme `SELECT`. Dapper binder ID’et. | Vi skriver et opslag i C#. EF Core oversætter det til SQL. |
| Dan en `Player` | Vi læser rækken og kalder `MapPlayer`. | Dapper mapper rækken til en `Player`. | EF Core mapper rækken ud fra den konfigurerede model. |

</div>

<div class="mt-2 bg-slate-800/60 border border-slate-600 rounded-lg p-2 text-sm">

- Dapper kan hjælpe, når vi vil beholde vores SQL og slippe for at skrive mappingen af hver række. EF Core kan genbruge modellen til både opslag og gemning, men vi skal forstå konfigurationen og kunne vurdere det SQL, der bliver udført.

</div>

---
layout: default
---

<div class="text-blue-300">

# Opret projektet i Visual Studio

</div>

- Vi starter i et tomt konsolprojekt, ligesom på dag 1.

<div class="grid grid-cols-2 gap-3 mt-2 text-sm items-start">

<div class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2">

<div class="text-blue-300 font-semibold mb-1">1. Opret konsolprojektet</div>

- Vælg **Create a new project** og skabelonen **Console App** til C#.
- Navngiv projektet `RealmQuestEfDemo`, vælg **.NET 10.0**, og tryk **Create**.

</div>

<div class="bg-teal-900/20 border border-teal-400/60 rounded-lg p-2">

<div class="text-teal-300 font-semibold mb-1">2. Installér SQLite-pakken</div>

- Vælg projektet i **Solution Explorer**, og åbn **Project → Manage NuGet Packages**.
- Søg efter `Microsoft.EntityFrameworkCore.Sqlite` under **Browse**. Vælg **10.0.0** i dette eksempel, og tryk **Install**.
- Se pakken under **Dependencies → Packages**.

</div>

</div>

- Pakken tilføjer EF Core og SQLite-provideren. Provideren er den del, der får EF Core til at arbejde med SQLite.

---
layout: default
---

<div class="text-blue-300">

# Fra Player-klasse til Entity

</div>

- Tilføj klassen `Player.cs` via **Add → Class**. En **Entity** er en C#-type, som EF Core kan læse eller gemme via sin model.

<div class="grid grid-cols-[1.05fr_1fr] gap-2 mt-1 items-start text-xs">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|4,7-8|9-11}
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

[Table("Player")]
public class Player
{
    [Key]
    public long PlayerID { get; set; }
    public string Username { get; set; } = "";
    public string Email { get; set; } = "";
    public string CreatedDate { get; set; } = "";
}
```

</div>

<div class="grid gap-1">

<div class="bg-slate-800/60 border border-slate-600 rounded-lg p-2 text-xs">

<div class="text-purple-300 font-semibold mb-1">SQLite-tabel · <span v-mark.underline.blue="1">Player</span></div>

<div class="grid grid-cols-[1fr_auto_1.2fr] gap-x-2 gap-y-1 font-mono">
<div class="font-semibold">Kolonne</div><div class="font-semibold">Type</div><div class="font-semibold">Eksempel</div>
<div><span v-mark.underline.purple="1">PlayerID (PK)</span></div><div>INTEGER</div><div>1</div>
<div><span v-mark.underline.teal="2">Username</span></div><div>TEXT</div><div>Ember</div>
<div>Email</div><div>TEXT</div><div>ember@example.com</div>
<div>CreatedDate</div><div>TEXT</div><div>2027-01-15</div>
</div>

</div>

<div v-click="1" class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2">

- `[Table("Player")]` angiver tabellen. `[Key]` markerer primary key. Begge attributter kommer fra de to `using`-linjer.

</div>

<div v-click="2" class="bg-teal-900/20 border border-teal-400/60 rounded-lg p-2">

- Properties mappes til kolonner med samme navn. En række svarer til ét `Player`-objekt.

</div>

</div>

</div>

---
layout: default
---

<div class="text-blue-300">

# Konfigurér RealmQuestContext

</div>

- Tilføj `RealmQuestContext.cs` via **Add → Class**. Vi angiver, hvilken SQLite-fil modellen skal bruge.

<div class="grid grid-cols-[1.4fr_1fr] gap-3 mt-2 items-start text-sm">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|1-5|10-11|12}
using Microsoft.EntityFrameworkCore;

public class RealmQuestContext : DbContext
{
    public DbSet<Player> Players => Set<Player>();

    protected override void OnConfiguring(
        DbContextOptionsBuilder options)
    {
        string path = Path.Combine(
            Directory.GetCurrentDirectory(), "RealmQuestCodeFirst.db");
        options.UseSqlite($"Data Source={path}");
    }
}
```

</div>

<div class="grid gap-2">

<div v-click="1" class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2">

- Klassen arver fra `DbContext`. `DbSet<Player>` giver adgang til spillerne i modellen.

</div>

<div v-click="2" class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2">

- `Path.Combine` sætter filnavnet sammen med programmets arbejdsmappe. Vi vælger projektmappen, så filen ligger ved siden af `.csproj`.

</div>

<div v-click="3" class="bg-teal-900/20 border border-teal-400/60 rounded-lg p-2">

- EF Core kalder `OnConfiguring`. `UseSqlite` vælger SQLite og bruger den sti, vi lige har bygget, som `Data Source`.

</div>

</div>

</div>

- I Visual Studio skal projektets launch profile have **Working directory** sat til projektmappen med `.csproj`. Åbn indstillingen via **Debug → RealmQuestEfDemo Debug Properties**.

---
layout: default
---

<div class="text-blue-300">

# Code First eller Database First?

</div>

- Forskellen er, hvad vi starter med. Vi kan bruge EF Core i begge tilfælde.

<div class="grid grid-cols-2 gap-3 mt-2 text-sm items-start">

<div class="bg-teal-900/20 border border-teal-400/60 rounded-lg p-2">

<div class="text-teal-300 font-semibold mb-1">Code First · modellen findes først</div>

- `Player` og `RealmQuestContext` beskriver, hvordan tabellen skal se ud.
- EF Core kan oprette tabellen ud fra vores C#-model.

</div>

<div class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2">

<div class="text-blue-300 font-semibold mb-1">Database First · databasen findes først</div>

- Tabeller, kolonner og nøgler er allerede defineret.
- Vi tilpasser C#-modellen til de tabeller, der allerede findes.

</div>

</div>

- Her starter vi med vores C#-klasse og lader EF Core oprette en ny RealmQuest-database.

---
layout: default
---

<div class="text-blue-300">

# Tilføj Ember som faste startdata

</div>

- Tilføj `OnModelCreating` i `RealmQuestContext`, så den nye database starter med Ember.

<div class="grid grid-cols-[1.35fr_1fr] gap-3 mt-2 text-sm items-start">

<div class="min-w-0 [&_.slidev-code]:text-[13px]">

```csharp {all|1-3|4-10}
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Player>().HasData(
        new Player
        {
            PlayerID = 1,
            Username = "Ember",
            Email = "ember@example.com",
            CreatedDate = "2027-01-15"
        });
}
```

</div>

<div class="grid gap-2">

<div v-click="1" class="bg-teal-900/20 border border-teal-400/60 rounded-lg p-2">

- Med `HasData` fortæller vi EF Core, hvilke startdata den skal lægge ind, når den opretter tabellen.

</div>

<div v-click="2" class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2">

- Vi giver Ember ID 1, så vi kan finde spilleren med et opslag bagefter.

</div>

</div>

</div>

---
layout: default
---

<div class="text-blue-300">

# Sørg for, at databasen er klar

</div>

- I `Program.cs` kalder vi `EnsureCreated`, før vi bruger databasen.

```csharp {all|1|2}
using var context = new RealmQuestContext();
context.Database.EnsureCreated();
```

<div class="grid grid-cols-2 gap-3 mt-2 text-sm items-start">

<div v-click="1" class="bg-teal-900/20 border border-teal-400/60 rounded-lg p-2">

<div class="text-teal-300 font-semibold mb-1">Opret contexten</div>

- Den har modellen og stien til `RealmQuestCodeFirst.db` i projektmappen.

</div>

<div v-click="2" class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2">

<div class="text-blue-300 font-semibold mb-1">Gør databasen klar til brug</div>

- **Første gang:** EF Core opretter databasefilen med tabellen `Player` og lægger Ember ind.
- **Næste gang:** Programmet bruger den samme database. `EnsureCreated` overskriver ikke tabellen eller de gemte spillere.

</div>

</div>

- Kør med **Ctrl+F5**, og se Ember i DB Browser. Kør igen, og kontrollér, at der stadig kun er én Ember.

---
layout: default
---

<div class="text-blue-300">

# Kør det første opslag med Find

</div>

- Erstat indholdet i `Program.cs` med koden nedenfor. Kør projektet i Visual Studio med **Ctrl+F5**.

```csharp {all|1-2|3-4|5}
using var context = new RealmQuestContext();
context.Database.EnsureCreated();
long playerId = 1;
Player? player = context.Players.Find(playerId);
Console.WriteLine(player?.Username ?? "Ukendt spiller");
```

<div class="grid grid-cols-3 gap-3 mt-2 text-sm items-start">

<div v-click="1" class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2">

<div class="text-blue-300 font-semibold mb-1">1. Opret en context</div>

- Vi genbruger oprettelsen fra forrige slide. `using var` frigiver contexten, når vi forlader blokken.

</div>

<div v-click="2" class="bg-teal-900/20 border border-teal-400/60 rounded-lg p-2">

<div class="text-teal-300 font-semibold mb-1">2. Slå spilleren op</div>

- `Find` søger på primary key. Variablen `playerId` er en `long`, så den matcher typen på `PlayerID`.

</div>

<div v-click="3" class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2">

<div class="text-purple-300 font-semibold mb-1">3. Vis resultatet</div>

- Prøv at ændre `playerId` til 99. Hvis spilleren mangler, skriver konsollen **Ukendt spiller**.

</div>

</div>

<div class="mt-2 bg-slate-900 border border-slate-600 rounded-lg p-2 text-sm">

<div class="text-slate-400 text-xs">Console Output · playerId = 1</div>
<div class="font-mono text-green-300">Ember</div>

</div>

---
layout: default
---

<div class="text-blue-300">

# Hvad hvis vi allerede har en RealmQuest-database?

</div>

- Før oprettede vi en ny fil med Ember som startdata. Nu har vi en RealmQuest-fil, der allerede indeholder spillere. Vi vil hente en af dem med EF Core.

<div class="grid grid-cols-2 gap-3 mt-2 items-start">

<div class="bg-teal-900/20 border border-teal-400/60 rounded-lg p-2 text-sm">

<div class="text-teal-300 font-semibold mb-1">Ny demodatabase</div>

- Vi skrev `Player`-klassen først. Den beskrev tabellen, som EF Core oprettede.

</div>

<div class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2 text-sm">

<div class="text-blue-300 font-semibold mb-1">Eksisterende RealmQuest-fil</div>

- Tabellen, nøglen og spillerne findes allerede. Vi tjekker i DB Browser, at vores `Player`-klasse passer til tabellen, og vælger et ID fra en af rækkerne.

</div>

</div>

- I vores tilfælde passer den lille model allerede. Næste trin er at pege contexten på den eksisterende fil og genbruge opslaget.

---
layout: default
---

<div class="text-blue-300">

# Brug den eksisterende fil med Find

</div>

- Læg en kopi af `RealmQuest.db` i projektmappen. Brug samme **Working directory** som før.

<div class="grid grid-cols-2 gap-3 mt-2 items-start">

<div class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2 text-sm">

<div class="text-blue-300 font-semibold mb-1">RealmQuestContext.cs · vælg filen</div>

```csharp
string path = Path.Combine(
    Directory.GetCurrentDirectory(), "RealmQuest.db");
options.UseSqlite($"Data Source={path};Mode=ReadOnly");
```

- Erstat stien og `UseSqlite` i `OnConfiguring`. `ReadOnly` åbner filen til læsning.

</div>

<div class="bg-teal-900/20 border border-teal-400/60 rounded-lg p-2 text-sm">

<div class="text-teal-300 font-semibold mb-1">Program.cs · behold opslaget</div>

```csharp
using var context = new RealmQuestContext();
long playerId = 1;
Player? player = context.Players.Find(playerId);
Console.WriteLine(player?.Username ?? "Ukendt spiller");
```

- Brug ID’et fra DB Browser. Fjern `EnsureCreated()`, fordi tabellen findes. Fjern også `HasData` for Ember fra contexten.

</div>

</div>

- Kør programmet, og sammenlign navnet i konsollen med rækken i DB Browser. Det er den eksisterende fils data, vi ser.

---
layout: default
---

<div class="text-blue-300">

# Hvornår giver Scaffolding mening?

</div>

- Forestil jer, at I overtager en database med mange tabeller, men endnu ikke har nogen C#-klasser til den. I kan gennemgå tabeller, kolonner og foreign keys og skrive modellen selv. Det kan være meget arbejde.

<div class="flex items-center justify-center gap-2 mt-3 text-sm">

<div class="bg-purple-900/20 border border-purple-400/60 rounded-lg p-2 text-purple-300">Eksisterende database<br />Tabeller og nøgler</div>
<div class="text-teal-300">→</div>
<div class="bg-teal-900/20 border border-teal-400/60 rounded-lg p-2 text-teal-300">Scaffolding<br />EF Core læser strukturen</div>
<div class="text-teal-300">→</div>
<div class="bg-blue-900/20 border border-blue-400/60 rounded-lg p-2 text-blue-300">C#-kode<br />Entity-klasser og en DbContext</div>

</div>

- **Scaffolding** giver et udkast til modellen, som vi kan gennemgå og tilpasse. Det kopierer ikke spillerne over i kode. Programmet henter dem stadig fra databasen, når det kører.
- Til det lille opslag havde vi allerede `Player` og `RealmQuestContext`. Derfor kunne vi nøjes med at vælge den eksisterende fil.
