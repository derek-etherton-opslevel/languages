<template>
  <div class="calendar-container">
    <div class="calendar-header">
      <button @click="previousMonth" class="nav-button">
        <svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor">
          <path d="M12.707 5.293a1 1 0 010 1.414L9.414 10l3.293 3.293a1 1 0 01-1.414 1.414l-4-4a1 1 0 010-1.414l4-4a1 1 0 011.414 0z"/>
        </svg>
      </button>
      
      <h2 class="month-year">
        {{ currentMonthName }} {{ currentYear }}
      </h2>
      
      <button @click="nextMonth" class="nav-button">
        <svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor">
          <path d="M7.293 14.707a1 1 0 010-1.414L10.586 10 7.293 6.707a1 1 0 011.414-1.414l4 4a1 1 0 010 1.414l-4 4a1 1 0 01-1.414 0z"/>
        </svg>
      </button>
    </div>

    <div class="weekdays">
      <div v-for="day in weekdays" :key="day" class="weekday">
        {{ day }}
      </div>
    </div>

    <div class="days-grid">
      <div
        v-for="(day, index) in calendarDays"
        :key="index"
        :class="[
          'day-cell',
          { 'other-month': !day.isCurrentMonth },
          { 'today': day.isToday },
          { 'selected': day.isSelected }
        ]"
        @click="selectDay(day)"
      >
        {{ day.day }}
      </div>
    </div>

    <button @click="goToToday" class="today-button">
      {{ t('calendar.today') }}
    </button>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { useI18n } from 'vue-i18n'

const { t } = useI18n()

const currentDate = ref(new Date())
const selectedDate = ref(new Date())

const currentMonth = computed(() => currentDate.value.getMonth())
const currentYear = computed(() => currentDate.value.getFullYear())

const monthNames = [
  'months.january',
  'months.february',
  'months.march',
  'months.april',
  'months.may',
  'months.june',
  'months.july',
  'months.august',
  'months.september',
  'months.october',
  'months.november',
  'months.december'
]

const weekdayKeys = [
  'weekdays.sunday',
  'weekdays.monday',
  'weekdays.tuesday',
  'weekdays.wednesday',
  'weekdays.thursday',
  'weekdays.friday',
  'weekdays.saturday'
]

const currentMonthName = computed(() => t(monthNames[currentMonth.value]))

const weekdays = computed(() => weekdayKeys.map(key => t(key)))

const calendarDays = computed(() => {
  const days = []
  const firstDay = new Date(currentYear.value, currentMonth.value, 1)
  const lastDay = new Date(currentYear.value, currentMonth.value + 1, 0)
  const prevLastDay = new Date(currentYear.value, currentMonth.value, 0)
  
  const firstDayOfWeek = firstDay.getDay()
  const lastDateOfMonth = lastDay.getDate()
  const prevLastDate = prevLastDay.getDate()
  
  const today = new Date()
  today.setHours(0, 0, 0, 0)
  
  // Previous month days
  for (let i = firstDayOfWeek; i > 0; i--) {
    days.push({
      day: prevLastDate - i + 1,
      isCurrentMonth: false,
      isToday: false,
      isSelected: false,
      date: new Date(currentYear.value, currentMonth.value - 1, prevLastDate - i + 1)
    })
  }
  
  // Current month days
  for (let i = 1; i <= lastDateOfMonth; i++) {
    const date = new Date(currentYear.value, currentMonth.value, i)
    date.setHours(0, 0, 0, 0)
    
    const isToday = date.getTime() === today.getTime()
    const isSelected = date.getTime() === selectedDate.value.getTime()
    
    days.push({
      day: i,
      isCurrentMonth: true,
      isToday,
      isSelected,
      date
    })
  }
  
  // Next month days to fill the grid
  const remainingDays = 42 - days.length
  for (let i = 1; i <= remainingDays; i++) {
    days.push({
      day: i,
      isCurrentMonth: false,
      isToday: false,
      isSelected: false,
      date: new Date(currentYear.value, currentMonth.value + 1, i)
    })
  }
  
  return days
})

const previousMonth = () => {
  currentDate.value = new Date(currentYear.value, currentMonth.value - 1)
}

const nextMonth = () => {
  currentDate.value = new Date(currentYear.value, currentMonth.value + 1)
}

const goToToday = () => {
  const today = new Date()
  currentDate.value = new Date(today)
  selectedDate.value = new Date(today)
  selectedDate.value.setHours(0, 0, 0, 0)
}

const selectDay = (day) => {
  selectedDate.value = new Date(day.date)
  if (!day.isCurrentMonth) {
    currentDate.value = new Date(day.date)
  }
}
</script>

<style scoped>
.calendar-container {
  background: white;
  border-radius: 16px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  padding: 30px;
  width: 100%;
  max-width: 500px;
}

.calendar-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
}

.month-year {
  font-size: 24px;
  font-weight: 600;
  color: #333;
}

.nav-button {
  background: #667eea;
  border: none;
  border-radius: 8px;
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  color: white;
  transition: all 0.3s ease;
}

.nav-button:hover {
  background: #5568d3;
  transform: scale(1.05);
}

.nav-button:active {
  transform: scale(0.95);
}

.weekdays {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 8px;
  margin-bottom: 10px;
}

.weekday {
  text-align: center;
  font-weight: 600;
  color: #667eea;
  padding: 10px 0;
  font-size: 14px;
}

.days-grid {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 8px;
  margin-bottom: 20px;
}

.day-cell {
  aspect-ratio: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 8px;
  cursor: pointer;
  font-size: 14px;
  font-weight: 500;
  transition: all 0.2s ease;
  color: #333;
}

.day-cell:hover {
  background: #f0f0f0;
  transform: scale(1.05);
}

.day-cell.other-month {
  color: #ccc;
}

.day-cell.today {
  background: #667eea;
  color: white;
  font-weight: 700;
}

.day-cell.today:hover {
  background: #5568d3;
}

.day-cell.selected {
  background: #764ba2;
  color: white;
  font-weight: 700;
}

.day-cell.selected:hover {
  background: #633a87;
}

.today-button {
  width: 100%;
  padding: 12px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

.today-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.4);
}

.today-button:active {
  transform: translateY(0);
}
</style>

