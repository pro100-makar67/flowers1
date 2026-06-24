<template>
  <div class="header-top">
    <div class="container header-top__container">

      <div class="header-top__group">
        <div class="header-top__item">
          <span class="icon-placeholder">
            <img :src="iconMoon" alt="Moon" />
          </span>
          <span>Ночная доставка</span>
          <span class="icon-info-placeholder">i</span>
        </div>

        <div class="header-top__item clickable">
          <span class="icon-placeholder">
            <img :src="iconNavigation" alt="Location" />
          </span>
          <span class="accent-text">Киев</span>
        </div>

        <a href="#" class="header-top__link">Магазины</a>

        <div class="header-top__item clickable dropdown" @click.stop="toggleDropdown">
          <span>Валюта: </span>
          <span class="accent-text">{{ currentCurrency }}</span>

          <span class="icon-placeholder arrow accent-text" :class="{ 'arrow--open': isDropdownOpen }">
            ▼
          </span>

          <transition name="fade">
            <ul v-if="isDropdownOpen" class="dropdown-menu">
              <li @click.stop="selectCurrency('UAH')">UAH</li>
              <li @click.stop="selectCurrency('RUB')">RUB</li>
            </ul>
          </transition>
        </div>
      </div>

      <div class="header-top__group">
        <a href="#" class="header-top__link">О нас</a>
        <a href="#" class="header-top__link">Доставка и оплата</a>
        <a href="#" class="header-top__link">Контакты</a>

        <div class="header-top__item clickable">
          <span class="icon-placeholder">
            <img :src="iconAperture" alt="Aperture" />
          </span>
          <span>Заказ по фото</span>
        </div>

        <a href="#" class="header-top__link accent-text">Українською</a>
        <a href="#" class="header-top__link highlight">Корпоративным клиентам</a>
      </div>

    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

// Импортируем твои SVG-файлы из папки assets
import iconMoon from './icons/icon_moon.svg'
import iconNavigation from './icons/icon_navigation.svg'
import iconAperture from './icons/icon_aperture.svg'

const isDropdownOpen = ref(false)
const currentCurrency = ref('UAH')

const toggleDropdown = () => {
  isDropdownOpen.value = !isDropdownOpen.value
}

const selectCurrency = (currency) => {
  currentCurrency.value = currency
  isDropdownOpen.value = false
}

const closeDropdown = () => {
  isDropdownOpen.value = false
}

onMounted(() => {
  window.addEventListener('click', closeDropdown)
})

onUnmounted(() => {
  window.removeEventListener('click', closeDropdown)
})
</script>

<style scoped>
.header-top {
  background-color: #23232c;
  color: #bcbcbc;
  font-family: 'Museo Sans Cyrl 100', sans-serif;
  font-size: 14px;
  font-weight: normal;
  line-height: 100%;
  letter-spacing: 0;
  padding: 12px 0;
  border-bottom: 1px solid #2e2e3a;
  position: relative;
  z-index: 100;
}

.header-top__container {
  display: flex;
  justify-content: space-between;
  align-items: center;
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 15px;
}

.header-top__group {
  display: flex;
  align-items: center;
  gap: 20px;
}

.header-top__item {
  display: flex;
  align-items: center;
  gap: 6px;
}

/* Ограничиваем размеры картинок, чтобы они не разносили хедер */
.icon-placeholder {
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

.icon-placeholder img {
  width: 14px;
  height: 14px;
  display: block;
  object-fit: contain;
}

.icon-info-placeholder {
  font-style: italic;
  font-family: serif;
  font-size: 11px;
  color: #626275;
  margin-left: -2px;
}

.header-top__link {
  color: #bcbcbc;
  text-decoration: none;
  transition: color 0.2s ease;
}

.header-top__link:hover,
.clickable:hover {
  color: #ffffff;
  cursor: pointer;
}

.dropdown {
  position: relative;
  user-select: none;
  display: inline-flex;
  gap: 4px !important;
}

.arrow {
  font-size: 9px;
  transition: transform 0.2s ease;
}

.arrow--open {
  transform: rotate(180deg);
}

.dropdown-menu {
  position: absolute;
  top: calc(100% + 10px);
  left: 0;
  background-color: #2e2e3a;
  border: 1px solid #444455;
  border-radius: 4px;
  list-style: none;
  padding: 5px 0;
  min-width: 80px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
}

.dropdown-menu li {
  padding: 8px 12px;
  color: #bcbcbc;
  transition: all 0.2s ease;
}

.dropdown-menu li:hover {
  background-color: #3e3e4f;
  color: #ffffff;
  cursor: pointer;
}

.highlight {
  font-weight: 500;
  color: #ffffff;
}

.accent-text {
  color: #B69B89 !important;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.2s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>