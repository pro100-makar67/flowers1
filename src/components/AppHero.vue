<template>
  <section class="hero">
    <div class="hero__content">
      <h1 class="hero__title">Только лучшие<br>букеты!</h1>
      <p class="hero__subtitle">Круглосуточная доставка любви</p>
      <button class="hero__btn">Выбрать букет</button>
    </div>

    <div class="hero__image-wrapper">
      <div class="hero__slider-controls">
        <button class="slider-arrow prev">‹</button>
        <button class="slider-arrow next">›</button>
      </div>
    </div>
  </section>
</template>

<script setup>
// В будущем тут можно объявить реактивный массив с картинками
// и менять их по клику на стрелки slider-arrow
</script>

<style scoped>
.hero {
  display: flex;
  height: 550px; /* Примерная высота секции */
  width: 100%;
}

.hero__content {
  flex: 0 0 40%; /* Занимает ровно 40% ширины */
  background-color: #22222a; /* Темный оттенок */
  color: #white;
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding-left: 10%; /* Сдвиг текста вправо для красоты */
}

.hero__title {
  font-size: 3rem;
  line-height: 1.2;
  margin-bottom: 15px;
}

.hero__btn {
  background-color: #c4a48c; /* Бежевый цвет кнопки */
  border: none;
  padding: 12px 30px;
  border-radius: 25px;
  cursor: pointer;
  align-self: flex-start; /* Чтобы кнопка не растягивалась */
}

.hero__image-wrapper {
  flex: 0 0 60%;
  background-url: url('@/assets/flowers.jpg') no-repeat center/cover;
  position: relative;
}

.hero__slider-controls {
  position: absolute;
  bottom: 10%;
  left: -30px; /* Эффект наплыва стрелок на темную сторону */
  display: flex;
  gap: 15px;
}

.slider-arrow {
  width: 50px;
  height: 50px;
  border-radius: 50%;
  border: none;
  background-color: #fff;
  cursor: pointer;
  font-size: 1.5rem;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
}
</style>