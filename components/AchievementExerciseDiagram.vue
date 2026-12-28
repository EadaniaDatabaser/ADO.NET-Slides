<script setup lang="ts">
defineProps<{ mode: 'model' | 'migration' | 'scaffolding' }>()
</script>

<template>
  <svg :viewBox="mode === 'scaffolding' ? '0 0 820 98' : '0 0 820 165'"
    class="mx-auto block w-full" :class="mode === 'scaffolding' ? 'h-[100px]' : 'h-[170px]'"
    role="img" :aria-label="{
      model: 'Player og Achievement har hver en one-to-many-relation til PlayerAchievement.',
      migration: 'Migrationen tilføjer den obligatoriske kolonne Points på Achievement.',
      scaffolding: 'Migrations omsætter C#-modellen til en database. Scaffolding genererer en ny C#-model fra databasen.',
    }[mode]">
    <defs>
      <marker :id="`achievement-arrow-${mode}`" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto">
        <path d="M 0 0 L 10 5 L 0 10 Z" fill="#67e8f9" />
      </marker>
    </defs>
    <g v-if="mode === 'model'">
      <rect x="10" y="23" width="210" height="90" rx="8" class="entity" />
      <text x="23" y="49" class="heading">Player</text>
      <text x="23" y="75">PlayerID · Integer · PK</text>
      <text x="23" y="99">Username · String · NOT NULL</text>
      <rect x="285" y="23" width="250" height="137" rx="8" class="bridge" />
      <text x="298" y="49" class="heading">PlayerAchievement</text>
      <text x="298" y="75">PlayerID · Integer · PK, FK</text>
      <text x="298" y="99">AchievementID · Integer · PK, FK</text>
      <text x="298" y="123">UnlockedAt · DateTime · NOT NULL</text>
      <text x="298" y="146" class="accent">PK = (PlayerID, AchievementID)</text>
      <rect x="600" y="23" width="210" height="115" rx="8" class="entity" />
      <text x="613" y="49" class="heading">Achievement</text>
      <text x="613" y="75">AchievementID · Integer · PK</text>
      <text x="613" y="99">Name · String · NOT NULL</text>
      <text x="613" y="123">Description · String · NOT NULL</text>
      <path d="M 220 81 H 285 M 535 81 H 600" class="line" />
      <text x="229" y="69" class="accent">1</text>
      <text x="248" y="69" class="accent">0..*</text>
      <text x="544" y="69" class="accent">0..*</text>
      <text x="584" y="69" class="accent">1</text>
    </g>
    <g v-else-if="mode === 'migration'">
      <rect x="65" y="16" width="250" height="122" rx="8" class="entity" />
      <text x="80" y="42" class="heading">Achievement · før</text>
      <text x="80" y="69">AchievementID</text>
      <text x="80" y="93">Name</text>
      <text x="80" y="117">Description</text>
      <path d="M 315 76 H 496" class="line" marker-end="url(#achievement-arrow-migration)" />
      <text x="405" y="63" text-anchor="middle" class="accent">Migration</text>
      <rect x="503" y="16" width="250" height="146" rx="8" class="entity" />
      <text x="518" y="42" class="heading">Achievement · efter</text>
      <text x="518" y="69">AchievementID</text>
      <text x="518" y="93">Name</text>
      <text x="518" y="117">Description</text>
      <rect x="512" y="125" width="232" height="28" rx="5" class="bridge" />
      <text x="521" y="144" class="accent">Points · Integer · NOT NULL</text>
    </g>
    <g v-else>
      <rect x="12" y="30" width="176" height="44" rx="8" class="entity" />
      <text x="100" y="57" text-anchor="middle">Jeres C#-model</text>
      <rect x="322" y="30" width="176" height="44" rx="8" class="bridge" />
      <text x="410" y="57" text-anchor="middle">SQLite-database</text>
      <rect x="632" y="30" width="176" height="44" rx="8" class="entity" />
      <text x="720" y="57" text-anchor="middle">Genereret C#-model</text>
      <path d="M 188 52 H 317 M 498 52 H 627" class="line" marker-end="url(#achievement-arrow-scaffolding)" />
      <text x="254" y="37" text-anchor="middle" class="accent">Migrations</text>
      <text x="564" y="37" text-anchor="middle" class="accent">Scaffolding</text>
    </g>
  </svg>
</template>

<style scoped>
text { fill: #e2e8f0; font-size: 13px; }
.heading { fill: #bfdbfe; font-size: 16px; font-weight: 700; }
.accent { fill: #67e8f9; font-weight: 650; }
.entity { fill: #17243b; stroke: #647aab; }
.bridge { fill: #16414e; stroke: #67e8f9; }
.line { fill: none; stroke: #67e8f9; stroke-width: 2; }
</style>
