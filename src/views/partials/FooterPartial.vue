<script setup lang="ts"></script>

<template>
  <footer class="footer-partial">
    <p class="footer-copyright">© 2026 - CoachManagement developpement</p>
  </footer>
</template>

<style scoped>
.footer-partial {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  z-index: 100;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--footer-bg, #1a1a2e);
  color: var(--footer-color, #eee);
  padding: 1rem 1.5rem;
  box-shadow: 0 -2px 8px rgba(0, 0, 0, 0.15);
}

.footer-copyright {
  margin: 0;
  font-size: 0.875rem;
}
</style>
