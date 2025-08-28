<template>
  <div class="container">
    <h1>Calculadora Aritmética </h1>
    
    <div class="input-group">
      <label>Número 1:</label>
      <input type="number" v-model.number="num1" />
    </div>

    <div class="input-group">
      <label>Número 2:</label>
      <input type="number" v-model.number="num2" />
    </div>

    <div class="input-group">
      <label>Operação:</label>
      <select v-model="operation">
        <option value="+">Soma (+)</option>
        <option value="-">Subtração (-)</option>
        <option value="*">Multiplicação (*)</option>
        <option value="/">Divisão (/)</option>
      </select>
    </div>

    <h2>Resultado: {{ resultado }}</h2>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

// Variáveis reativas
const num1 = ref(0)
const num2 = ref(0)
const operation = ref('+')

// Computed property calcula automaticamente
const resultado = computed(() => {
  switch (operation.value) {
    case '+':
      return num1.value + num2.value
    case '-':
      return num1.value - num2.value
    case '*':
      return num1.value * num2.value
    case '/':
      return num2.value !== 0 ? num1.value / num2.value : 'Erro: divisão por zero'
    default:
      return 0
  }
})
</script>

<style scoped>
.container {
  max-width: 400px;
  margin: 50px auto;
  font-family: Arial, sans-serif;
  text-align: center;
}

.input-group {
  margin-bottom: 15px;
}

input, select {
  padding: 5px 10px;
  font-size: 16px;
  width: 100%;
  box-sizing: border-box;
}

h2 {
  color: #42b983;
  margin-top: 20px;
}
</style>
