<script setup>
// В этом задании логика в script не требуется, 
// так как мы работаем со статичным изображением и стилями.
</script>

<template>
  <div class="profile-container">
    <h3>Профиль пользователя</h3>
    
    <!-- Тег img с картинкой-заглушкой из интернета -->
    <img 
      src="https://papik.pro/uploads/posts/2023-02/1675518623_papik-pro-p-risunki-dlya-stima-1.jpg" 
      alt="Аватар пользователя" 
      class="avatar"
    >
    
    <p>Frontend Developer</p>
  </div>
</template>

<style scoped>
.profile-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 15px;
  margin-top: 40px;
  font-family: sans-serif;
}

/* Стилизация картинки по заданию */
.avatar {
  /* 1. Размер 150x150 пикселей */
  width: 150px;
  height: 150px;
  
  /* Важно: сохраняем пропорции, чтобы лицо не сплющилось */
  object-fit: cover; 

  /* 2. Полностью круглая форма */
  border-radius: 50%;

  /* 3. Яркая рамка толщиной 4px */
  border: 4px solid #ff4757; /* Яркий коралловый цвет */

  /* 4. Тень для эффекта "приподнятости" */
  /* Смещение по X, по Y, размытие, цвет с прозрачностью */
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.3);

  /* Плавный переход для бонуса (наведение) */
  transition: transform 0.3s ease, border-color 0.3s ease;
}

/* Бонус: эффект при наведении */
.avatar:hover {
  transform: scale(1.05); /* Картинка чуть увеличивается */
  border-color: #2ed573;   /* Рамка меняет цвет на зеленый */
  cursor: pointer;
}
</style>