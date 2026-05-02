<script setup>
import { ref } from 'vue'

// 1. Создаем реактивный объект с данными пользователя
const user = ref({
  firstName: "Алексей",
  lastName: "Петров",
  job: "Студент"
})

// 2. Функция для смены профессии
const changeJob = () => {
  // ВАЖНО: Сначала обращаемся к .value, а затем к свойству объекта
  user.value.job = "Frontend Developer"
}
</script>

<template>
  <div class="container">
    <!-- 3. Вывод данных из объекта -->
    <div class="user-card">
      <p><strong>Имя:</strong> {{ user.firstName }}</p>
      <p><strong>Фамилия:</strong> {{ user.lastName }}</p>
      <p><strong>Профессия:</strong> {{ user.job }}</p>
      
      <!-- 4. Кнопка смены профессии -->
      <button @click="changeJob">Сменить профессию</button>
    </div>
  </div>
</template>

<style scoped>
.container {
  display: flex;
  justify-content: center;
  margin-top: 50px;
}

.user-card {
  width: 300px;
  padding: 20px;
  border: 2px solid #42b983; /* Зеленый цвет Vue */
  border-radius: 15px;
  background-color: #f9f9f9;
  box-shadow: 0 4px 8px rgba(0,0,0,0.1);
  font-family: sans-serif;
}

p {
  margin: 10px 0;
  font-size: 18px;
}

button {
  width: 100%;
  padding: 10px;
  margin-top: 15px;
  background-color: #42b983;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  font-size: 16px;
  transition: 0.3s;
}

button:hover {
  background-color: #33a06f;
}
</style>