<template>
  <div class="contador-app">
    <header>
      <h1>🧮 Contador con Historial</h1>
      <p>Registra cada incremento en el historial</p>
    </header>

    <main class="contador-main">
      <!-- Valor actual del contador -->
      <div class="contador-display">
        <h2>Valor Actual</h2>
        <div class="contador-value">{{ count }}</div>
      </div>

      <!-- Botón de incremento -->
      <button @click="incrementar" class="btn-incrementar">
        + Incrementar
      </button>

      <!-- Historial -->
      <div class="historial-section">
        <h3>Historial ({{ historial.length }} registros)</h3>
        <ul class="historial-lista" v-if="historial.length > 0">
          <li v-for="(valor, index) in historial" :key="index" class="historial-item">
            #{{ index + 1 }}: {{ valor }}

            
          </li>
        </ul>
        <p v-else class="sin-historial">No hay registros aún</p>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue'

// Variable reactiva para el contador (inicia en 0)
const count = ref(0)

// Lista reactiva para el historial
const historial = ref([])

// Función para incrementar
const incrementar = () => {
  count.value++
  historial.value.push(count.value)
}
</script>

<style scoped>
.contador-app {
  max-width: 600px;
  margin: 0 auto;
  padding: 2rem;
  font-family: system-ui, -apple-system, sans-serif;
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

header {
  text-align: center;
  margin-bottom: 3rem;
}

h1 {
  font-size: 2.5rem;
  margin: 0 0 0.5rem 0;
  text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
}

.contador-main {
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  border-radius: 20px;
  padding: 2.5rem;
  box-shadow: 0 20px 40px rgba(0,0,0,0.2);
}

.contador-display {
  text-align: center;
  margin-bottom: 2.5rem;
}

.contador-value {
  font-size: 4rem;
  font-weight: bold;
  background: rgba(255, 255, 255, 0.2);
  padding: 1.5rem;
  border-radius: 15px;
  margin-top: 0.5rem;
  display: inline-block;
  min-width: 120px;
}

.btn-incrementar {
  display: block;
  width: 100%;
  padding: 1.2rem 2rem;
  font-size: 1.3rem;
  font-weight: bold;
  background: #4ade80;
  color: white;
  border: none;
  border-radius: 15px;
  cursor: pointer;
  transition: all 0.3s ease;
  margin-bottom: 2.5rem;
  box-shadow: 0 10px 25px rgba(74, 222, 128, 0.4);
}

.btn-incrementar:hover {
  background: #22c55e;
  transform: translateY(-2px);
  box-shadow: 0 15px 35px rgba(74, 222, 128, 0.6);
}

.historial-section {
  background: rgba(255, 255, 255, 0.05);
  padding: 1.5rem;
  border-radius: 12px;
}

.historial-lista {
  list-style: none;
  padding: 0;
  margin: 1rem 0 0 0;
  max-height: 300px;
  overflow-y: auto;
}

.historial-item {
  padding: 0.8rem 1rem;
  margin-bottom: 0.5rem;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 8px;
  font-family: monospace;
  font-size: 1.1rem;
  transition: background 0.2s;
}

.historial-item:hover {
  background: rgba(255, 255, 255, 0.2);
}

.sin-historial {
  text-align: center;
  color: rgba(255, 255, 255, 0.8);
  font-style: italic;
  margin: 0;
}
</style>
    