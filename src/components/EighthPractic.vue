<script setup>
import { ref } from 'vue'

// 1. Создаем реактивную переменную для управления видимостью
const isVisible = ref(false)

// 2. Функция-переключатель (инвертирует значение)
const toggle = () => {
  isVisible.value = !isVisible.value
}
</script>

<template>
  <div class="practice-box">
    <h3>Управление видимостью</h3>
    
    <button @click="toggle">Показать / Скрыть</button>

    <div class="content">
      <div v-if="isVisible" class="box if-box">
        Я работаю через v-if
      </div>

      <div v-show="isVisible" class="box show-box">
        Я работаю через v-show
      </div>
    </div>
  </div>
</template>

<style scoped>
.practice-box {
  padding: 20px;
  border: 2px solid #35495e;
  border-radius: 12px;
  max-width: 400px;
  margin: 20px auto;
  text-align: center;
}

button {
  padding: 10px 20px;
  background-color: #41b883;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-weight: bold;
  margin-bottom: 20px;
}

.box {
  padding: 15px;
  margin: 10px 0;
  border-radius: 8px;
  color: white;
  font-weight: bold;
}

.if-box {
  background-color: #e74c3c; /* Красный */
}

.show-box {
  background-color: #3498db; /* Синий */
}
</style>