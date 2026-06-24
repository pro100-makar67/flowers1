<template>
  <section class="filter-section">
    <div class="filter-bg-leaves"></div>

    <div class="filter-container">
      <h2 class="filter-title">Красивый букет — лучший подарок!</h2>
      <p class="filter-subtitle">Быстрый подбор (мы подберём вам идеальный вариант)</p>

      <div class="filter-form">

        <div class="dropdown-wrapper" ref="flowerDropdown">
          <div
              :class="[
              'dropdown-select',
              { 'dropdown-select--active': activeDropdown === 'flower' },
              { 'dropdown-select--up': openDirection === 'up' && activeDropdown === 'flower' }
            ]"
              @click="toggleDropdown('flower', $event)"
          >
            <span :class="{ 'placeholder-selected': selectedFlower }">
              {{ selectedFlower || 'Цветок' }}
            </span>
            <svg class="arrow-icon" width="10" height="6" viewBox="0 0 10 6" fill="none">
              <path d="M1 1L5 5L9 1" stroke="#23232C" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </div>
          <transition :name="openDirection === 'up' ? 'fade-slide-up' : 'fade-slide-down'">
            <ul
                :class="['dropdown-list', `dropdown-list--${openDirection}`]"
                v-if="activeDropdown === 'flower'"
            >
              <li
                  v-for="item in flowerOptions"
                  :key="item"
                  @click="selectOption('flower', item)"
                  :class="{ 'list-item--active': selectedFlower === item }"
              >
                {{ item }}
              </li>
            </ul>
          </transition>
        </div>

        <div class="dropdown-wrapper" ref="eventDropdown">
          <div
              :class="[
              'dropdown-select',
              { 'dropdown-select--active': activeDropdown === 'event' },
              { 'dropdown-select--up': openDirection === 'up' && activeDropdown === 'event' }
            ]"
              @click="toggleDropdown('event', $event)"
          >
            <span :class="{ 'placeholder-selected': selectedEvent }">
              {{ selectedEvent || 'Событие' }}
            </span>
            <svg class="arrow-icon" width="10" height="6" viewBox="0 0 10 6" fill="none">
              <path d="M1 1L5 5L9 1" stroke="#23232C" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </div>
          <transition :name="openDirection === 'up' ? 'fade-slide-up' : 'fade-slide-down'">
            <ul
                :class="['dropdown-list', `dropdown-list--${openDirection}`]"
                v-if="activeDropdown === 'event'"
            >
              <li
                  v-for="item in eventOptions"
                  :key="item"
                  @click="selectOption('event', item)"
                  :class="{ 'list-item--active': selectedEvent === item }"
              >
                {{ item }}
              </li>
            </ul>
          </transition>
        </div>

        <div class="dropdown-wrapper" ref="budgetDropdown">
          <div
              :class="[
              'dropdown-select',
              { 'dropdown-select--active': activeDropdown === 'budget' },
              { 'dropdown-select--up': openDirection === 'up' && activeDropdown === 'budget' }
            ]"
              @click="toggleDropdown('budget', $event)"
          >
            <span :class="{ 'placeholder-selected': selectedBudget }">
              {{ selectedBudget || 'Бюджет' }}
            </span>
            <svg class="arrow-icon" width="10" height="6" viewBox="0 0 10 6" fill="none">
              <path d="M1 1L5 5L9 1" stroke="#23232C" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </div>
          <transition :name="openDirection === 'up' ? 'fade-slide-up' : 'fade-slide-down'">
            <ul
                :class="['dropdown-list', `dropdown-list--${openDirection}`]"
                v-if="activeDropdown === 'budget'"
            >
              <li
                  v-for="item in budgetOptions"
                  :key="item"
                  @click="selectOption('budget', item)"
                  :class="{ 'list-item--active': selectedBudget === item }"
              >
                {{ item }}
              </li>
            </ul>
          </transition>
        </div>

        <button class="submit-filter-btn" @click="handleFilterSubmit">
          Подобрать
        </button>

      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const flowerOptions = ref(['Розы', 'Тюльпаны', 'Хризантемы', 'Микс']);
const eventOptions = ref(['День рождения', 'Свадьба', '14 февраля', 'День женщин']);
const budgetOptions = ref(['До 2000 грн', 'До 5000 грн', 'До 10000 грн']);

const selectedFlower = ref('')
const selectedEvent = ref('')
const selectedBudget = ref('')

const activeDropdown = ref(null)
const openDirection = ref('down') // 'down' или 'up'

const flowerDropdown = ref(null)
const eventDropdown = ref(null)
const budgetDropdown = ref(null)

// Метод проверки свободного места на экране
const toggleDropdown = (type, event) => {
  if (activeDropdown.value === type) {
    activeDropdown.value = null
    return
  }

  // Высчитываем положение нажатого селекта относительно вьюпорта
  const rect = event.currentTarget.getBoundingClientRect()
  const spaceBelow = window.innerHeight - rect.bottom

  // Примерная высота выпадающего списка (включая паддинги) ~ 190px
  const estimatedListHeight = 190

  // Если места снизу мало, открываем вверх
  if (spaceBelow < estimatedListHeight) {
    openDirection.value = 'up'
  } else {
    openDirection.value = 'down'
  }

  activeDropdown.value = type
}

const selectOption = (type, value) => {
  if (type === 'flower') selectedFlower.value = value
  if (type === 'event') selectedEvent.value = value
  if (type === 'budget') selectedBudget.value = value
  activeDropdown.value = null
}

const handleClickOutside = (event) => {
  if (
      activeDropdown.value &&
      !flowerDropdown.value?.contains(event.target) &&
      !eventDropdown.value?.contains(event.target) &&
      !budgetDropdown.value?.contains(event.target)
  ) {
    activeDropdown.value = null
  }
}

// При скролле пересчитываем позицию или просто закрываем, чтобы не ломать UI
const handleScroll = () => {
  if (activeDropdown.value) {
    activeDropdown.value = null
  }
}

const handleFilterSubmit = () => {
  console.log('Выбрано:', {
    flower: selectedFlower.value,
    event: selectedEvent.value,
    budget: selectedBudget.value
  })
}

onMounted(() => {
  document.addEventListener('click', handleClickOutside)
  window.addEventListener('scroll', handleScroll, { passive: true })
})

onUnmounted(() => {
  document.removeEventListener('click', handleClickOutside)
  window.removeEventListener('scroll', handleScroll)
})
</script>

<style scoped>
.filter-section {
  position: relative;
  width: 100%;
  background-color: #2e2e36;;
  padding: 60px 0 70px 0;
}

.filter-container {
  max-width: 1240px;
  margin: 0 auto;
  padding: 0 20px;
  position: relative;
  z-index: 10;
  text-align: center;
}

.filter-title {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 26px;
  font-weight: 400;
  color: #ffffff;
  margin: 0 0 12px 0;
}

.filter-subtitle {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 14px;
  color: #a5a5a9;
  font-weight: 300;
  margin: 0 0 40px 0;
}

.filter-form {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 15px;
  max-width: 950px;
  margin: 0 auto;
}

.dropdown-wrapper {
  position: relative;
  width: 24%;
}

.dropdown-select {
  background-color: #ffffff;
  height: 48px;
  padding: 0 25px;
  border-radius: 24px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  cursor: pointer;
  user-select: none;
  transition: background-color 0.2s ease;
}

.dropdown-select span {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 13px;
  color: #a5a5a9;
  font-weight: 300;
}

.dropdown-select span.placeholder-selected {
  color: #23232C;
  font-weight: 400;
}

.arrow-icon {
  transition: transform 0.25s ease;
}

.dropdown-select--active:not(.dropdown-select--up) .arrow-icon {
  transform: rotate(180deg);
}

.dropdown-select--up .arrow-icon {
  transform: rotate(-180deg);
}

.dropdown-list {
  position: absolute;
  left: 0;
  width: 100%;
  background-color: #ffffff;
  border-radius: 18px;
  padding: 10px 0;
  margin: 0;
  list-style: none;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.15);
  z-index: 999;
}

.dropdown-list--down {
  top: calc(100% + 8px);
}

.dropdown-list--up {
  bottom: calc(100% + 8px);
}

.dropdown-list li {
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 13px;
  color: #23232C;
  padding: 10px 25px;
  text-align: left;
  cursor: pointer;
  transition: background-color 0.15s ease;
}

.dropdown-list li:hover {
  background-color: #f7f5f4;
}

.dropdown-list li.list-item--active {
  color: #bfa38f;
  font-weight: 500;
  background-color: #fdfbfa;
}

.submit-filter-btn {
  width: 20%;
  height: 48px;
  background-color: #bfa38f;
  color: #ffffff;
  border: none;
  border-radius: 24px;
  font-family: 'Museo Sans Cyrl', sans-serif;
  font-size: 14px;
  font-weight: 400;
  cursor: pointer;
  transition: background-color 0.2s ease;
}

.submit-filter-btn:hover {
  background-color: #ae917d;
}

.fade-slide-down-enter-active, .fade-slide-down-leave-active {
  transition: opacity 0.2s ease, transform 0.2s ease;
}
.fade-slide-down-enter-from, .fade-slide-down-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}

.fade-slide-up-enter-active, .fade-slide-up-leave-active {
  transition: opacity 0.2s ease, transform 0.2s ease;
}
.fade-slide-up-enter-from, .fade-slide-up-leave-to {
  opacity: 0;
  transform: translateY(10px);
}
</style>