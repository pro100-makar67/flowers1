<template>
  <section class="combo-section">
    <div class="combo-container">

      <h2 class="section-title">Вместе дешевле</h2>

      <div class="slider-viewport">
        <div
            class="slider-track"
            :style="{ transform: `translateX(-${currentIndex * 51}%)` }"
        >
          <div
              v-for="(combo, index) in comboItems"
              :key="index"
              class="combo-card"
          >
            <div class="combo-images-block">
              <div class="discount-badge" v-if="combo.discount">{{ combo.discount }}</div>

              <div class="single-product-zone">
                <div class="image-box">
                  <img :src="combo.item1.img" :alt="combo.item1.title" />
                </div>
                <h4 class="product-title">{{ combo.item1.title }}</h4>
                <p class="product-price">{{ combo.item1.price }} <span>грн</span></p>
              </div>

              <div class="plus-divider">+</div>

              <div class="single-product-zone">
                <div class="image-box">
                  <img :src="combo.item2.img" :alt="combo.item2.title" />
                </div>
                <h4 class="product-title">{{ combo.item2.title }}</h4>
                <p class="product-price">
                  <span class="old-inline-price" v-if="combo.item2.oldPrice">{{ combo.item2.oldPrice }}</span>
                  {{ combo.item2.price }} <span>грн</span>
                </p>
              </div>
            </div>

            <hr class="combo-hr" />

            <div class="combo-action-bar">
              <div class="total-price-group">
                <span class="save-badge">Экономия {{ combo.savings }} грн!</span>
                <div class="prices-row">
                  <span class="old-total">{{ combo.totalOldPrice }}</span>
                  <span class="new-total">{{ combo.totalPrice }} <span>грн</span></span>
                </div>
              </div>
              <button class="add-to-cart-btn">В корзину</button>
            </div>

          </div>
        </div>
      </div>

      <button
          class="slider-arrow arrow-left"
          @click="prevSlide"
          v-if="currentIndex > 0"
      >
        <svg width="8" height="14" viewBox="0 0 8 14" fill="none">
          <path d="M7 13L1 7L7 1" stroke="#23232C" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </button>

      <button
          class="slider-arrow arrow-right"
          @click="nextSlide"
          v-if="currentIndex < comboItems.length - 2"
      >
        <svg width="8" height="14" viewBox="0 0 8 14" fill="none">
          <path d="M1 13L7 7L1 1" stroke="#23232C" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </button>

    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

import bouquetImg from '../assets/rose5.svg'
import bouquetImg1 from '../assets/rose3.svg'
import candyImg from '../assets/candyImg.svg'
import candyImg1 from '../assets/candyImg1.svg'

const currentIndex = ref(0)

const comboItems = ref([
  {
    discount: '-25%',
    savings: '230',
    totalOldPrice: '1 490',
    totalPrice: '1 260',
    item1: { title: 'Букет №29 Роз Джумилия', price: '754', img: bouquetImg },
    item2: { title: 'Конфеты Raffaello Пиатта', price: '299', oldPrice: '340', img: candyImg }
  },
  {
    discount: '-25%',
    savings: '230',
    totalOldPrice: '1 290',
    totalPrice: '1 099',
    item1: { title: 'Букет # 29 Роз Джумилия', price: '754', img: bouquetImg1 },
    item2: { title: 'Конфеты Fererro Rocher', price: '649', oldPrice: '845', img: candyImg1 }
  },
  {
    discount: '-20%',
    savings: '300',
    totalOldPrice: '1 800',
    totalPrice: '1 500',
    item1: { title: 'Букет №29 Роз Джумилия', price: '900', img: bouquetImg },
    item2: { title: 'Конфеты Raffaello', price: '299', oldPrice: '340', img: candyImg }
  }
])

const nextSlide = () => {
  if (currentIndex.value < comboItems.value.length - 2) {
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
.combo-section {
  width: 100%;
  padding: 60px 0 80px 0;
  background-color: #f7f5f3;
}

.combo-container {
  max-width: 1240px;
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
  margin-bottom: 40px;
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

.combo-card {
  flex: 0 0 49%;
  background: #ffffff;
  box-sizing: border-box;
  padding: 35px 30px;
  display: flex;
  flex-direction: column;
  position: relative;
}

.combo-images-block {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  position: relative;
  width: 100%;
}

.discount-badge {
  position: absolute;
  top: -15px;
  left: -10px;
  width: 42px;
  height: 42px;
  border: 1px solid #c5b4a6;
  border-radius: 50%;
  background: #ffffff;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 11px;
  color: #bfa38f;
  z-index: 3;
}

.single-product-zone {
  width: 44%;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.image-box {
  width: 100%;
  height: 160px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 15px;
}

.image-box img {
  max-width: 100%;
  max-height: 100%;
  object-fit: contain;
}

.product-title {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 13px;
  font-weight: 300;
  color: #7A7A7F;
  margin: 0 0 10px 0;
  line-height: 1.4;
  min-height: 36px;
}

.product-price {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 15px;
  font-weight: 700;
  color: #23232C;
  margin: 0;
  display: flex;
  align-items: center;
  gap: 6px;
}

.product-price span {
  font-size: 12px;
  font-weight: 400;
}

.old-inline-price {
  font-size: 13px !important;
  color: #a5a5a9;
  text-decoration: line-through;
  font-weight: 300;
}

.plus-divider {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 24px;
  color: #d1c4bc;
  font-weight: 300;
  margin-top: 65px;
  user-select: none;
}

.combo-hr {
  border: none;
  border-top: 1px solid rgba(35, 35, 44, 0.08);
  margin: 25px 0 20px 0;
  width: 100%;
}

.combo-action-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 10px;
}

.total-price-group {
  display: flex;
  flex-direction: column;
}

.save-badge {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 12px;
  color: #ff5a86;
  font-weight: 400;
  margin-bottom: 4px;
}

.prices-row {
  display: flex;
  align-items: center;
  gap: 12px;
}

.old-total {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 16px;
  color: #a5a5a9;
  text-decoration: line-through;
  font-weight: 300;
}

.new-total {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 20px;
  font-weight: 700;
  color: #23232C;
}

.new-total span {
  font-size: 13px;
  font-weight: 400;
}

.add-to-cart-btn {
  background-color: #23232C;
  color: #ffffff;
  border: none;
  border-radius: 25px;
  padding: 12px 35px;
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 13px;
  font-weight: 400;
  cursor: pointer;
  transition: background-color 0.15s ease;
}

.add-to-cart-btn:hover {
  background-color: #3b3b45;
}

.slider-arrow {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  width: 40px;
  height: 40px;
  background-color: #ffffff;
  border: none;
  border-radius: 50%;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.05);
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  z-index: 10;
  transition: background-color 0.2s ease;
}

.slider-arrow:hover {
  background-color: #fcfbfa;
}

.arrow-left {
  left: -20px;
}

.arrow-right {
  right: -20px;
}
</style>