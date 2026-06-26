<template>
  <section class="insta-section">
    <div class="insta-container">

      <div class="insta-box">
        <div class="insta-info">
          <div class="insta-text">
            <h2 class="insta-title">Dicentra <br> в Instagram</h2>
            <a href="https://instagram.com/dicentraflowers" target="_blank" class="insta-link">
              @dicentraflowers
            </a>
          </div>

          <div class="insta-nav">
            <button class="nav-btn btn-prev" @click="handlePrev">
              <svg width="6" height="10" viewBox="0 0 6 10" fill="none">
                <path d="M5 9L1 5L5 1" stroke="white" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
              </svg>
            </button>
            <button class="nav-btn btn-next" @click="handleNext">
              <svg width="6" height="10" viewBox="0 0 6 10" fill="none">
                <path d="M1 9L5 5L1 1" stroke="white" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
              </svg>
            </button>
          </div>
        </div>

        <div class="insta-photos">
          <div v-for="(photo, index) in instaPhotos" :key="index" class="insta-photo-card">
            <div class="photo-wrapper">
              <img :src="photo.src" alt="Instagram photo" v-if="photo.src" />
              <div v-else class="photo-placeholder"></div>
            </div>
          </div>
        </div>
      </div>

    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

import photo1 from '../assets/baba.svg'
import photo2 from '../assets/cvetoshki.svg'
import photo3 from '../assets/baba2.svg'

const instaPhotos = ref([
  { src: photo1 },
  { src: photo2 },
  { src: photo3 }
])

const handlePrev = () => {
  console.log('Prev photos')
}

const handleNext = () => {
  console.log('Next photos')
}
</script>

<style scoped>
.insta-section {
  width: 100%;
  padding: 40px 0 80px 0;
  background-color: #ffffff;
}

.insta-container {
  max-width: 1140px;
  margin: 0 auto;
  padding: 0 20px;
}

.insta-box {
  border: 1px solid rgba(35, 35, 44, 0.1);
  display: flex;
  padding: 50px 60px;
  align-items: center;
  gap: 40px;
}

.insta-info {
  flex: 0 0 200px;
  display: flex;
  flex-direction: column;
  gap: 40px;
}

/* Выкрутил жирность на полную (900) */
.insta-title {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 22px;
  font-weight: 900;
  color: #23232C;
  line-height: 1.3;
  margin: 0 0 10px 0;
}

.insta-link {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 14px;
  color: #bfa38f;
  text-decoration: none;
  font-weight: 300;
  transition: opacity 0.2s;
}

.insta-link:hover {
  opacity: 0.7;
}

.insta-nav {
  display: flex;
  gap: 12px;
}

.nav-btn {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  border: none;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: transform 0.2s;
}

.btn-prev { background-color: #a5a5a9; }
.btn-next { background-color: #23232C; }
.nav-btn:hover { transform: scale(1.05); }

.insta-photos {
  flex-grow: 1;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 15px;
}

.insta-photo-card {
  width: 100%;
}

.photo-wrapper {
  width: 100%;
  padding-bottom: 100%;
  position: relative;
  overflow: hidden;
  background-color: #f7f5f3;
}

.photo-wrapper img {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.5s ease;
}

.photo-wrapper:hover img {
  transform: scale(1.05);
}

@media (max-width: 992px) {
  .insta-box {
    flex-direction: column;
    padding: 30px;
    text-align: center;
  }
  .insta-info {
    flex: none;
    align-items: center;
    gap: 20px;
  }
  .insta-photos {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 576px) {
  .insta-photos {
    grid-template-columns: 1fr;
  }
}
</style>