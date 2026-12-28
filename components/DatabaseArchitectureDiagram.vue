<script setup lang="ts">
type Mode = 'embedded' | 'server' | 'shared' | 'runtime' | 'direct' | 'game-server'
defineProps<{ mode: Mode }>()

const appLayers = ['C# / MonoGame', 'Repository', 'ADO.NET / EF Core']
const serverLayers = ['Network / API', 'Business Logic', 'Repository', 'Data Access · ADO.NET / EF Core']
const actors = ['A', 'B', 'C']
</script>

<template>
  <svg viewBox="0 0 840 285" class="mx-auto block h-[265px] w-full" role="img"
    :aria-label="{
      embedded: 'SQLite Engine ligger i applikationens proces og arbejder med databasefilen.',
      server: 'Applikationen bruger en provider og en databaseforbindelse til en separat PostgreSQL-proces.',
      shared: 'Tre applikationer har hver sin forbindelse til en fælles databaseserver.',
      runtime: 'Load flytter data til hukommelsen, og Save gemmer ændringer fra Game Loop.',
      direct: 'Tre Game Clients tilgår databaseserveren direkte. Det giver klienterne databaseadgang.',
      'game-server': 'Game Clients sender salgsanmodninger til Game Server, som validerer og gemmer via en separat databaseserver.',
    }[mode]">
    <defs>
      <marker :id="`architecture-arrow-${mode}`" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
        <path d="M 0 0 L 10 5 L 0 10 Z" fill="#67e8f9" />
      </marker>
      <marker id="architecture-direct-warning" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto">
        <path d="M 0 0 L 10 5 L 0 10 Z" fill="#fda4af" />
      </marker>
    </defs>
    <g v-if="mode === 'embedded' || mode === 'server'" :marker-end="`url(#architecture-arrow-${mode})`">
      <rect x="30" y="12" width="300" height="257" rx="12" class="boundary" marker-end="none" />
      <text x="49" y="39" class="heading">Applikationens proces</text>
      <g v-for="(layer, i) in appLayers" :key="layer">
        <rect x="58" :y="56 + i * 49" width="244" height="34" rx="7" class="application" marker-end="none" />
        <text x="180" :y="78 + i * 49" text-anchor="middle">{{ layer }}</text>
        <path :d="`M 180 ${90 + i * 49} V ${103 + i * 49}`" class="link" />
      </g>
      <rect x="58" y="203" width="244" height="43" rx="7" :class="mode === 'embedded' ? 'database' : 'application'" marker-end="none" />
      <text x="180" y="230" text-anchor="middle">{{ mode === 'embedded' ? 'SQLite Engine' : 'Database Provider' }}</text>
      <g v-if="mode === 'embedded'">
        <path d="M 302 224 H 545" class="link" />
        <text x="429" y="211" text-anchor="middle" class="label">Læser og skriver på disk</text>
        <path d="M 550 171 H 708 L 743 206 V 259 H 550 Z" class="database" marker-end="none" />
        <path d="M 708 171 V 206 H 743" class="fold" marker-end="none" />
        <text x="569" y="203" class="heading">Databasefil</text>
        <text x="569" y="232">RealmQuest.db</text>
      </g>
      <g v-else>
        <rect x="546" y="75" width="246" height="106" rx="12" class="boundary" marker-end="none" />
        <text x="563" y="102" class="heading">Databaseserverens proces</text>
        <rect x="562" y="116" width="214" height="45" rx="7" class="database" marker-end="none" />
        <text x="669" y="144" text-anchor="middle">PostgreSQL Engine</text>
        <path d="M 302 224 H 424 V 140 H 557" class="link" />
        <text x="341" y="126" class="label">Databaseforbindelse</text>
        <path d="M 669 162 V 209" class="link" />
        <path d="M 563 214 H 749 L 776 241 V 268 H 563 Z" class="database" marker-end="none" />
        <path d="M 749 214 V 241 H 776" class="fold" marker-end="none" />
        <text x="580" y="247">Databasefiler</text>
      </g>
    </g>
    <g v-else-if="mode === 'runtime'">
      <rect x="26" y="10" width="789" height="172" rx="12" class="boundary" />
      <text x="45" y="36" class="heading">Runtime State · objekter i spillets hukommelse</text>
      <rect x="64" y="81" width="140" height="55" rx="8" class="application" />
      <text x="134" y="114" text-anchor="middle">Load</text>
      <rect x="313" y="76" width="218" height="65" rx="8" class="application" />
      <text x="422" y="102" text-anchor="middle" class="heading">Game Loop</text>
      <text x="422" y="124" text-anchor="middle">Update / Draw</text>
      <path d="M 204 108 H 307 M 531 108 H 632" class="link" marker-end="url(#architecture-arrow-runtime)" />
      <path d="M 529 79 C 573 48 286 48 313 78" class="link" marker-end="url(#architecture-arrow-runtime)" />
      <rect x="638" y="81" width="143" height="55" rx="8" class="application" />
      <text x="709" y="114" text-anchor="middle">Save / Checkpoint</text>
      <text x="422" y="164" text-anchor="middle" class="label">Character · Inventory · Gold · Quest Progress</text>
      <rect x="64" y="225" width="717" height="45" rx="8" class="database" />
      <text x="422" y="253" text-anchor="middle">Persistent Data · RealmQuest.db</text>
      <path d="M 134 222 V 141 M 709 137 V 220" class="link" marker-end="url(#architecture-arrow-runtime)" />
      <text x="148" y="204" class="label">Læs via repository</text>
      <text x="695" y="204" text-anchor="end" class="label">Gem via repository</text>
    </g>
    <g v-else>
      <g v-for="(actor, i) in actors" :key="actor">
        <rect x="20" :y="47 + i * 77" width="151" height="45" rx="8" class="application" />
        <text x="95" :y="75 + i * 77" text-anchor="middle">{{ mode === 'shared' ? 'Applikation' : 'Game Client' }} {{ actor }}</text>
        <path v-if="mode === 'game-server'" :d="`M 171 ${70 + i * 77} H 231 L 294 77`" class="link" :marker-end="i === 0 ? 'url(#architecture-arrow-game-server)' : undefined" />
        <path v-else :d="`M 171 ${70 + i * 77} H 262 L 618 ${93 + i * 33}`"
          :class="mode === 'direct' ? 'warning' : 'link'"
          :marker-end="mode === 'direct' ? 'url(#architecture-direct-warning)' : 'url(#architecture-arrow-shared)'" />
      </g>
      <rect x="607" y="28" width="218" height="231" rx="12" class="boundary" />
      <text x="623" y="56" class="heading">Databaseserver</text>
      <rect x="623" y="75" width="186" height="106" rx="8" class="database" />
      <text x="716" y="122" text-anchor="middle">PostgreSQL Engine</text>
      <text x="716" y="148" text-anchor="middle" class="label">Constraints · Transactions</text>
      <path d="M 716 181 V 205" class="link" :marker-end="`url(#architecture-arrow-${mode})`" />
      <path d="M 623 210 H 786 L 809 232 V 246 H 623 Z" class="database" />
      <text x="716" y="233" text-anchor="middle">Fælles data</text>
      <g v-if="mode === 'game-server'">
        <rect x="296" y="14" width="258" height="259" rx="12" class="boundary" />
        <text x="313" y="41" class="heading">Game Server · separat proces</text>
        <g v-for="(layer, i) in serverLayers" :key="layer">
          <rect x="309" :y="59 + i * 49" width="232" height="34" rx="7" class="server" />
          <text x="425" :y="81 + i * 49" text-anchor="middle">{{ layer }}</text>
          <path v-if="i < 3" :d="`M 425 ${93 + i * 49} V ${106 + i * 49}`" class="link" marker-end="url(#architecture-arrow-game-server)" />
        </g>
        <path d="M 541 223 H 580 V 141 H 618" class="link" marker-end="url(#architecture-arrow-game-server)" />
        <text x="193" y="54" class="label">SellItem(itemId)</text>
      </g>
      <text v-else x="270" y="44" :class="mode === 'direct' ? 'danger-label' : 'label'">{{ mode === 'direct' ? 'Direkte databaseadgang fra klienterne' : 'Én databaseforbindelse pr. applikation' }}</text>
    </g>
  </svg>
</template>

<style scoped>
text { fill: #e2e8f0; font-size: 15px; }
.heading { fill: #bfdbfe; font-size: 16px; font-weight: 720; }
.label { fill: #a5f3fc; font-size: 13px; font-weight: 650; }
.danger-label { fill: #fda4af; font-weight: 650; }
.boundary { fill: #111a2b; stroke: #8493ad; stroke-dasharray: 6 5; }
.application { fill: #17345b; stroke: #60a5fa; }
.database { fill: #30234b; stroke: #c4b5fd; }
.server { fill: #154036; stroke: #6ee7b7; }
.link, .warning, .fold { fill: none; stroke-width: 2; }
.link { stroke: #67e8f9; }
.fold { stroke: #c4b5fd; }
.warning { stroke: #fda4af; stroke-dasharray: 6 4; }
</style>
