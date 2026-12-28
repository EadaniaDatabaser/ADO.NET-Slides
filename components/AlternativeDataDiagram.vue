<script setup lang="ts">
defineProps<{ mode: 'document' | 'key-value' | 'graph' }>()
</script>

<template>
  <svg viewBox="0 0 820 205" class="mx-auto block h-[200px] w-full" role="img"
    :aria-label="mode === 'document' ? 'Ember og tre karakterer vist i tabeller og i et dokument' : mode === 'key-value' ? 'Opslag på en kendt sessionsnøgle' : 'Grafen viser Ember og Moon forbundet gennem Frost'">
    <defs>
      <marker :id="`data-arrow-${mode}`" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto">
        <path d="M 0 0 L 10 5 L 0 10 Z" fill="#67e8f9" />
      </marker>
    </defs>
    <g v-if="mode === 'document'">
      <text x="12" y="21" class="heading">Relationelt · to tabeller</text>
      <rect x="12" y="36" width="157" height="74" rx="8" class="box" />
      <text x="25" y="61" class="heading">Player</text>
      <text x="25" y="87">1 · Ember</text>
      <rect x="227" y="36" width="168" height="144" rx="8" class="box" />
      <text x="240" y="61" class="heading">Character</text>
      <text x="240" y="83" class="muted">ID · PlayerID · Name</text>
      <text x="240" y="108">1 · 1 · Arin</text>
      <text x="240" y="134">2 · 1 · Bera</text>
      <text x="240" y="160">3 · 1 · Cato</text>
      <path d="M 226 76 H 172" class="link" marker-end="url(#data-arrow-document)" />
      <text x="198" y="65" text-anchor="middle" class="muted">FK</text>
      <text x="438" y="21" class="heading">Document · én spillerprofil</text>
      <rect x="438" y="36" width="367" height="144" rx="8" class="box" />
      <text x="453" y="62">playerId: 1 · username: Ember</text>
      <rect x="453" y="78" width="337" height="84" rx="7" class="selected" />
      <text x="468" y="104" class="heading">characters [ … ]</text>
      <text x="468" y="136">1 · Arin</text>
      <text x="568" y="136">2 · Bera</text>
      <text x="668" y="136">3 · Cato</text>
    </g>
    <g v-else-if="mode === 'key-value'">
      <text x="12" y="45" class="heading">Spilserveren kender nøglen</text>
      <text x="12" y="75" class="mono">GET session:ember</text>
      <path d="M 182 70 H 275" class="link" marker-end="url(#data-arrow-key-value)" />
      <text x="284" y="26" class="heading">Key</text>
      <text x="493" y="26" class="heading">Value</text>
      <g v-for="(row, i) in [['session:ember', 'Player 1 · område: Forest'], ['session:frost', 'Player 2 · område: Village'], ['session:moon', 'Player 4 · område: Harbour']]" :key="row[0]">
        <rect x="280" :y="40 + i * 44" width="514" height="37" rx="7" :class="i === 0 ? 'selected' : 'box'" />
        <text x="296" :y="63 + i * 44" class="mono">{{ row[0] }}</text>
        <text x="493" :y="63 + i * 44">{{ row[1] }}</text>
      </g>
      <path d="M 280 60 C 256 60 256 137 185 137" class="link" marker-end="url(#data-arrow-key-value)" />
      <text x="12" y="144" class="accent">Player 1 · område: Forest</text>
    </g>
    <g v-else>
      <path d="M 180 104 L 382 55 L 610 104" class="link" />
      <path d="M 180 104 L 382 159" class="secondary" />
      <text x="268" y="62" class="accent">ven med</text>
      <text x="488" y="63" class="accent">ven med</text>
      <g v-for="node in [{name:'Ember',x:165,y:104},{name:'Frost',x:390,y:52},{name:'Moon',x:622,y:104},{name:'Idle',x:390,y:159}]" :key="node.name">
        <circle :cx="node.x" :cy="node.y" r="36" :class="node.name === 'Idle' ? 'box' : 'selected'" />
        <text :x="node.x" :y="node.y+5" class="heading" text-anchor="middle">{{ node.name }}</text>
      </g>
      <text x="786" y="171" text-anchor="end" class="accent">Ember og Moon deler Frost som ven.</text>
    </g>
  </svg>
</template>

<style scoped>
text { fill: #e2e8f0; font-size: 15px; }
.heading { fill: #bfdbfe; font-size: 16px; font-weight: 700; }
.muted { fill: #a5b4ce; font-size: 13px; }
.accent { fill: #67e8f9; font-weight: 650; }
.mono { font-family: monospace; }
.box { fill: #17243b; stroke: #647aab; }
.selected { fill: #16414e; stroke: #67e8f9; }
.link, .secondary { fill: none; stroke: #67e8f9; stroke-width: 2; }
.secondary { stroke: #647aab; stroke-dasharray: 5 4; }
</style>
