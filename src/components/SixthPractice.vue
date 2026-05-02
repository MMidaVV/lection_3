<script setup>
import { ref } from 'vue'

// 1. Исходные данные
const friends = ref(['Дмитрий', 'Анна', 'Владимир', 'Елена', 'Борис'])
const scores = ref([45, 100, 12, 8, 56, 99])

// 2. Функция сортировки имен (строки)
const sortFriends = () => {
  // Для строк .sort() работает "из коробки" по алфавиту
  friends.value.sort()
}

// 3. Функция сортировки результатов (числа)
const sortScores = () => {
  // Для чисел используем (b - a), чтобы отсортировать от большего к меньшему
  scores.value.sort((a, b) => b - a)
}
</script>

<template>
  <div class="practice-box">
    <!-- Секция друзей -->
    <div class="section">
      <h3>Друзья (по алфавиту)</h3>
      <button @click="sortFriends">Сортировать А-Я</button>
      <ul>
        <li v-for="name in friends" :key="name">{{ name }}</li>
      </ul>
    </div>

    <hr>

    <!-- Секция результатов -->
    <div class="section">
      <h3>Результаты игры (от макс.)</h3>
      <button @click="sortScores">Сортировать 1-9 (Top First)</button>
      <div class="score-badges">
        <span v-for="score in scores" :key="score" class="badge">
          {{ score }}
        </span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.practice-box {
  padding: 20px;
  border: 2px solid #f39c12;
  border-radius: 12px;
  max-width: 450px;
  margin: 20px auto;
  font-family: sans-serif;
}

.section {
  margin: 20px 0;
}

button {
  background-color: #f39c12;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 4px;
  cursor: pointer;
  margin-bottom: 10px;
}

button:hover {
  background-color: #e67e22;
}

ul {
  list-style-type: square;
}

.score-badges {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
  margin-top: 10px;
}

.badge {
  background-color: #34495e;
  color: white;
  padding: 5px 12px;
  border-radius: 20px;
  font-weight: bold;
}

hr {
  border: 0;
  border-top: 1px solid #eee;
}
</style>