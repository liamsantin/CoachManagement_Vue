<script setup lang="ts">
import { ref } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()
const username = ref('')
const password = ref('')

function onSubmit() {
  router.push({ name: 'home' })
}
</script>

<template>
  <div class="login">
    <h1>Connexion</h1>
    <form class="login-form" @submit.prevent="onSubmit">
      <label for="username">Nom d'utilisateur</label>
      <input
        id="username"
        v-model="username"
        type="text"
        autocomplete="username"
        required
      />

      <label for="password">Mot de passe</label>
      <input
        id="password"
        v-model="password"
        type="password"
        autocomplete="current-password"
        required
      />

      <button type="submit" class="login-submit">Connexion</button>
    </form>
  </div>
</template>

<style scoped>
.login {
  max-width: 20rem;
  margin: 0 auto;
  padding: 2rem;
}

.login h1 {
  margin: 0 0 1.5rem;
  font-size: 1.5rem;
}

.login-form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.login-form label {
  font-weight: 600;
  font-size: 0.875rem;
}

.login-form input {
  padding: 0.5rem 0.75rem;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-family: inherit;
  font-size: 1rem;
}

.login-form input:focus {
  outline: none;
  border-color: #1a1a2e;
  box-shadow: 0 0 0 2px rgba(26, 26, 46, 0.2);
}

.login-submit {
  margin-top: 0.5rem;
  padding: 0.6rem 1rem;
  font-family: inherit;
  font-size: 1rem;
  font-weight: 600;
  color: #fff;
  background: #1a1a2e;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: opacity 0.2s;
}

.login-submit:hover {
  opacity: 0.9;
}
</style>
