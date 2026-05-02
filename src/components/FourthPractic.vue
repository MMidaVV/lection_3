<script setup>
import { ref } from 'vue'

// 1. Исходный массив цен
const oldPrices = ref([1000, 2500, 5000, 800])

// Реактивная переменная для хранения цен со скидкой
const salePrices = ref([])

// 2. Функция для расчета скидки
const applyDiscount = () => {
  // Метод .map() создает новый массив, умножая каждое число на 0.8
  salePrices.value = oldPrices.value.map(price => price * 0.8)
}
</script>

<template>
  <div class="practice-box">
    <h2>Акция: Скидка 20%</h2>
    
    <button @click="applyDiscount">Рассчитать новые цены</button>

    <div class="price-list">
      <!-- 3. Выводим старые и новые цены через v-for -->
      <div v-for="(price, index) in oldPrices" :key="index" class="price-row">
        <span class="old-price">Старая: {{ price }} ₽</span>
        <span class="arrow">→</span>
        <!-- Показываем новую цену только если массив salePrices уже заполнен -->
        <span v-if="salePrices.length > 0" class="new-price">
          Новая: {{ salePrices[index] }} ₽
        </span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.practice-box {
  padding: 20px;
  border: 1px solid #ddd;
  border-radius: 10px;
  max-width: 400px;
  margin: 20px auto;
  font-family: sans-serif;
}

button {
  background-color: #e74c3c;
  color: white;
  border: none;
  padding: 10px 15px;
  border-radius: 5px;
  cursor: pointer;
  margin-bottom: 20px;
}

.price-row {
  margin: 10px 0;
  display: flex;
  gap: 10px;
  align-items: center;
}

.old-price {
  text-decoration: line-through; /* Зачеркиваем старую цену */
  color: #888;
}

.new-price {
  color: #27ae60;
  font-weight: bold;
}

.arrow {
  color: #333;
}
</style>