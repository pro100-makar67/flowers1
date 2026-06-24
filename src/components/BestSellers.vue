<template>
  <section class="bestsellers-section">
    <div class="bestsellers-container">

      <h2 class="section-title">Наши бестселлеры</h2>

      <!-- ТАБЫ (ПЕРЕКЛЮЧАТЕЛИ КАТЕГОРИЙ) -->
      <div class="tabs-nav">
        <button
            v-for="(tab, index) in categories"
            :key="index"
            :class="['tab-btn', { 'active': currentCategoryIndex === index }]"
            @click="currentCategoryIndex = index"
        >
          {{ tab.name }}
        </button>
      </div>

      <!-- СЕТКА КАРТОЧЕК И СТРЕЛКИ -->
      <div class="slider-wrapper">

        <!-- КНОПКА-СТРЕЛКА ЛЕВАЯ -->
        <button class="slider-btn slider-btn--prev" @click="prevCategory" title="Предыдущий раздел">
          <svg width="8" height="14" viewBox="0 0 8 14" fill="none">
            <path d="M7 13L1 7L7 1" stroke="#23232C" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </button>

        <!-- Сетка карточек -->
        <div class="cards-grid">
          <div
              v-for="(bouquet, bIndex) in categories[currentCategoryIndex].items"
              :key="bIndex"
              class="product-card"
          >
            <!-- Контейнер картинки -->
            <div class="card-image-wrapper">
              <div class="product-image" :style="{ backgroundImage: `url(${bouquet.img})` }"></div>
            </div>

            <!-- Информационная часть карточки -->
            <div class="card-info">
              <h4 class="product-title">{{ bouquet.title }}</h4>
              <p class="product-price">{{ bouquet.price }} <span>грн</span></p>

              <!-- Элементы, всплывающие при ховере -->
              <div class="hover-actions">
                <button class="to-cart-btn">В корзину</button>
                <a href="#" class="fast-order-link" @click.prevent>Быстрый заказ</a>
              </div>
            </div>
          </div>
        </div>

        <!-- КНОПКА-СТРЕЛКА ПРАВАЯ -->
        <button class="slider-btn slider-btn--next" @click="nextCategory" title="Следующий раздел">
          <svg width="8" height="14" viewBox="0 0 8 14" fill="none">
            <path d="M1 13L7 7L1 1" stroke="#23232C" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </button>
      </div>

    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

// --- КАРТИНКИ ДЛЯ БУКЕТОВ (Пропиши свои файлы внутри папки assets) ---
import rose1 from '@/assets/rose1.svg'
import rose2 from '@/assets/rose2.svg'
import rose3 from '@/assets/rose3.svg'
import rose4 from '@/assets/rose4.svg'
import rose5 from '@/assets/rose5.svg'

import tulip1 from '@/assets/rose3.svg'
import tulip2 from '@/assets/rose2.svg'
import tulip3 from '@/assets/rose1.svg'
import tulip4 from '@/assets/rose5.svg'
import tulip5 from '@/assets/rose4.svg'

const categories = ref([
  {
    name: 'Розы',
    items: [
      { title: 'Букет №11 Роз спрей микс', price: '700', img: rose1 },
      { title: 'Букет №29 Роз Джумилия', price: '1 089', img: rose2 },
      { title: 'Букет №39 Эльторо', price: '1 500', img: rose3 },
      { title: 'Букет №3 Микс', price: '700', img: rose4 },
      { title: 'Букет №59 Роз Эльторо', price: '663', img: rose5 }
    ]
  },
  {
    name: 'Тюльпаны',
    items: [
      { title: 'Букет №41 Желтый закат', price: '950', img: tulip1 },
      { title: 'Букет №12 Пурпурный шик', price: '1 200', img: tulip2 },
      { title: 'Букет №5 Белая магия', price: '850', img: tulip3 },
      { title: 'Букет №18 Розовый рассвет', price: '1 100', img: tulip4 },
      { title: 'Букет №22 Весенний микс', price: '1 430', img: tulip5 }
    ]
  },
  {
    name: 'Хризантемы',
    items: [
      { title: 'Букет №33 Солнечный блик', price: '800', img: rose1 },
      { title: 'Букет №14 Белое облако', price: '1 150', img: rose2 },
      { title: 'Букет №9 Осенний вальс', price: '990', img: rose3 },
      { title: 'Букет №27 Нежный микс', price: '1 350', img: rose4 },
      { title: 'Букет №45 Кремовый сад', price: '720', img: rose5 }
    ]
  },
  {
    name: 'Микс',
    items: [
      { title: 'Микс №2 Цветочный фейерверк', price: '1 600', img: tulip1 },
      { title: 'Микс №7 Романтика', price: '2 100', img: tulip2 },
      { title: 'Микс №15 Пастельные тона', price: '1 450', img: tulip3 },
      { title: 'Микс №3 Праздничный', price: '1 850', img: tulip4 },
      { title: 'Микс №9 Королевский выбор', price: '3 200', img: tulip5 }
    ]
  }
])

const currentCategoryIndex = ref(0)

// Логика стрелки вперед: переключает вкладки по кругу
const nextCategory = () => {
  currentCategoryIndex.value = (currentCategoryIndex.value + 1) % categories.value.length
}

// Логика стрелки назад: переключает вкладки назад по кругу
const prevCategory = () => {
  currentCategoryIndex.value = (currentCategoryIndex.value - 1 + categories.value.length) % categories.value.length
}
</script>

<style scoped>
.bestsellers-section {
  width: 100%;
  padding: 60px 0 100px 0;
  background-color: #fdfbfa;
}

.bestsellers-container {
  max-width: 1240px;
  margin: 0 auto;
  padding: 0 20px;
  position: relative;
}

.section-title {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 28px;
  font-weight: 400;
  color: #23232C;
  text-align: center;
  margin-bottom: 30px;
}

.tabs-nav {
  display: flex;
  justify-content: center;
  gap: 25px;
  margin-bottom: 45px;
}

.tab-btn {
  background: none;
  border: none;
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 15px;
  font-weight: 400;
  color: #a5a5a9;
  cursor: pointer;
  padding-bottom: 6px;
  border-bottom: 2px solid transparent;
  transition: color 0.2s ease, border-color 0.2s ease;
}

.tab-btn:hover {
  color: #23232C;
}

.tab-btn.active {
  color: #23232C;
  border-bottom-color: #23232C;
}

.slider-wrapper {
  position: relative;
  display: flex;
  align-items: center;
  width: 100%;
}

/* ==========================================================================
   ИСПРАВЛЕННЫЕ СТИЛИ КАРТОЧЕК БЕСТСЕЛЛЕРОВ
   ========================================================================== */
.cards-grid {
  display: flex;
  width: 100%;
  gap: 15px;
  /* ВАЖНО: убрали overflow: hidden, чтобы действия при ховере не срезались вниз */
  padding-bottom: 80px; /* Запас снизу, чтобы вылетающая кнопка не налегала на блоки ниже */
  margin-bottom: -80px;
}

.product-card {
  width: 20%;
  background-color: #ffffff;
  border-radius: 4px;
  display: flex;
  flex-direction: column;
  position: relative;
  /* Мягкий переход для тени и трансформации */
  transition: transform 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94),
  box-shadow 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94);
  z-index: 1;
  padding-bottom: 25px;
}

/* Эффект полноценного раскрытия карточки */
.product-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 35px rgba(0, 0, 0, 0.07);
  z-index: 5; /* Карточка перекрывает соседей */
}

.card-image-wrapper {
  width: 100%;
  height: 240px;
  padding: 15px;
  box-sizing: border-box;
}

.product-image {
  width: 100%;
  height: 100%;
  background-size: contain;
  background-position: center;
  background-repeat: no-repeat;
}

.card-info {
  padding: 0 15px;
  text-align: center;
  position: relative;
}

.product-title {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 13px;
  font-weight: 300;
  color: #7A7A7F;
  line-height: 1.4;
  margin: 0 0 10px 0;
  min-height: 36px;
}

.product-price {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 18px;
  font-weight: 700;
  color: #23232C;
  margin: 0;
}

.product-price span {
  font-size: 13px;
  font-weight: 400;
}

/* Исправленный всплывающий ховер-блок с кнопками */
.hover-actions {
  position: absolute;
  top: 100%;
  left: 0;
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;

  /* Плавное проявление */
  opacity: 0;
  visibility: hidden;
  transform: translateY(5px);
  transition: opacity 0.25s ease, transform 0.25s ease, visibility 0.25s ease;

  background-color: #ffffff;
  padding: 12px 15px 20px 15px;
  border-bottom-left-radius: 4px;
  border-bottom-right-radius: 4px;
  box-shadow: 0 15px 35px rgba(0, 0, 0, 0.07);
}

/* При ховере на саму карточку — плавно показываем скрытую подложку с кнопкой */
.product-card:hover .hover-actions {
  opacity: 1;
  visibility: visible;
  transform: translateY(0);
}

.to-cart-btn {
  background-color: #23232C;
  color: #ffffff;
  border: none;
  border-radius: 20px;
  padding: 11px 35px;
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 13px;
  font-weight: 400;
  cursor: pointer;
  width: 85%; /* Делаем кнопку красивой и аккуратной по размеру текста */
  transition: background-color 0.2s ease;
}

.to-cart-btn:hover {
  background-color: #3b3b45;
}

.fast-order-link {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 12px;
  color: #bfa38f;
  text-decoration: none;
  border-bottom: 1px dashed #bfa38f;
  transition: color 0.2s ease;
}

.fast-order-link:hover {
  color: #ae917d;
}

/* БАЗОВЫЙ КЛАСС ДЛЯ СТРЕЛОК НАВИГАЦИИ */
.slider-btn {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  width: 44px;
  height: 44px;
  border-radius: 50%;
  background-color: #ffffff;
  border: none;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  z-index: 10;
  transition: transform 0.2s ease, background-color 0.2s ease;
}

.slider-btn:hover {
  transform: translateY(-50%) scale(1.05);
  background-color: #f5f5f5;
}

.slider-btn:active {
  transform: translateY(-50%) scale(0.95);
}

/* Позиционирование левой стрелки */
.slider-btn--prev {
  left: -22px;
}

/* Позиционирование правой стрелки */
.slider-btn--next {
  right: -22px;
}
</style>