<template>
  <div class="hero-block">

    <div class="hero-static-left">

      <svg class="hero-bg-svg" viewBox="0 0 385 480" fill="none" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="none">
        <rect width="100%" height="100%" fill="#2E2E36"/> </svg>

      <div class="slide-info">
        <h1 class="slide-title">
          <span>Только лучшие<br>букеты!</span>
        </h1>
        <p class="slide-subtitle">Круглосуточная доставка любви</p>
        <button class="slide-button">Выбрать букет</button>
      </div>
    </div>

    <div class="hero-slider-right">
      <div
          class="flower-image-slide"
          :style="{ backgroundImage: `url(${slides[currentSlide]})` }"
      ></div>
    </div>

    <div class="slider-navigation">
      <button class="slider-btn slider-btn--prev" @click="prevSlide">
        <svg width="8" height="14" viewBox="0 0 8 14" fill="none">
          <path d="M7 13L1 7L7 1" stroke="#23232C" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </button>
      <button class="slider-btn slider-btn--next" @click="nextSlide">
        <svg width="8" height="14" viewBox="0 0 8 14" fill="none">
          <path d="M1 13L7 7L1 1" stroke="#23232C" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

// Импортируем только растровые фотографии цветов (они через url() работают без багов)
import flowers1 from '@/assets/flowers1.svg'
import flowers2 from '@/assets/flowers2.svg'

const slides = [flowers1, flowers2]
const currentSlide = ref(0)

const nextSlide = () => {
  currentSlide.value = (currentSlide.value + 1) % slides.length
}

const prevSlide = () => {
  currentSlide.value = (currentSlide.value - 1 + slides.length) % slides.length
}
</script>

<style scoped>
.hero-block {
  position: relative;
  width: 100%;
  height: 480px;
  display: flex;
  background-color: #ffffff;
  overflow: hidden;
}

/* Статичная левая часть */
.hero-static-left {
  width: 32%;
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: 0 4%;
  box-sizing: border-box;
  position: relative;
  z-index: 2;
}

/* Стили для инлайнового SVG фона */
.hero-bg-svg {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 1;
}

/* Текст поверх фона */
.slide-info {
  position: relative;
  z-index: 3;
}

.slide-title {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 36px;
  font-weight: 700;
  color: #ffffff;
  line-height: 1.2;
  margin: 0 0 15px 0;
}

.slide-subtitle {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 14px;
  font-weight: 300;
  color: #a5a5a9;
  margin: 0 0 35px 0;
}

.slide-button {
  background-color: #bfa38f;
  color: #ffffff;
  border: none;
  padding: 14px 28px;
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 13px;
  font-weight: 400;
  border-radius: 25px;
  cursor: pointer;
  transition: background-color 0.2s ease;
}

.slide-button:hover {
  background-color: #ae917d;
}

/* Правая часть — изображение цветов */
.hero-slider-right {
  width: 68%;
  height: 100%;
  z-index: 1;
}

.flower-image-slide {
  width: 100%;
  height: 100%;
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  transition: background-image 0.2s ease-in-out;
}

/* Стрелки переключения */
.slider-navigation {
  position: absolute;
  left: 32%;
  bottom: 40px;
  display: flex;
  gap: 12px;
  transform: translateX(-50%);
  z-index: 10;
}

.slider-btn {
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
  transition: transform 0.2s ease, background-color 0.2s ease;
}

.slider-btn:hover {
  transform: scale(1.05);
  background-color: #f5f5f5;
}

.slider-btn--prev {
  background-color: rgba(255, 255, 255, 0.6);
}
.slider-btn--prev:hover {
  background-color: rgba(255, 255, 255, 0.9);
}
</style>