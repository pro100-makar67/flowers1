<template>
  <div>
    <HeaderTop />
    <HeaderMain />
    <MainSlider />

    <section class="about-section">
      <div class="about-bg-flower" :style="{ backgroundImage: `url(${aboutBgFlower})` }"></div>

      <div class="about-container">
        <h2 class="about-main-title">

        </h2>

        <div class="about-grid">
          <div class="about-card">
            <div class="about-card-image" :style="{ backgroundImage: `url(${aboutImg1})` }"></div>
            <h3 class="about-card-title">Склад-шоурум</h3>
            <p class="about-card-text">
              Необычное словосочетание, не правда ли?<br> Согласны, а ведь это еще и ____ квадратных <br> метров,  куда можно прийти/-приехать/-прилететь<br> в любой день недели, выбрать понравившийся<br> цветок и выпить вкуснейший кофе.
            </p>
          </div>

          <div class="about-card card-offset">
            <div class="about-card-image" :style="{ backgroundImage: `url(${aboutImg2})` }"></div>
            <h3 class="about-card-title">Флористы — альтруисты</h3>
            <p class="about-card-subtext">
              Если вы еще до сих пор не знаете, кто такой<br> альтруист, есть отличный предлог погуглить ;) Ведь<br> наши флористы всегда в курсе последних трендов в<br> создании букетов, всегда учитывают ваши пожелания<br> и помимо цветка, заворачивают в упаковку еще и<br> частичку своей души :)

            </p>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
import aboutBgFlower from '@/assets/Vector.svg'
import aboutImg1 from '@/assets/sklad.svg'
import aboutImg2 from '@/assets/listi.svg'
</script>

<style>
/* Сброс базовых отступов браузера */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
body {
  margin: 0;
  padding: 0;
  background-color: #f9f9f9;
}

.about-section {
  position: relative;
  width: 100%;
  padding: 110px 0 130px 0;
  background-color: #ffffff;
  overflow: hidden;
}

.about-bg-flower {
  position: absolute;
  top: 60px;
  right: calc(50% - 640px);
  width: 580px;
  height: 580px;
  background-size: contain;
  background-position: right center;
  background-repeat: no-repeat;
  pointer-events: none;
  z-index: 1;
}

.about-container {
  max-width: 1240px;
  margin: 0 auto;
  padding: 0 20px;
  position: relative;
  z-index: 2;
}

.about-main-title {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 26px;
  font-weight: 400;
  color: #23232C;
  line-height: 1.45;
  max-width: 580px;
  margin-bottom: 75px;
}

.about-grid {
  display: flex;
  justify-content: flex-start;
  gap: 130px;
}

.about-card {
  width: 480px;
}

.card-offset {
  margin-top: 140px;
}

.about-card-image {
  width: 100%;
  height: 290px;
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  margin-bottom: 28px;
}

.about-card-title {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 20px;
  font-weight: 700;
  color: #23232C;
  margin: 0 0 14px 0;
}

/* Описание */
.about-card-text {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 14px;
  font-weight: 300;
  color: #7A7A7F;
  line-height: 1.6;
  margin: 0;
}

.about-card-text--italic {
  font-style: italic;
  color: #7A7A7F;
  margin-bottom: 12px;
}

.about-card-subtext {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 14px;
  font-weight: 300;
  color: #A5A5A9;
  line-height: 1.6;
  margin: 0;
}
</style>