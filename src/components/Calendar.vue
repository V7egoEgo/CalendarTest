<template>
  <div class="calendar">
    <div class="calendar__header">
      <h3 class="calendar__title">Выберите дату</h3>
      <div class="calendar__language-selector">
        <label for="language-select">Язык:</label>
        <select
          id="language-select"
          v-model="currentLang"
          @change="changeLanguage"
        >
          <option value="ru">Русский</option>
          <option value="en">English</option>
        </select>
      </div>
    </div>
    <div class="calendar__datepicker">
      <Datepicker
        v-if="currentLang === 'ru'"
        :key="`ru-${currentLang}`"
        v-model="selectedDate"
        :locale="'ru'"
        :format="formatDate"
        :enable-time-picker="false"
        :auto-apply="true"
        :close-on-auto-apply="false"
        :placeholder="placeholderText"
        :dark="false"
        :teleport="true"
        :inline="alwaysOpen"
        @update:model-value="handleDateChange"
      />

      <Datepicker
        v-if="currentLang === 'en'"
        :key="`en-${currentLang}`"
        v-model="selectedDate"
        :locale="'en'"
        :format="formatDate"
        :enable-time-picker="false"
        :auto-apply="true"
        :close-on-auto-apply="false"
        :placeholder="placeholderText"
        :dark="false"
        :teleport="true"
        :inline="alwaysOpen"
        @update:model-value="handleDateChange"
      />
    </div>

    <div v-if="selectedDate" class="calendar__selected-info">
      <h4 class="calendar__selected-title">Выбранная дата:</h4>
      <p class="calendar__selected-date">
        {{ formatDateForDisplay(selectedDate) }}
      </p>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue';
import Datepicker from '@vuepic/vue-datepicker';
import '@vuepic/vue-datepicker/dist/main.css';

interface Props {
  initialDate?: string | null;
  defaultLanguage?: 'ru' | 'en';
  alwaysOpen?: boolean;
}

const props = withDefaults(defineProps<Props>(), {
  initialDate: null,
  defaultLanguage: 'ru',
  alwaysOpen: false,
});

const emit = defineEmits<{
  'date-selected': [date: string];
}>();

const selectedDate = ref<Date | null>(null);
const currentLang = ref<'ru' | 'en'>('ru');

const placeholders = {
  ru: 'Выберите дату',
  en: 'Select date',
};

// Получаем текст плейсхолдера в зависимости от выбранного языка
const placeholderText = computed(() => {
  return placeholders[currentLang.value];
});

// Форматируем дату в формат YYYY-MM-DD
const formatDate = (date: Date | null) => {
  if (!date) return '';
  const year = date.getFullYear();
  const month = String(date.getMonth() + 1).padStart(2, '0');
  const day = String(date.getDate()).padStart(2, '0');
  return `${year}-${month}-${day}`;
};

// Форматируем дату для отображения пользователю
const formatDateForDisplay = (date: Date | null) => {
  if (!date) return '';
  const year = date.getFullYear();
  const month = String(date.getMonth() + 1).padStart(2, '0');
  const day = String(date.getDate()).padStart(2, '0');
  return `${year}-${month}-${day}`;
};

// Отправляем событие о выборе даты родительскому компоненту
const emitDateSelected = (date: Date) => {
  const formattedDate = formatDateForDisplay(date);
  emit('date-selected', formattedDate);
};

// Обрабатываем изменение даты в календаре
const handleDateChange = (date: Date | null) => {
  if (date) {
    emitDateSelected(date);
  }
};

// Сохраняем выбранный язык в localStorage
const changeLanguage = () => {
  localStorage.setItem('calendar-language', currentLang.value);
};

// Инициализируем календарь при монтировании компонента
const initializeCalendar = () => {
  const savedLang = localStorage.getItem('calendar-language') as 'ru' | 'en' | null;
  currentLang.value = savedLang || props.defaultLanguage;

  if (props.initialDate) {
    const dateRegex = /^\d{4}-\d{2}-\d{2}$/;
    if (dateRegex.test(props.initialDate)) {
      const date = new Date(props.initialDate);
      if (!isNaN(date.getTime())) {
        selectedDate.value = date;
        emitDateSelected(date);
      }
    }
  } else {
    const today = new Date();
    selectedDate.value = today;
    emitDateSelected(today);
  }
};

onMounted(() => {
  initializeCalendar();
});

// Публичные методы для внешнего использования
defineExpose({
  // Устанавливает дату из строки
  setDate: (dateString: string) => {
    const date = new Date(dateString);
    if (!isNaN(date.getTime())) {
      selectedDate.value = date;
      emitDateSelected(date);
    }
  },
  // Возвращает выбранную дату в формате строки
  getSelectedDate: () => {
    return selectedDate.value
      ? formatDateForDisplay(selectedDate.value)
      : null;
  },
});
</script>
