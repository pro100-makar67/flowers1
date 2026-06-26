<template>
  <section class="categories-section">
    <div class="categories-container">

      <div class="grid-column col-left">
        <div class="text-block">
          <p class="section-desc">
            Квіти – це не просто подарунок з приводу, це – ще один спосіб підкреслити вашу унікальність.
          </p>
        </div>

        <div class="category-card item-bouquets">
          <div class="img-wrapper">
            <img :src="imgBouquets" alt="Букеты" />
          </div>
          <h3 class="card-title">Букеты</h3>
          <p class="card-text">Найвіжіші та найкрутіші букети завжди в наявності у нас на сайті. Замовляйте</p>
        </div>

        <div class="category-card item-services">
          <div class="img-wrapper">
            <img :src="imgServices" alt="Услуги" />
          </div>
          <h3 class="card-title">Услуги</h3>
        </div>
      </div>

      <div class="grid-column col-center">
        <div class="category-card item-roses">
          <div class="img-wrapper">
            <img :src="imgRoses" alt="Розы" />
            <div class="hover-icon">
              <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
                <path d="M12 21C16.9706 21 21 16.9706 21 12C21 7.02944 16.9706 3 12 3C7.02944 3 3 7.02944 3 12C3 16.9706 7.02944 21 12 21Z" stroke="#ffffff" stroke-width="1.5"/>
              </svg>
            </div>
          </div>
          <h3 class="card-title">Розы</h3>
          <p class="card-text">Букет із троянд можна без кінця доповнювати іншими рослинами та елементами: вони завжди ідеальні – як у поєднанні, так і самостійно</p>
        </div>

        <div class="category-card item-plants">
          <div class="img-wrapper">
            <img :src="imgPlants" alt="Комнатные растения" />
          </div>
          <h3 class="card-title">Комнатные растения</h3>
          <p class="card-text">Букет із троянд можна без кінця доповнювати іншими рослинами та елементами: вони завжди ідеальні – як у поєднанні, так і самостійно</p>
        </div>
      </div>

      <div class="grid-column col-right">
        <div class="category-card item-flowers">
          <div class="img-wrapper">
            <img :src="imgFlowers" alt="Цветы" />
          </div>
          <h3 class="card-title">Цветы</h3>
          <p class="card-text">Подаруйте коханим і близьким букет квітів, покажіть їм свои справжні почуття ❤️</p>
        </div>

        <div class="category-card item-gifts">
          <div class="img-wrapper">
            <img :src="imgGifts" alt="Подарки" />
          </div>
          <h3 class="card-title">Подарки</h3>
          <p class="card-text">Букет із троянд можна без кінця доповнювати іншими рослинами та елементами: вони завжди ідеальні – як у поєднанні, так і самостійно</p>
        </div>
      </div>

    </div>
  </section>
</template>

<script setup>
import imgBouquets from '../assets/grid1.svg'
import imgServices from '../assets/grid2.svg'
import imgRoses from '../assets/grid3.svg'
import imgPlants from '../assets/grid4.svg'
import imgFlowers from '../assets/grid5.svg'
import imgGifts from '../assets/grid6.svg'
</script>

<style scoped>
.categories-section {
  width: 100%;
  padding: 40px 0 60px 0;
  background-color: #ffffff;
  position: relative;
  overflow: hidden;
}

.categories-container {
  max-width: 1140px;
  margin: 0 auto;
  padding: 0 20px;
  display: flex;
  justify-content: space-between;
  gap: 30px;
  position: relative;
  z-index: 2;
}

.grid-column {
  flex: 1;
  display: flex;
  flex-direction: column;
}

.col-left { gap: 35px; }
.col-center { gap: 35px; padding-top: 40px; }
.col-right { gap: 35px; padding-top: 80px; }

.text-block {
  padding-bottom: 10px;
}

.section-desc {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 15px;
  font-weight: 300;
  line-height: 1.6;
  color: #23232C;
  margin: 0;
}

.category-card {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  width: 100%;
  cursor: pointer; /* Делаем всю карточку кликабельной на вид */
}

.img-wrapper {
  width: 100%;
  height: 190px;
  overflow: hidden;
  margin-bottom: 15px;
  position: relative;
  background-color: #f7f5f3;
}

.img-wrapper img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.4s ease;
}

/* Эффект зума картинки при наведении на карточку */
.category-card:hover .img-wrapper img {
  transform: scale(1.03);
}

.item-bouquets .img-wrapper { height: 260px; }
.item-services .img-wrapper { height: 120px; }
.item-roses .img-wrapper { height: 150px; }

.hover-icon {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  display: flex;
  align-items: center;
  justify-content: center;
  pointer-events: none;
}

/* ИЗМЕНЕННЫЕ СТИЛИ ЗАГОЛОВКОВ */
.card-title {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 19px;
  font-weight: 700; /* Сделал жирнее (было 600) */
  color: #23232C;
  margin: 0 0 8px 0;
  transition: color 0.25s ease; /* Плавная смена цвета */
}

/* Ховер эффект: при наведении на карточку заголовок окрашивается в коричневый */
.category-card:hover .card-title {
  color: #bfa38f;
}

.card-text {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 12px;
  font-weight: 300;
  line-height: 1.5;
  color: #7A7A7F;
  margin: 0;
  max-width: 90%;
}

@media (max-width: 768px) {
  .categories-container {
    flex-direction: column;
    gap: 40px;
  }
  .col-center, .col-right {
    padding-top: 0;
  }
  .img-wrapper, .item-bouquets .img-wrapper, .item-services .img-wrapper {
    height: 220px;
  }
}
</style>