<script setup lang="ts">
defineProps<{ mode: 'view' | 'trigger' | 'procedure' }>()
</script>

<template>
  <svg viewBox="0 0 820 225" class="mx-auto block h-[218px] w-full" role="img"
    :aria-label="mode === 'view' ? 'Et view læser fra CharacterQuest og Quest' : mode === 'trigger' ? 'Et statusskift aktiverer en trigger, der skriver historik' : 'Sammenligning af et salg med SQL i repositoriet og i en stored procedure'">
    <defs>
      <marker :id="`relational-arrow-${mode}`" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto">
        <path d="M 0 0 L 10 5 L 0 10 Z" fill="#67e8f9" />
      </marker>
    </defs>
    <g v-if="mode === 'view'" marker-end="url(#relational-arrow-view)">
      <path d="M 224 67 H 238 L 264 100" />
      <path d="M 224 160 H 238 L 264 122" />
      <path d="M 535 111 H 609" />
    </g>
    <g v-if="mode === 'view'">
      <text x="12" y="21" class="label">Tabeller i SQLite</text>
      <rect x="12" y="32" width="212" height="82" rx="8" class="storage" />
      <text x="22" y="51" class="heading">CharacterQuest</text>
      <text x="22" y="70" class="column-label">CharacterID · QuestCode · Status</text>
      <text x="22" y="89">1 · Q001 · Completed</text>
      <text x="22" y="106">1 · Q002 · InProgress</text>
      <rect x="12" y="125" width="212" height="82" rx="8" class="storage" />
      <text x="22" y="144" class="heading">Quest</text>
      <text x="22" y="163" class="column-label">QuestCode · Title</text>
      <text x="22" y="182">Q001 · Forest Patrol</text>
      <text x="22" y="199">Q002 · Forest Rescue</text>
      <path d="M 267 50 H 512 L 535 73 V 168 H 267 Z" class="definition" />
      <path d="M 512 50 V 73 H 535" class="fold" />
      <text x="283" y="80" class="label">View · gemt SQL-definition</text>
      <text x="283" y="108" class="heading">CharacterQuestSummary</text>
      <text x="283" y="137" class="mono">JOIN … ON QuestCode</text>
      <text x="570" y="97" class="label" text-anchor="middle">SELECT</text>
      <rect x="614" y="60" width="194" height="103" rx="8" class="result" />
      <text x="626" y="84" class="heading">View · CharacterID = 1</text>
      <text x="626" y="110">Forest Patrol · Completed</text>
      <text x="626" y="136">Forest Rescue · InProgress</text>
    </g>
    <g v-else-if="mode === 'trigger'">
      <text x="12" y="27" class="heading">Programmet</text>
      <rect x="12" y="45" width="173" height="67" rx="8" class="definition" />
      <text x="23" y="72" class="mono">UPDATE CharacterQuest</text>
      <text x="23" y="96">Arin · Forest Rescue</text>
      <rect x="227" y="12" width="581" height="200" rx="12" class="boundary" />
      <text x="242" y="35" class="label">SQLite</text>
      <path d="M 185 80 H 263" marker-end="url(#relational-arrow-trigger)" />
      <rect x="267" y="47" width="508" height="62" rx="8" class="storage" />
      <text x="281" y="71" class="heading">CharacterQuest · status ændres</text>
      <text x="281" y="94">Før: InProgress</text>
      <text x="523" y="94" class="accent">Efter: Completed</text>
      <path d="M 339 110 V 149 H 481" marker-end="url(#relational-arrow-trigger)" />
      <text x="351" y="140" class="label">Trigger aktiveres</text>
      <rect x="485" y="125" width="290" height="67" rx="8" class="result" />
      <text x="497" y="151" class="heading">QuestStatusHistory · ny række</text>
      <text x="497" y="175">Arin · InProgress → Completed</text>
    </g>
    <g v-else>
      <text x="12" y="23" class="heading">Dag 2 · SQL i repositoriet</text>
      <text x="425" y="23" class="heading">Alternativ · procedure i DBMS'et</text>
      <rect x="12" y="35" width="375" height="111" rx="8" class="boundary" />
      <rect x="425" y="35" width="383" height="62" rx="8" class="boundary" />
      <text x="23" y="56" class="label">C# · Program → Repository</text>
      <text x="436" y="56" class="label">C# · Program → Repository</text>
      <text x="23" y="85">1. Reducér antal i inventory</text>
      <text x="23" y="108">2. Læs SellPrice og læg beløbet til gold</text>
      <text x="23" y="131">Begge kommandoer bruger samme transaction</text>
      <text x="436" y="82" class="mono">CALL SellItem(...)</text>
      <path d="M 193 147 V 171" marker-end="url(#relational-arrow-procedure)" />
      <path d="M 617 98 V 120" marker-end="url(#relational-arrow-procedure)" />
      <rect x="12" y="175" width="375" height="37" rx="8" class="storage" />
      <text x="23" y="199">SQLite udfører kommandoerne</text>
      <rect x="425" y="124" width="383" height="88" rx="8" class="storage" />
      <text x="436" y="147" class="heading">PostgreSQL · Stored Procedure</text>
      <text x="436" y="172">1. Reducér antal i inventory</text>
      <text x="436" y="195">2. Læs SellPrice og læg beløbet til gold</text>
    </g>
  </svg>
</template>

<style scoped>
text { fill: #e2e8f0; font-size: 13px; }
.heading { fill: #bfdbfe; font-size: 16px; font-weight: 700; }
.label, .accent { fill: #67e8f9; font-weight: 650; }
.mono { font-family: monospace; }
.column-label { font-size: 11px; fill: #bfdbfe; }
path { fill: none; stroke: #67e8f9; stroke-width: 2; }
marker path { fill: #67e8f9; }
.boundary { fill: #111c30; stroke: #647aab; stroke-dasharray: 6 4; }
.storage { fill: #211b3c; stroke: #a78bfa; }
.definition { fill: #172d4a; stroke: #60a5fa; }
.fold { stroke: #60a5fa; }
.result { fill: #12363e; stroke: #5eead4; }
</style>
