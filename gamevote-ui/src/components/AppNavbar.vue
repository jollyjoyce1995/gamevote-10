<template>
  <nav class="glass grid grid-cols-[auto_minmax(0,1fr)] items-center gap-x-3 gap-y-2 px-4 py-2 lg:sticky lg:top-0 lg:z-50 lg:flex lg:justify-between lg:gap-4 lg:px-6">
    <!-- Left: Logo + Party code -->
    <div class="contents lg:flex lg:min-w-0 lg:items-center lg:gap-4">
      <RouterLink to="/" class="flex items-center gap-1.5 whitespace-nowrap text-xl font-extrabold grad-text tracking-tight sm:gap-2.5 sm:text-3xl">
        <img src="/logo.svg" alt="" class="h-7 w-7 shrink-0 sm:h-9 sm:w-9" />
        <span>GameVote X</span>
      </RouterLink>
      <div v-if="partyCode" class="col-span-2 row-start-2 flex min-w-0 items-center gap-3 lg:gap-4">
        <span class="hidden text-muted text-lg lg:inline">›</span>
        <span class="wrap-anywhere font-semibold text-indigo-300 lg:text-lg">{{ partyCode }}</span>
        <RouterLink :to="`/parties/${partyCode}/drinks`" class="btn btn-ghost navbar-action shrink-0 lg:ml-2">🍺 Drinks</RouterLink>
      </div>
    </div>

    <!-- Center: Online users in party -->
    <div v-if="partyCode && onlineUsers.length" class="col-span-2 row-start-3 flex min-w-0 items-baseline gap-2">
      <span class="shrink-0 text-xs text-muted">Online:</span>
      <div class="flex min-w-0 flex-wrap gap-1">
        <span
          v-for="u in onlineUsers"
          :key="u"
          class="badge badge-nomination"
        >{{ u }}</span>
      </div>
    </div>

    <!-- Right: Username + logout -->
    <div class="col-start-2 row-start-1 flex min-w-0 items-center justify-end gap-x-2 gap-y-1 max-sm:flex-wrap lg:gap-3">
      <span class="min-w-0 wrap-anywhere text-right text-sm text-muted sm:text-base">👤 <strong class="text-text">{{ authStore.username }}</strong></span>
      <button class="btn btn-ghost navbar-action shrink-0" @click="handleLogout">Logout</button>
    </div>
  </nav>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { RouterLink, useRoute, useRouter } from 'vue-router'
import { useAuthStore } from '@/stores/auth'
import { usePartyStore } from '@/stores/party'

const authStore = useAuthStore()
const partyStore = usePartyStore()
const route = useRoute()
const router = useRouter()

const partyCode = computed(() => route.params.code as string | undefined)
const onlineUsers = computed(() => partyStore.onlineUsers)

function handleLogout() {
  authStore.logout()
  router.push('/login')
}
</script>

<style scoped>
@media (width < 64rem) {
  .navbar-action {
    min-height: 2.75rem;
    padding: 0.5rem 0.75rem;
    font-size: 0.875rem;
  }
}
</style>
