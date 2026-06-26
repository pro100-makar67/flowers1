<template>
  <section class="reviews-section">
    <div class="reviews-container">

      <h2 class="section-title">Отзывы клиентов</h2>

      <div class="slider-viewport">
        <div
            class="slider-track"
            :style="{ transform: `translateX(-${currentIndex * 51}%)` }"
        >
          <div
              v-for="(review, index) in reviews"
              :key="index"
              class="review-card"
          >
            <div class="quote-icon-box">
              <img :src="quotesImg" alt="Quotes" class="quote-img" v-if="quotesImg" />
              <span v-else class="quote-fallback">““</span>
            </div>

            <div class="review-content">
              <p class="review-text">{{ review.text }}</p>
              <h4 class="review-author">{{ review.author }}</h4>
            </div>
          </div>
        </div>
      </div>

      <div class="slider-controls">
        <button
            class="control-btn arrow-left"
            @click="prevSlide"
            :disabled="currentIndex === 0"
        >
          <svg width="8" height="14" viewBox="0 0 8 14" fill="none">
            <path d="M7 13L1 7L7 1" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </button>
        <button
            class="control-btn arrow-right"
            @click="nextSlide"
            :disabled="currentIndex >= reviews.length - 2"
        >
          <svg width="8" height="14" viewBox="0 0 8 14" fill="none">
            <path d="M1 13L7 7L1 1" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </button>
      </div>

    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'


import quotesImg from '../assets/quotes.svg'

const currentIndex = ref(0)

const reviews = ref([
  {
    text: 'Благодарю за быстрое и качественное оформление и доставку цветов, лилии превосходны!)',
    author: 'Анжела Романченко'
  },
  {
    text: 'Всем привет! Хочу порекомендовать ребят! Снегопад, а они все доставили вовремя! Молодцы!!!)))) Цветы очень свежие. Именинница довольна!!!',
    author: 'Olia Marchenko'
  },
  {
    text: 'Прекрасный сервис, заказываю уже третий раз. Всегда всё вовремя, букеты стоят очень долго. Спасибо флористам за душу, которую вкладывают!',
    author: 'Елена Витальевна'
  },
  {
    text: 'Очень удобный сайт и быстрая поддержка. Помогли определиться с выбором подарка, доставили буквально за час. Рекомендую!',
    author: 'Игорь К.'
  }
])

const nextSlide = () => {
  if (currentIndex.value < reviews.value.length - 2) {
    currentIndex.value++
  }
}

const prevSlide = () => {
  if (currentIndex.value > 0) {
    currentIndex.value--
  }
}
</script>

<style scoped>
.reviews-section {
  width: 100%;
  padding: 60px 0 90px 0;
  background-color: #f7f5f3;
  position: relative;
}

.reviews-container {
  max-width: 1140px;
  margin: 0 auto;
  padding: 0 20px;
  position: relative;
}

.section-title {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 24px;
  font-weight: 400;
  color: #23232C;
  text-align: center;
  margin-bottom: 45px;
  letter-spacing: 0.5px;
}

.slider-viewport {
  width: 100%;
  overflow: hidden;
}

.slider-track {
  display: flex;
  gap: 2%;
  transition: transform 0.45s cubic-bezier(0.25, 0.46, 0.45, 0.94);
  width: 100%;
}

.review-card {
  flex: 0 0 49%;
  background: #ffffff;
  box-sizing: border-box;
  padding: 40px 45px;
  display: flex;
  align-items: flex-start;
  gap: 25px;
  min-height: 180px;
}

.quote-icon-box {
  flex-shrink: 0;
  width: 40px;
}

.quote-img {
  width: 100%;
  height: auto;
  object-fit: contain;
}

.quote-fallback {
  font-size: 48px;
  line-height: 1;
  font-family: Georgia, serif;
  color: #ebdcd0;
  user-select: none;
  display: block;
  margin-top: -10px;
}

.review-content {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  height: 100%;
}

.review-text {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 14px;
  font-weight: 300;
  line-height: 1.6;
  color: #7A7A7F;
  margin: 0 0 20px 0;
}

.review-author {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 15px;
  font-weight: 700;
  color: #23232C;
  margin: 0;
}

.slider-controls {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  margin-top: 25px;
  padding-right: 10px;
}

.control-btn {
  width: 44px;
  height: 44px;
  border: none;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.2s ease;
}

.arrow-left {
  background-color: #a5a5a9;
  color: #ffffff;
}

.arrow-left:hover:not(:disabled) {
  background-color: #8e8e93;
}

.arrow-right {
  background-color: #23232C;
  color: #ffffff;
}

.arrow-right:hover:not(:disabled) {
  background-color: #3b3b45;
}

.control-btn:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

@media (max-width: 768px) {
  .review-card {
    flex: 0 0 100%;
    padding: 30px 25px;
  }
  .slider-track {
    transform: none !important;
    overflow-x: auto;
    scroll-snap-type: x mandatory;
  }
  .review-card {
    scroll-snap-align: start;
  }
  .slider-controls {
    display: none;
  }
}
</style>