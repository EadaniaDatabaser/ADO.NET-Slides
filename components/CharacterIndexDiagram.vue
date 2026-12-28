<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{ mode: 'scan' | 'index', step: number }>()

// Illustrative row order, reused in both slides.
const rows = [
  { id: 4, player: 2, name: 'Dara' },
  { id: 1, player: 1, name: 'Arin' },
  { id: 7, player: 3, name: 'Galen' },
  { id: 5, player: 2, name: 'Eira' },
  { id: 2, player: 1, name: 'Bera' },
  { id: 8, player: 3, name: 'Hale' },
  { id: 3, player: 1, name: 'Cato' },
  { id: 6, player: 2, name: 'Finn' },
  { id: 9, player: 4, name: 'Iris' },
]
const entries = [...rows].sort((a, b) => a.player - b.player || a.id - b.id)
const indexed = computed(() => props.mode === 'index')
const inspected = computed(() => [0, 1, 2, 5, 9][Math.min(4, Math.max(0, props.step))])
const rowY = (position: number) => 57 + position * 23
const tableX = computed(() => indexed.value ? 478 : 16)

function rowFill(player: number, position: number) {
  if (player === 1 && (indexed.value ? props.step >= 2 : inspected.value > position))
    return '#164e63'
  if (!indexed.value && inspected.value > position)
    return '#23334c'
  return '#111c30'
}

function link(id: number, indexPosition: number) {
  const from = rowY(indexPosition) + 10
  const to = rowY(rows.findIndex(row => row.id === id)) + 10
  return `M 250 ${from} C 330 ${from}, 360 ${to}, 471 ${to}`
}
</script>

<template>
  <svg :viewBox="indexed ? '0 0 820 276' : '0 0 630 276'" class="mx-auto block h-[265px] w-full" role="img"
    :aria-label="indexed ? 'Indexentries peger på Arin, Bera og Cato i Character-tabellen' : 'En table scan gennemgår Character-rækkerne og finder Arin, Bera og Cato'">
    <defs>
      <marker id="character-index-arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto">
        <path d="M 0 0 L 10 5 L 0 10 Z" fill="#67e8f9" />
      </marker>
    </defs>
    <g v-if="indexed">
      <text x="16" y="21" class="heading">Index på PlayerID</text>
      <text x="26" y="47">PlayerID</text>
      <text x="130" y="47">Række (CharacterID)</text>
      <g v-for="(row, i) in entries" :key="row.id">
        <rect x="16" :y="rowY(i)" width="234" height="21" rx="4" :fill="row.player === 1 && step >= 1 ? '#164e63' : '#111c30'" stroke="#405478" />
        <text x="26" :y="rowY(i) + 15">{{ row.player }}</text>
        <text x="130" :y="rowY(i) + 15">{{ row.id }}</text>
        <path v-if="row.player === 1 && step >= 2" :d="link(row.id, i)" fill="none" stroke="#67e8f9" stroke-width="2" marker-end="url(#character-index-arrow)" />
      </g>
      <text x="264" y="24" class="accent">{{ step === 0 ? 'Søg efter PlayerID = 1' : 'Match: 3 indexentries' }}</text>
    </g>
    <g :transform="`translate(${tableX}, 0)`">
      <text x="0" y="21" class="heading">Character</text>
      <text x="10" y="47">CharacterID</text>
      <text x="128" y="47">PlayerID</text>
      <text x="226" y="47">Name</text>
      <g v-for="(row, i) in rows" :key="row.id">
        <rect :y="rowY(i)" width="324" height="21" rx="4" :fill="rowFill(row.player, i)"
          :stroke="!indexed && step > 0 && inspected === i + 1 ? '#fbbf24' : '#405478'" />
        <text x="10" :y="rowY(i) + 15">{{ row.id }}</text>
        <text x="128" :y="rowY(i) + 15">{{ row.player }}</text>
        <text x="226" :y="rowY(i) + 15">{{ row.name }}</text>
      </g>
    </g>
    <g v-if="!indexed">
      <text x="367" y="85" class="heading">Test hver række</text>
      <text x="367" y="109">Er PlayerID = 1?</text>
      <text x="367" y="156" class="heading">Undersøgt: {{ inspected }} af {{ rows.length }}</text>
      <text x="367" y="185" class="accent">Match: {{ rows.slice(0, inspected).filter(row => row.player === 1).map(row => row.name).join(', ') || '–' }}</text>
    </g>
  </svg>
</template>

<style scoped>
text { fill: #e2e8f0; font-size: 15px; }
.heading { fill: #bfdbfe; font-size: 17px; font-weight: 700; }
.accent { fill: #67e8f9; font-weight: 600; }
rect { transition: fill 150ms ease; }
</style>
