<template>
  <footer class="main-footer">
    <div class="footer-container">

      <!-- 1 Колонка: Описание -->
      <div class="footer-col col-about">
        <h4 class="col-title">Dicentra.ua</h4>
        <p class="about-text">
          Мы знаем, что дарим не просто цветы, а вашу любовь. На самом деле, мы передаем чувства, когда собираем и доставляем букет.
        </p>
        <p class="about-text">
          Любовь — это поступки. Любовь не передать словами.
        </p>
        <div class="copyright">
          © Дицентра 2018 Все права защищены
        </div>
      </div>

      <!-- 2 Колонка: Клиентам -->
      <div class="footer-col">
        <h4 class="col-title">Клиентам</h4>
        <ul class="footer-links">
          <li><a href="#">Доставка и оплата</a></li>
          <li><a href="#">Контакты</a></li>
          <li><a href="#">Замена и возврат</a></li>
          <li><a href="#">Акции</a></li>
        </ul>

        <!-- Заказ по фото -->
        <div class="order-by-photo">
          <svg class="photo-icon" width="18" height="18" viewBox="0 0 24 24" fill="none">
            <circle cx="12" cy="12" r="10" stroke="currentColor" stroke-width="1.5"/>
            <path d="M12 8V16M8 12H16" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
          </svg>
          <span class="photo-text">Заказ по фото</span>
        </div>
      </div>

      <!-- 3 Колонка: Компания -->
      <div class="footer-col">
        <h4 class="col-title">Компания</h4>
        <ul class="footer-links">
          <li><a href="#">О нас</a></li>
          <li><a href="#">Магазины</a></li>
          <li><a href="#">Отзывы</a></li>
          <li><a href="#">Портал</a></li>
        </ul>
      </div>

      <!-- 4 Колонка: Подписка и соцсети -->
      <div class="footer-col col-subscribe">
        <h4 class="col-title subscribe-title">Будьте в курсе последних новостей</h4>

        <!-- Форма подписки -->
        <form @submit.prevent="handleSubscribe" class="subscribe-form">
          <input type="email" placeholder="Ваш email" required class="subscribe-input" />
          <button type="submit" class="subscribe-submit-btn">
            <!-- Иконка бумажного самолетика / стрелочки -->
            <svg width="14" height="14" viewBox="0 0 14 14" fill="none">
              <path d="M13 1L1 6L6 8L13 1ZM13 1L8 13L6 8L13 1Z" stroke="#bfa38f" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </button>
        </form>

        <!-- Социальные сети -->
        <div class="footer-socials">
          <a href="#" class="social-circle" target="_blank" aria-label="Facebook">
            <svg width="10" height="18" viewBox="0 0 10 18" fill="none">
              <path d="M9 1H6.5C5.4 1 4.5 1.9 4.5 3V5.5H2V8.5H4.5V17H7.5V8.5H10L11 5.5H7.5V3.9C7.5 3.4 7.9 3 8.4 3H10V1Z" fill="currentColor"/>
            </svg>
          </a>
          <a href="#" class="social-circle" target="_blank" aria-label="Instagram">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none">
              <rect x="2" y="2" width="20" height="20" rx="5" stroke="currentColor" stroke-width="1.5"/>
              <circle cx="12" cy="12" r="5" stroke="currentColor" stroke-width="1.5"/>
              <circle cx="18.5" cy="5.5" r="1" fill="currentColor"/>
            </svg>
          </a>
        </div>
      </div>

    </div>
  </footer>
</template>

<script setup>
const handleSubscribe = () => {
  console.log('Email отправлен!')
}
</script>

<style scoped>
.main-footer {
  width: 100%;
  background-color: #2b2a33; /* Тёмно-графитовый оттенок подвала */
  color: #ffffff;
  padding: 60px 0 50px 0;
  position: relative;
  overflow: hidden;

  /* Подключение фоновых листьев справа снизу */
  background-image: url('../assets/footer-leaves.png');
  background-repeat: no-repeat;
  background-position: right bottom;
  background-size: auto 90%;
}

.footer-container {
  max-width: 1140px;
  margin: 0 auto;
  padding: 0 20px;
  display: flex;
  justify-content: space-between;
  gap: 30px;
}

.footer-col {
  flex: 1;
  display: flex;
  flex-direction: column;
}

.col-about {
  flex: 1.5; /* Первая колонка немного шире */
}

.col-subscribe {
  flex: 1.5; /* Колонка подписки тоже пошире */
}

/* Жирные заголовки колонок */
.col-title {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 15px;
  font-weight: 800; /* Хорошая плотная жирность */
  color: #ffffff;
  margin: 0 0 25px 0;
  letter-spacing: 0.3px;
}

.subscribe-title {
  font-size: 16px;
  line-height: 1.3;
  max-width: 250px;
}

/* Описание */
.about-text {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 13px;
  font-weight: 300;
  line-height: 1.6;
  color: #a5a5a9; /* Приглушенный серый текст */
  margin: 0 0 15px 0;
}

.copyright {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 12px;
  color: #7a7a7f;
  margin-top: auto; /* Прижимает копирайт к самому низу */
  padding-top: 20px;
}

/* Ссылки */
.footer-links {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.footer-links a {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 13px;
  font-weight: 300;
  color: #a5a5a9;
  text-decoration: none;
  transition: color 0.2s ease;
}

.footer-links a:hover {
  color: #bfa38f; /* Ссылка красится в фирменный золотисто-коричневый */
}

/* Блок "Заказ по фото" */
.order-by-photo {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-top: 30px;
  color: #ffffff;
  cursor: pointer;
  transition: color 0.2s ease;
}

.order-by-photo:hover {
  color: #bfa38f;
}

.photo-text {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 13px;
  font-weight: 800; /* Жирный текст */
}

/* Форма подписки */
.subscribe-form {
  position: relative;
  width: 100%;
  max-width: 280px;
  margin-bottom: 30px;
}

.subscribe-input {
  width: 100%;
  box-sizing: border-box;
  background-color: #ffffff;
  border: none;
  border-radius: 25px; /* Закругленное поле ввода */
  padding: 14px 45px 14px 20px;
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 13px;
  color: #23232C;
  outline: none;
}

.subscribe-input::placeholder {
  color: #a5a5a9;
}

.subscribe-submit-btn {
  position: absolute;
  right: 6px;
  top: 50%;
  transform: translateY(-50%);
  background: none;
  border: none;
  width: 34px;
  height: 34px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* Соцсети в кружочках */
.footer-socials {
  display: flex;
  gap: 12px;
}

.social-circle {
  width: 38px;
  height: 38px;
  border: 1px solid rgba(165, 165, 169, 0.4);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #a5a5a9;
  transition: all 0.2s ease;
}

.social-circle:hover {
  color: #ffffff;
  border-color: #ffffff;
  background-color: rgba(255, 255, 255, 0.05);
}

/* Адаптив для планшетов и телефонов */
@media (max-width: 868px) {
  .footer-container {
    flex-direction: column;
    gap: 40px;
    text-align: center;
  }
  .col-title {
    margin-bottom: 15px;
  }
  .subscribe-title {
    max-width: 100%;
  }
  .subscribe-form {
    margin: 0 auto 25px auto;
  }
  .order-by-photo, .footer-socials {
    justify-content: center;
  }
  .copyright {
    margin-top: 20px;
  }
}
</style>