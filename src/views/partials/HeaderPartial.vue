<script setup lang="ts">
import { useRouter } from 'vue-router'

const router = useRouter()

function onDisconnect() {
  router.push({ name: 'login' })
}
</script>

<template>
  <header class="header-partial">
    <img src="/balls.svg" alt="Coach Management" class="header-logo" />

    <button
      type="button"
      class="header-user"
      aria-label="Déconnexion"
      @click="onDisconnect"
    >
      <svg
        xmlns="http://www.w3.org/2000/svg"
        viewBox="0 0 24 24"
        fill="currentColor"
        class="user-icon"
        aria-hidden="true"
      >
        <path
          d="M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z"
        />
      </svg>
    </button>
  </header>
</template>

<style scoped>
.header-partial {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 100;
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: var(--header-bg, #1a1a2e);
  color: var(--header-color, #eee);
  padding: 1rem 1.5rem;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
}

.header-logo {
  height: 2.25rem;
  width: auto;
  display: block;
}

.header-user {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 2.5rem;
  height: 2.5rem;
  padding: 0;
  border: none;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.1);
  color: inherit;
  cursor: pointer;
  transition: background 0.2s;
}

.header-user:hover {
  background: rgba(255, 255, 255, 0.2);
}

.user-icon {
  width: 1.5rem;
  height: 1.5rem;
}
</style>
