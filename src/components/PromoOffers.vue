<template>
  <section class="promo-section">
    <div class="promo-container">

      <h2 class="section-title">Акционные предложения</h2>

      <div class="cards-grid">
        <div
            v-for="(item, index) in promoItems"
            :key="index"
            class="product-card"
        >
          <div class="card-image-wrapper">
            <div class="discount-badge" v-if="item.discount">{{ item.discount }}</div>

            <div class="product-image" :style="{ backgroundImage: `url(${item.img})` }"></div>
          </div>

          <div class="card-info">
            <h4 class="product-title">{{ item.title }}</h4>

            <div class="price-block">
              <span class="old-price" v-if="item.oldPrice">{{ item.oldPrice }}</span>
              <p class="product-price">{{ item.price }} <span>грн</span></p>
            </div>

            <div class="hover-actions">
              <button class="to-cart-btn">В корзину</button>
              <a href="#" class="fast-order-link" @click.prevent>Быстрый заказ</a>
            </div>
          </div>
        </div>
      </div>

    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

// --- ИМПОРТ КАРТИНОК (Подставь свои файлы из папки assets) ---
import flowerImg1 from '@/assets/rose1.svg'
import flowerImg2 from '@/assets/rose2.svg'
import flowerImg3 from '@/assets/rose3.svg'
import flowerImg4 from '@/assets/rose4.svg'
import flowerImg5 from '@/assets/rose5.svg'

const promoItems = ref([
  { title: 'Букет № 29 Роз Джумилия', price: '649', oldPrice: '845', discount: '-25%', img: flowerImg1 },
  { title: 'Букет № 29 Роз Джумилия', price: '649', oldPrice: '845', discount: '-10%', img: flowerImg2 },
  { title: 'Букет № 29 Роз Джумилия', price: '649', oldPrice: '845', discount: '-25%', img: flowerImg3 },
  { title: 'Букет № 29 Роз Джумилия', price: '649', oldPrice: '845', discount: '-15%', img: flowerImg4 },
  { title: 'Букет № 29 Роз Джумилия', price: '649', oldPrice: '845', discount: '-25%', img: flowerImg5 }
])
</script>

<style scoped>
.promo-section {
  width: 100%;
  padding: 60px 0 100px 0;
  background-color: #fdfbfa;
}

.promo-container {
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
  margin-bottom: 45px;
}

.cards-grid {
  display: flex;
  width: 100%;
  gap: 15px;
  padding-bottom: 80px;
  margin-bottom: -80px;
}

.product-card {
  width: 20%;
  background-color: #ffffff;
  border-radius: 4px;
  display: flex;
  flex-direction: column;
  position: relative;
  transition: transform 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94),
  box-shadow 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94);
  z-index: 1;
  padding-bottom: 25px;
}

.product-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 35px rgba(0, 0, 0, 0.07);
  z-index: 5;
}

.card-image-wrapper {
  width: 100%;
  height: 240px;
  padding: 15px;
  box-sizing: border-box;
  position: relative;
}

.discount-badge {
  position: absolute;
  top: 15px;
  left: 15px;
  width: 40px;
  height: 40px;
  border: 1px solid #bfa38f;
  border-radius: 50%;
  background-color: #ffffff;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 11px;
  font-weight: 400;
  color: #bfa38f;
  z-index: 2;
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

.price-block {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
}

.old-price {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 14px;
  color: #a5a5a9;
  text-decoration: line-through;
  font-weight: 300;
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

.hover-actions {
  position: absolute;
  top: 100%;
  left: 0;
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;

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
  width: 85%;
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
</style>