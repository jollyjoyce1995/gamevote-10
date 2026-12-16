<template>
  <RouterLink
    :to="`/parties/${party.code}`"
    class="card group cursor-pointer no-underline"
    style="text-decoration:none"
  >
    <div class="flex items-start justify-between mb-4">
      <div class="min-w-0">
        <div class="text-xs font-mono mb-1 wrap-anywhere" style="color:var(--c-muted)">{{ party.code }}</div>
        <div class="flex items-center gap-2">
          <span :class="statusBadge" class="badge">{{ party.status }}</span>
        </div>
      </div>
      <span class="text-2xl">🎮</span>
    </div>
    <div class="flex flex-wrap gap-x-4 gap-y-1 text-sm" style="color:var(--c-muted)">
      <span>👥 {{ party.attendeeCount }}</span>
      <span>📋 {{ party.optionCount }} games</span>
      <span>🍺 {{ party.beerCount }}</span>
    </div>
  </RouterLink>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { RouterLink } from 'vue-router'
import type { PartySummary } from '@/generated-api'

const props = defineProps<{
  party: PartySummary
}>()

const statusBadge = computed(() => ({
  'badge-nomination': props.party.status === 'NOMINATION',
  'badge-voting': props.party.status === 'VOTING',
  'badge-results': props.party.status === 'RESULTS',
}))
</script>
