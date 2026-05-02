<script setup>
// Функции для демонстрации разных видов циклов

// 1. Цикл for: идеален, когда знаем количество повторений
const runFor = () => {
  console.log("--- Цикл FOR ---");
  for (let i = 1; i <= 5; i++) {
    console.log("Число:", i);
  }
};

// 2. Цикл while: сначала проверяет условие, потом выполняет
const runWhile = () => {
  console.log("--- Цикл WHILE ---");
  let i = 1; // Счетчик создаем снаружи
  while (i <= 5) {
    console.log("Число:", i);
    i++; // Обязательно увеличиваем, чтобы не зависнуть!
  }
};

// 3. Цикл do...while: сначала выполняет один раз, потом проверяет
const runDoWhile = () => {
  console.log("--- Цикл DO...WHILE ---");
  let i = 1;
  do {
    console.log("Число:", i);
    i++;
  } while (i <= 5);
};
</script>

<template>
  <div class="practice-box">
    <h2>Проверка циклов в консоли</h2>
    <p>Нажми на кнопки и открой консоль (F12), чтобы увидеть результат.</p>
    
    <div class="button-group">
      <button @click="runFor">Запустить For</button>
      <button @click="runWhile">Запустить While</button>
      <button @click="runDoWhile">Запустить Do...While</button>
    </div>
  </div>
</template>

<style scoped>
.practice-box {
  padding: 20px;
  border: 2px solid #34495e;
  border-radius: 12px;
  text-align: center;
}

.button-group {
  display: flex;
  gap: 10px;
  justify-content: center;
  margin-top: 20px;
}

button {
  padding: 10px 20px;
  font-weight: bold;
  cursor: pointer;
  background-color: #3eaf7c;
  color: white;
  border: none;
  border-radius: 6px;
  transition: background 0.3s;
}

button:hover {
  background-color: #33a06f;
}
</style>