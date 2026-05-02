<script setup>
import { ref } from 'vue'

// 1. Исходный массив со всеми пользователями
const users = ref([
  { id: 1, name: 'Иван', isActive: true },
  { id: 2, name: 'Анна', isActive: false },
  { id: 3, name: 'Дмитрий', isActive: true },
  { id: 4, name: 'Елена', isActive: false },
  { id: 5, name: 'Михаил', isActive: true }
])

// Реактивная переменная для хранения только активных пользователей
const onlineUsers = ref([])

// 2. Функция фильтрации
const filterOnline = () => {
  // Метод .filter() оставляет элементы, для которых условие вернуло true
  onlineUsers.value = users.value.filter(user => user.isActive === true)
}
</script>

<template>
  <div class="practice-box">
    <h2>Список пользователей</h2>
    
    <button @click="filterOnline">Кто в сети?</button>

    <ul class="user-list">
      <!-- 3. Выводим отфильтрованный список -->
      <!-- Если список пуст (кнопка не нажата), v-for ничего не отрисует -->
      <li v-for="user in onlineUsers" :key="user.id" class="user-item">
        <span class="status-icon">🟢</span> {{ user.name }}
      </li>
    </ul>

    <!-- Подсказка для удобства -->
    <p v-if="onlineUsers.length === 0" class="hint">
      Нажмите кнопку, чтобы применить фильтр .filter()
    </p>
  </div>
</template>

<style scoped>
.practice-box {
  padding: 20px;
  border: 2px solid #2c3e50;
  border-radius: 10px;
  max-width: 350px;
  margin: 20px auto;
  font-family: sans-serif;
  background-color: #fcfcfc;
}

button {
  background-color: #2c3e50;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 5px;
  cursor: pointer;
  width: 100%;
  font-size: 16px;
  transition: 0.2s;
}

button:hover {
  background-color: #34495e;
}

.user-list {
  list-style: none;
  padding: 0;
  margin-top: 20px;
}

.user-item {
  padding: 8px 0;
  border-bottom: 1px solid #eee;
  font-size: 18px;
}

.status-icon {
  margin-right: 8px;
}

.hint {
  font-style: italic;
  color: #95a5a6;
  font-size: 14px;
}
</style>