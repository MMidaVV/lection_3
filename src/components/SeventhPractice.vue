<script setup>
import { ref } from 'vue'

// 1. Реактивные переменные
const userAge = ref(18)
const message = ref("")

// 2. Функция логики
const checkAccess = () => {
  // Проверяем значение .value
  if (userAge.value >= 18) {
    message.value = "✅ Доступ разрешен"
  } else {
    message.value = "❌ Доступ запрещен, вы слишком юны"
  }
}
</script>

<template>
  <div class="practice-box">
    <h3>Система контроля доступа</h3>
    
    <div class="control-group">
      <label>Ваш возраст:</label>
      <input v-model="userAge" type="number" min="0" max="120">
      
      <button @click="checkAccess">Проверить</button>
    </div>

    <p v-if="message" class="message-display">{{ message }}</p>
  </div>
</template>

<style scoped>
.practice-box {
  margin: auto;
  padding: 20px;
  border: 2px solid #34495e;
  border-radius: 8px;
  max-width: 400px;
  font-family: sans-serif;
}

.control-group {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-bottom: 15px;
}

input {
  padding: 8px;
  font-size: 16px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

button {
  background-color: #42b983;
  color: white;
  border: none;
  padding: 10px;
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
}

.message-display {
  padding: 10px;
  background-color: #f8f9fa;
  border-left: 4px solid #42b983;
  font-size: 18px;
}
</style>