<template>
  <header class="header">
    <div class="header__top">
      <div class="container header__top-inner">
        <div class="header__top-left">
          <span>🌙 Ночная доставка</span>
          <span>📍 Киев</span>
        </div>
        <div class="header__top-right">
          <a href="#">О нас</a>
          <a href="#">Доставка и оплата</a>
          <a href="#">Контакты</a>
        </div>
      </div>
    </div>

    <div class="header__main container">
      <div class="header__contacts">
        <a href="tel:+380989971991">+38 (098) 997-19-91</a>
        <button class="btn-callback">Обратный звонок</button>
      </div>

      <div class="header__logo">
        <img src="#" alt="DICENTRA ОБИРАЙ СЕРЦЕМ" />
      </div>

      <div class="header__actions">
        <div class="search-bar">Поиск</div>
        <div class="user-menu">Личный кабинет</div>
        <div class="cart">🛒 <span class="cart-count">89</span></div>
      </div>
    </div>

    <nav class="header__nav container">
      <ul>
        <li><a href="#">БУКЕТЫ</a></li>
        <li><a href="#">РОЗЫ</a></li>
        <li><a href="#">ЦВЕТЫ</a></li>
        <li><a href="#">ЦВЕТЫ В КОРОБКЕ</a></li>
        <li><a href="#">ПОДАРКИ</a></li>
        <li><a href="#">ТЮЛЬПАН</a></li>
        <li class="sale"><a href="#">АКЦИИ</a></li>
      </ul>
    </nav>
  </header>
</template>

<script setup>
// Здесь пока чистый Composition API, логику (поиск, открытие корзины) добавишь позже
</script>

<style scoped>
/* Добавляй стили с использованием Flexbox для выравнивания в строку */
.header__top {
  background-color: #1a1a24;
  color: #fff;
  font-size: 12px;
  padding: 8px 0;
}
.header__top-inner, .header__main {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.header__nav ul {
  display: flex;
  justify-content: center;
  list-style: none;
  gap: 20px;
  padding: 15px 0;
}
.header__nav a {
  text-decoration: none;
  color: #000;
  font-weight: bold;
}
.sale a {
  color: #ff4a85; /* Розовый цвет для Акций */
}
</style>