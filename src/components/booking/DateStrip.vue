<script setup lang="ts">
import { computed, ref, nextTick } from 'vue'
import dayjs from 'dayjs'

const modelValue = defineModel<dayjs.Dayjs>({
  default: () => dayjs(),
})

const scrollContainer = ref<HTMLElement | null>(null)

const dates = computed(() => {
  const startOfMonth = modelValue.value.startOf('month')
  const daysInMonth = modelValue.value.daysInMonth()
  return Array.from({ length: daysInMonth }).map((_, i) =>
    startOfMonth.add(i, 'day')
  )
})

const monthYear = computed(() => modelValue.value.format('MMMM YYYY'))

const today = dayjs().startOf('day')

const isDateDisabled = (date: dayjs.Dayjs) => {
  return date.isBefore(today, 'day')
}

const goToPreviousDay = () => {
  const newDate = modelValue.value.subtract(1, 'day')
  if (!isDateDisabled(newDate)) {
    modelValue.value = newDate
    scrollToSelectedDate()
  }
}

const goToNextDay = () => {
  modelValue.value = modelValue.value.add(1, 'day')
  scrollToSelectedDate()
}

const selectDate = (date: dayjs.Dayjs) => {
  if (!isDateDisabled(date)) {
    modelValue.value = date
    scrollToSelectedDate()
  }
}

const scrollToSelectedDate = async () => {
  await nextTick()
  if (scrollContainer.value) {
    const selectedButton = scrollContainer.value.querySelector('.bg-blue-600')
    if (selectedButton) {
      selectedButton.scrollIntoView({ behavior: 'smooth', block: 'nearest', inline: 'center' })
    }
  }
}
</script>

<template>
  <div class="space-y-4">
    <h2 class="text-center text-lg font-medium text-gray-700">{{ monthYear }}</h2>
    
    <div class="flex items-center gap-2">
      <button @click="goToPreviousDay" 
        :disabled="isDateDisabled(modelValue.subtract(1, 'day'))"
        class="flex flex-col items-center min-w-[64px] h-[64px] justify-center rounded-full border border-gray-300 text-gray-500 hover:bg-gray-50 transition disabled:opacity-40 disabled:cursor-not-allowed disabled:hover:bg-transparent">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7" />
        </svg>
        <span class="text-xs mt-1">Previous</span>
      </button>

      <div ref="scrollContainer" class="flex-1 flex items-center gap-3 overflow-x-auto pb-2 scroll-smooth thin-scrollbar" style="scroll-behavior: smooth;">
        <button 
          v-for="date in dates" 
          :key="date.format('YYYY-MM-DD')" 
          @click="selectDate(date)"
          :disabled="isDateDisabled(date)"
          class="flex flex-col items-center min-w-[64px] h-[64px] justify-center rounded-full border transition flex-shrink-0"
          :class="{
            'bg-blue-600 text-white border-blue-600': modelValue.isSame(date, 'day'),
            'border-gray-300 text-gray-700 hover:bg-gray-100': !modelValue.isSame(date, 'day') && !isDateDisabled(date),
            'border-gray-200 text-gray-300 cursor-not-allowed': isDateDisabled(date)
          }">
          <span class="text-2xl font-semibold">{{ date.format('DD') }}</span>
          <span class="text-xs">{{ date.format('ddd') }}</span>
        </button>
      </div>

      <button @click="goToNextDay" 
        class="flex flex-col items-center min-w-[64px] h-[64px] justify-center rounded-full border border-gray-300 text-gray-500 hover:bg-gray-50 transition">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
        </svg>
        <span class="text-xs mt-1">Next</span>
      </button>
    </div>
  </div>
</template>

<style scoped>
.thin-scrollbar {
  scrollbar-width: thin;  /* Firefox */
  scrollbar-color: rgba(0, 0, 0, 0.1) transparent;  /* Firefox - thumb and track color */
}

.thin-scrollbar::-webkit-scrollbar {
  height: 4px;  /* Chrome, Safari and Opera */
}

.thin-scrollbar::-webkit-scrollbar-track {
  background: transparent;
}

.thin-scrollbar::-webkit-scrollbar-thumb {
  background-color: rgba(0, 0, 0, 0.1);
  border-radius: 2px;
}

.thin-scrollbar::-webkit-scrollbar-thumb:hover {
  background-color: rgba(0, 0, 0, 0.2);
}
</style>
