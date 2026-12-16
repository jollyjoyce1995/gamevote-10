<template>
  <div
      class="flex min-w-0 items-center gap-2 px-2 rounded-2xl relative group overflow-hidden transition-all duration-200 cursor-pointer hover:bg-gray-700 sm:gap-4"
      :class="{ 'flex-wrap p-3 sm:flex-nowrap': mode === 'voting' }"
      @click="handleClick"
  >
    <img v-if="imageUrl" :src="imageUrl" class="w-16 shrink-0 object-cover rounded shadow-sm sm:w-1/4" alt=""/>
    <div class="min-w-0 flex-1 wrap-anywhere">
      <p class="text-sm font-semibold">{{ gameName }}</p>
      <p v-if="appId" class="text-xs" style="color:var(--c-muted)">Steam AppID {{ appId }}</p>
    </div>
    <button v-if="mode == 'suggestion'" class="btn btn-primary btn-sm shrink-0" @click.stop="$emit('nominate')">Nominate</button>
    <button v-if="mode == 'nominated'" class="btn btn-primary btn-sm shrink-0" @click.stop="$emit('remove', gameName)">Remove
    </button>
    <div v-if="mode == 'voting'" class="flex shrink-0 basis-full justify-end gap-2 sm:basis-auto">
      <button
          class="vote-btn like"
          :class="{ active: like === 1 }"
          @click="setVote(game, 1)"
      >👍</button>
      <button
          class="vote-btn dislike"
          :class="{ active: like === -1 }"
          @click="setVote(game, -1)"
      >👎</button>
    </div>
  </div>
</template>

<script setup lang="ts">
import {computed} from 'vue'
import type {PartyOption} from '@/generated-api'

const props = defineProps<{
  mode: 'suggestion' | 'nominated' | 'voting',
  game: PartyOption,
  like?: number,
}>()

const emit = defineEmits<{
  (e: 'nominate'): void
  (e: 'remove', name: string): void,
  (e: 'like', name: string, like: number): void,
}>()

const mode = computed(() => props.mode)
const gameName = computed(() => props.game.name || '')
const appId = computed(() => 'appId' in props.game ? props.game.appId : undefined)
const imageUrl = computed(() => 'imageUrl' in props.game ? props.game.imageUrl : undefined)

function handleClick() {
  if (props.mode === 'suggestion') {
    emit('nominate')
  }
}

function setVote(game: PartyOption, like: number) {
  emit('like', game.name!, like)
}
</script>
