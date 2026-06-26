<template>
  <div>
    <HeaderTop />
    <HeaderMain />
    <MainSlider />

    <section class="about-section">
      <div class="about-bg-flower" :style="{ backgroundImage: `url(${aboutBgFlower})` }"></div>

      <div class="about-container">
        <h2 class="about-main-title">
          Ми створили Dicentra для того, щоб вам більше не довелося думати, як саме краще висловити свої почуття.
        </h2>

        <div class="about-grid">
          <div class="about-card">
            <div class="about-card-image" :style="{ backgroundImage: `url(${aboutImg1})` }"></div>
            <h3 class="about-card-title">Сервис с первой секунды</h3>
            <p class="about-card-text">
              Мы скрупулезно контролируем все этапы взаимодействия с нашими клиентами, от момента оформления заказа до его полного выполнения.
            </p>
          </div>

          <div class="about-card card-offset">
            <div class="about-card-image" :style="{ backgroundImage: `url(${aboutImg2})` }"></div>
            <h3 class="about-card-title">Вау-ассортимент</h3>
            <p class="about-card-text about-card-text--italic">
              И здесь тоже нам не до шуток!)))
            </p>
            <p class="about-card-subtext">
              4676 видов срезанных цветов и около 100 видов горшечных растений.
            </p>
          </div>
        </div>
      </div>
    </section>
    <BestSellers />
    <AboutFeatures />
    <PromoOffers />
    <FlowerFilter />
    <ComboSlider />
    <CategoriesGrid/>
    <ReviewSlider/>
    <IntsagramFeed/>
    <DicentraPortal/>
    <SeoDescription/>
    <MainFooter/>

  </div>
</template>

<script setup>
import HeaderTop from './components/HeaderTop.vue'
import HeaderMain from './components/HeaderMain.vue'
import MainSlider from '@/components/MainSlider.vue'
import BestSellers from '@/components/BestSellers.vue'
import AboutFeatures from '@/components/AboutFeatures.vue'
import PromoOffers from '@/components/PromoOffers.vue'
import FlowerFilter from '@/components/FlowerFilter.vue'
import ComboSlider from '@/components/ComboSlider.vue'
import MainFooter from './components/MainFooter.vue'

import aboutBgFlower from '@/assets/Vector.svg'
import aboutImg1 from '@/assets/service.svg'
import aboutImg2 from '@/assets/tulpani.svg'
import CategoriesGrid from "@/components/CategoriesGrid.vue";
import ReviewSlider from "@/components/ReviewSlider.vue";
import IntsagramFeed from "@/components/IntsagramFeed.vue";
import DicentraPortal from "@/components/DicentraPortal.vue";
import SeoDescription from "@/components/SeoDescription.vue";
</script>

<style>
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