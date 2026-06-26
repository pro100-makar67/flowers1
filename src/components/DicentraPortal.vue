<template>
  <section class="portal-section">
    <div class="portal-container">

      <h2 class="portal-main-title">Портал Dicentra</h2>

      <div class="articles-grid">
        <article v-for="(article, index) in articles" :key="index" class="article-card">
          <div class="article-img-wrapper">
            <img :src="article.img" :alt="article.title" v-if="article.img" />
            <div v-else class="img-placeholder"></div>
          </div>

          <h3 class="article-title">{{ article.title }}</h3>
          <p class="article-desc">{{ article.desc }}</p>
        </article>
      </div>

      <div class="portal-action">
        <button class="see-all-btn" @click="handleSeeAll">Смотреть все</button>
      </div>

    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

import portalImg1 from '../assets/sukulent.svg'
import portalImg2 from '../assets/wedding.svg'
import portalImg3 from '../assets/pioni.svg'

const articles = ref([
  {
    img: portalImg1,
    title: 'Уход за суккулентами',
    desc: 'Суккуленты в последнее время стали чрезвычайно популярными, на подоконниках можно все чаще можно увидеть экзотические растения.'
  },
  {
    img: portalImg2,
    title: 'Оформление свадеб',
    desc: 'Свадебная флористика – это не просто великолепный букет невесты. Это целое искусство создания волшебного свадебного торжества.'
  },
  {
    img: portalImg3,
    title: 'Пионы – украшение сада',
    desc: 'Пион — многолетнее кустистое растение. В больших садах их лучше сажать группами, причем расстояние между растениями сохраняется 60-100 см.'
  }
])

const handleSeeAll = () => {
  console.log('Нажата кнопка: Смотреть все')
}
</script>

<style scoped>
.portal-section {
  width: 100%;
  padding: 60px 0 80px 0;
  background-color: #f7f5f3;
}

.portal-container {
  max-width: 1140px;
  margin: 0 auto;
  padding: 0 20px;
}

.portal-main-title {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 24px;
  font-weight: 400;
  color: #23232C;
  text-align: center;
  margin-bottom: 40px;
  letter-spacing: 0.5px;
}

.articles-grid {
  display: flex;
  justify-content: space-between;
  gap: 30px;
  margin-bottom: 45px;
}

.article-card {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.article-img-wrapper {
  width: 100%;
  height: 180px;
  overflow: hidden;
  margin-bottom: 25px;
  background-color: #eade text;
  background-color: rgba(35, 35, 44, 0.05);
}

.article-img-wrapper img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.4s ease;
}

.article-card:hover .article-img-wrapper img {
  transform: scale(1.04);
}

.article-title {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 17px;
  font-weight: 800;
  color: #23232C;
  margin: 0 0 12px 0;
  cursor: pointer;
  transition: color 0.25s ease;
}

.article-card:hover .article-title {
  color: #bfa38f;
}

.article-desc {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 13px;
  font-weight: 300;
  line-height: 1.6;
  color: #7A7A7F;
  margin: 0;
  max-width: 90%;
}

.portal-action {
  display: flex;
  justify-content: center;
}

.see-all-btn {
  background-color: #23232C;
  color: #ffffff;
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 14px;
  font-weight: 400;
  padding: 15px 45px;
  border: none;
  border-radius: 25px;
  cursor: pointer;
  transition: background-color 0.2s ease, transform 0.1s ease;
}

.see-all-btn:hover {
  background-color: #3b3b45;
}

.see-all-btn:active {
  transform: scale(0.98);
}

@media (max-width: 868px) {
  .articles-grid {
    flex-direction: column;
    gap: 40px;
  }

  .article-img-wrapper {
    height: 240px;
  }

  .article-desc {
    max-width: 100%;
  }
}
</style>