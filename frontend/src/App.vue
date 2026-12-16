<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

const message = ref('Connexion au serveur...')
const loading = ref(true)

onMounted(async () => {
  try {
    const response = await axios.get(
      'http://127.0.0.1:8000/api/'
    )

    message.value = response.data.message
  } catch (error) {
    message.value = 'Impossible de contacter Django.'
    console.error(error)
  } finally {
    loading.value = false
  }
})
</script>
<template>
  <main class="container">
    <h1>IntelliDocs AI</h1>

    <p>
      Application intelligente d'analyse documentaire
      avec RAG.
    </p>

    <div class="status">
      <p v-if="loading">Connexion en cours...</p>
      <p v-else>{{ message }}</p>
    </div>
  </main>
</template>
<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f4f6fb;
  color: #20283a;
}

.container {
  max-width: 800px;
  margin: 100px auto;
  padding: 40px;
  text-align: center;
  background: white;
  border-radius: 16px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.06);
}

h1 {
  font-size: 36px;
}

.status {
  margin-top: 30px;
  padding: 20px;
  background: #e8f7ed;
  border-radius: 10px;
}
</style>