<template>
  <div class="app">
    <header class="app__header">
      <h1 class="app__title">Демонстрация компонента-календаря</h1>
      <p class="app__subtitle">
        Примеры использования переиспользуемого компонента Calendar с различными
        настройками
      </p>
    </header>

    <main class="app__main">
      <!-- Демо 1: Базовый календарь -->
      <section class="app__demo-section">
        <h2 class="app__demo-title">
          <span class="app__demo-number">1</span>
          Базовый календарь с текущей датой
        </h2>
        <p class="app__demo-description">
          Простое использование компонента без дополнительных пропсов
        </p>

        <div class="app__demo-content">
          <Calendar @date-selected="handleDateSelected" />
        </div>
      </section>

      <!-- Демо 2: Встроенный календарь -->
      <section class="app__demo-section">
        <h2 class="app__demo-title">
          <span class="app__demo-number">2</span>
          Встроенный календарь без поля ввода
        </h2>
        <p class="app__demo-description">
          Календарь всегда открыт и встроен в страницу
        </p>

        <div class="app__demo-content">
          <Calendar :always-open="true" @date-selected="handleDateSelected" />
        </div>
      </section>

      <!-- Демо 3: Календарь с начальной датой -->
      <section class="app__demo-section">
        <h2 class="app__demo-title">
          <span class="app__demo-number">3</span>
          Календарь с заданной начальной датой
        </h2>
        <p class="app__demo-description">
          Можно изменить начальную дату через поле ввода
        </p>

        <div class="app__demo-controls">
          <label for="custom-date" class="app__date-label">
            Начальная дата:
          </label>
          <input
            id="custom-date"
            type="date"
            v-model="customDate"
            @change="handleCustomDateChange"
            class="app__date-field"
          />
        </div>

        <div class="app__demo-content">
          <Calendar
            :initial-date="customDate"
            :default-language="'en'"
            @date-selected="handleDateSelected"
          />
        </div>
      </section>

      <!-- Демо 4: Календарь на русском языке -->
      <section class="app__demo-section">
        <h2 class="app__demo-title">
          <span class="app__demo-number">4</span>
          Календарь на русском языке
        </h2>
        <p class="app__demo-description">Демонстрация локализации компонента</p>

        <div class="app__demo-content">
          <Calendar
            :default-language="'ru'"
            @date-selected="handleDateSelected"
          />
        </div>
      </section>

      <!-- Информация о выбранной дате -->
      <aside v-if="selectedDate" class="app__selected-info">
        <h3 class="app__selected-title">Выбранная дата</h3>
        <p class="app__selected-date">{{ selectedDate }}</p>
      </aside>
    </main>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import Calendar from './components/Calendar.vue';

// Выбранная дата от любого календаря
const selectedDate = ref<string | null>(null);

// Кастомная дата для демонстрации initialDate пропа
const customDate = ref<string>('2024-06-15');

// Обработка выбора даты
const handleDateSelected = (date: string) => {
  selectedDate.value = date;
  console.log('Выбрана дата:', date);
};

// Обработка изменения даты в поле ввода
const handleCustomDateChange = (event: Event) => {
  const target = event.target as HTMLInputElement;
  customDate.value = target.value;
};
</script>

<style scoped>
.app {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
}

.app__header {
  text-align: center;
  margin-bottom: 50px;
  padding: 50px 30px;
  background: #667eea;
  color: white;
}

.app__title {
  font-size: 3rem;
  font-weight: 700;
  margin-bottom: 20px;
}

.app__subtitle {
  font-size: 1.3rem;
  max-width: 700px;
  margin: 0 auto;
}

.app__main {
  margin-bottom: 60px;
}

.app__demo-section {
  margin-bottom: 40px;
  padding: 35px;
  background: white;
  border: 1px solid #e9ecef;
  text-align: center;
}

.app__demo-title {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 20px;
  margin-bottom: 20px;
  font-size: 1.8rem;
  font-weight: 600;
}

.app__demo-number {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 45px;
  height: 45px;
  background: #3498db;
  color: white;
  border-radius: 50%;
  font-size: 1.3rem;
  font-weight: 700;
}

.app__demo-description {
  margin-bottom: 30px;
  font-size: 1.1rem;
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
}

.app__demo-content {
  display: flex;
  justify-content: center;
  align-items: center;
  margin: 20px 0;
}

.app__demo-controls {
  margin-bottom: 30px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 20px;
}

.app__date-label {
  font-weight: 600;
  font-size: 1.2rem;
}

.app__date-field {
  padding: 15px 20px;
  border: 2px solid #e9ecef;
  border-radius: 12px;
  font-size: 1rem;
  min-width: 200px;
}

.app__selected-info {
  margin: 50px auto;
  padding: 30px;
  background: #e8f5e8;
  border-left: 6px solid #27ae60;
  text-align: center;
  max-width: 500px;
}

.app__selected-title {
  margin-bottom: 20px;
  font-size: 1.5rem;
  font-weight: 700;
}

.app__selected-date {
  font-size: 1.8rem;
  font-weight: 800;
  margin: 0;
}
</style>
