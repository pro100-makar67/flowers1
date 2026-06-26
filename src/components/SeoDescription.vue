<template>
  <section class="seo-section">
    <div class="seo-container">

      <h2 class="seo-title">Доставка цветов в Киеве круглосуточно</h2>

      <p class="seo-text visible-text">
        Ускоренный ритм жизни не всегда позволяет лично отправиться в магазин и выбрать букет для любимой женщины,
        близких или коллег. Доставка цветов по Киеву решит эту проблему: вам не придется тратить время на поиски салона со
        свежими цветами и опаздывать на торжество.
      </p>

      <div class="expandable-wrapper" :class="{ 'is-expanded': isExpanded }">
        <div class="text-content">
          <p class="seo-text">
            Удобнее приобрести срезанные или комнатные растения в режиме онлайн. В нашем каталоге можно выбрать готовые
            букеты или оформить заказ цветочной композиции по фото. А экспресс-доставка свежих цветов займет до 2 часов.
          </p>
          <p class="seo-text">
            Охапка роскошных роз, скромные ромашки или даже один цветок неизменно вызывают бурю эмоций и улыбку у
            адресата. Нежные ароматные растения способны растопить сердце неприступной красавицы, порадовать начальника,
            растрогать маму, жену или бабушку. В пользу покупки букета в магазине цветов с доставкой говорят такие факты:
          </p>
        </div>

        <div class="easter-egg-wrapper" v-if="isExpanded">
          <img src="../assets/mellstroy.svg" alt="Пасхалка" class="mellstroy-pic" />
        </div>
      </div>

      <div class="seo-action">
        <button class="toggle-btn" @click="toggleExpand">
          {{ isExpanded ? 'СВЕРНУТЬ' : 'РАЗВЕРНУТЬ' }}
        </button>
      </div>

    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const isExpanded = ref(false)

const toggleExpand = () => {
  isExpanded.value = !isExpanded.value
}
import mellstroyImg from '../assets/mellstroy.svg'
</script>

<style scoped>
.seo-section {
  width: 100%;
  padding: 60px 0 60px 0;
  background-color: #ffffff;
}

.seo-container {
  max-width: 960px;
  margin: 0 auto;
  padding: 0 20px;
  text-align: center;
}

.seo-title {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 20px;
  font-weight: 800;
  color: #23232C;
  margin-bottom: 25px;
}

.seo-text {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 14px;
  font-weight: 300;
  line-height: 1.7;
  color: #7A7A7F;
  margin: 0 0 20px 0;
}


.expandable-wrapper {
  max-height: 95px;
  overflow: hidden;
  position: relative;
  transition: max-height 0.6s cubic-bezier(0.4, 0, 0.2, 1);
  -webkit-mask-image: linear-gradient(to bottom, black 20%, transparent 100%);
  mask-image: linear-gradient(to bottom, black 20%, transparent 100%);
}

.expandable-wrapper.is-expanded {
  max-height: 1200px;
  -webkit-mask-image: none;
  mask-image: none;
}
.easter-egg-wrapper {
  margin: 30px auto 10px auto;
  display: flex;
  justify-content: center;
  align-items: center;
}

.easter-egg-wrapper img {
  max-width: 100%;
  height: auto;
  border-radius: 8px;
}

.seo-action {
  margin-top: 20px;
}

.toggle-btn {
  background: none;
  border: none;
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 13px;
  font-weight: 700;
  color: #bfa38f;
  letter-spacing: 1px;
  cursor: pointer;
  padding: 10px 20px;
  transition: color 0.2s, transform 0.1s;
}

.toggle-btn:hover {
  color: #a38774;
}

.toggle-btn:active {
  transform: scale(0.96);
}
</style>