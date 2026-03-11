<script setup lang="ts">
import { computed } from 'vue'
import { useRoute } from 'vue-router'
import HeaderPartial from '@/views/partials/HeaderPartial.vue'
import FooterPartial from '@/views/partials/FooterPartial.vue'

const route = useRoute()
const isConnected = computed(() => route.name !== 'login')
</script>

<template>
  <div class="app-layout">
    <HeaderPartial v-if="isConnected" />

    <main class="main-content" :class="{ 'main-content--with-partials': isConnected }">
      <RouterView />
    </main>

    <FooterPartial v-if="isConnected" />
  </div>
</template>

<style>
html,
body {
  margin: 0;
  padding: 0;
}

body {
  font-family: 'Open Sans', sans-serif;
}
</style>

<style scoped>
.app-layout {
  min-height: 100vh;
}

.main-content {
  min-height: 100vh;
  box-sizing: border-box;
}

.main-content--with-partials {
  padding-top: 4.5rem; /* espace pour le header fixe */
  padding-bottom: 4.5rem; /* espace pour le footer fixe */
}
</style>
