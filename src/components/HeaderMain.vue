<template>
  <div class="header-main">
    <div class="container header-main__container">

      <div class="header-main__phone">
        <div class="phone-wrapper">
          <span class="icon-placeholder">
            <img :src="iconPhone" alt="Phone" />
          </span>
          <span class="phone-number">+380 (98) 997-19-91</span>
          <span class="arrow-down">▼</span>
        </div>
        <a href="#" class="callback-link">Обратный звонок</a>
      </div>

      <div class="header-main__logo">
        <a href="/" class="logo-link">
          <div class="logo-wrapper">
            <img :src="logoImg" alt="Dicentra Flower" class="logo-icon" />
            <div class="logo-text-block">
              <span class="logo-title">DICENTRA</span>
              <span class="logo-subtitle">ОБИРАЙ СЕРЦЕМ</span>
            </div>
          </div>
        </a>
      </div>

      <div class="header-main__actions">
        <div class="action-item clickable">
          <span class="icon-placeholder">
            <img :src="iconSearch" alt="Search" />
          </span>
          <span>Поиск</span>
        </div>

        <div class="action-item clickable">
          <span class="icon-placeholder">
            <img :src="iconUser" alt="Cabinet" />
          </span>
          <span>Личный кабинет</span>
        </div>

        <div class="cart-item clickable">
          <span class="icon-placeholder">
            <img :src="iconCart" alt="Cart" />
          </span>
        </div>
      </div>

    </div>

    <nav class="header-nav">
      <div class="container header-nav__container">
        <a href="#" class="nav-link">БУКЕТЫ</a>
        <a href="#" class="nav-link">РОЗЫ</a>
        <a href="#" class="nav-link">ЦВЕТЫ</a>
        <a href="#" class="nav-link">ЦВЕТЫ В КОРОБКЕ</a>
        <a href="#" class="nav-link">ПОДАРКИ</a>
        <a href="#" class="nav-link">ТЮЛЬПАН</a>
        <a href="#" class="nav-link nav-link--promo">АКЦИИ</a>
      </div>
    </nav>
  </div>
</template>

<script setup>
import iconPhone from '@/components/icons/icon_phone.svg'
import logoImg from '@/components/icons/logo.svg' // Сюда подключаешь чистый SVG знак/логотип
import iconSearch from '@/components/icons/icon_search.svg'
import iconUser from '@/components/icons/icon_user.svg'
import iconCart from '@/components/icons/icon_cart.svg'
</script>

<style scoped>
.header-main {
  background-color: #ffffff;
  font-family: 'Museo Sans Cyrl', sans-serif;
  border-bottom: 1px solid #f5f5f5;
}

.header-main__container {
  display: flex;
  justify-content: space-between;
  align-items: center;
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px 15px;
}

/* Телефон и обратный звонок */
.header-main__phone {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.phone-wrapper {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 15px;
  font-weight: 700;
  color: #23232c;
}

.phone-number {
  letter-spacing: 0.5px;
}

.arrow-down {
  font-size: 8px;
  color: #23232c;
  margin-left: 2px;
}

.callback-link {
  font-size: 12px;
  color: #B69B89;
  text-decoration: none;
  padding-left: 26px;
}

/* Компоновка логотипа по макету */
.logo-link {
  text-decoration: none;
  display: block;
}

.logo-wrapper {
  display: flex;
  align-items: center;
  gap: 12px; /* Расстояние между знаком и текстом */
}

.logo-icon {
  height: 44px; /* Компактная высота иконки по макету */
  width: auto;
  display: block;
}

.logo-text-block {
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 2px;
}

.logo-title {
  font-size: 24px;
  font-weight: 400;
  color: #23232c;
  line-height: 100%;
  letter-spacing: 2px;
}

.logo-subtitle {
  font-size: 9px;
  color: #23232c;
  font-weight: 400;
  letter-spacing: 3.5px; /* Широкий разброс букв подписи */
  text-transform: uppercase;
  line-height: 100%;
}

/* Правый блок действий */
.header-main__actions {
  display: flex;
  align-items: center;
  gap: 25px;
  font-size: 14px;
  color: #23232c;
}

.action-item {
  display: flex;
  align-items: center;
  gap: 8px;
  transition: color 0.2s ease;
}

.action-item:hover {
  color: #B69B89;
  cursor: pointer;
}

.icon-placeholder {
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

.icon-placeholder img {
  width: 18px;
  height: 18px;
  object-fit: contain;
  display: block;
}

.cart-item {
  display: flex;
  align-items: center;
}

/* Нижний роутер / Навигация */
.header-nav {
  border-top: 1px solid #f5f5f5;
  padding: 14px 0;
}

.header-nav__container {
  display: flex;
  justify-content: center;
  gap: 40px;
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 15px;
}

.nav-link {
  font-size: 13px;
  font-weight: 900; /* Делаем шрифт толще, как на макете */
  color: #1a1a20; /* Более глубокий темный цвет */
  text-decoration: none;
  letter-spacing: 1.5px; /* Немного раздвигаем буквы меню для аккуратности */
  transition: color 0.2s ease;
}

.nav-link:hover {
  color: #B69B89;
}

.nav-link--promo {
  color: #ff5a92;
}

.nav-link--promo:hover {
  color: #ff2d74;
}

.clickable {
  cursor: pointer;
}
</style>