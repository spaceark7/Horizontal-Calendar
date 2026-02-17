<script setup lang="ts">
import dayjs from 'dayjs'
import DatePicker from 'primevue/datepicker'
import Dialog from 'primevue/dialog'
import Skeleton from 'primevue/skeleton'
import { computed, onMounted, ref, watch } from 'vue'
import mockSchedulesData from '../../data/mockSchedules.json'
import DateStrip from './DateStrip.vue'
import DoctorCard from './DoctorCard.vue'
import TimeSegment from './TimeSegment.vue'
import TimeSlotGrid from './TimeSlotGrid.vue'

// Mock data types
interface DoctorSlots {
  morning: string[]
  early: string[]
  late: string[]
  evening: string[]
}

interface Doctor {
  id: string
  name: string
  role: string
  availableSlots: DoctorSlots
}

interface ScheduleData {
  date: string
  doctors: Doctor[]
}

const selectedDate = ref(dayjs())
const selectedSegment = ref('late')
const selectedTime = ref('')
const selectedDoctor = ref('')
const showCalendarDialog = ref(false)
const calendarDate = ref(new Date())
const isLoading = ref(false)



const scheduleData = ref<ScheduleData | null>(null)

// Simulate API fetch
const fetchScheduleData = async (date: dayjs.Dayjs) => {
  isLoading.value = true
  selectedTime.value = ''
  selectedDoctor.value = ''
  
  // Simulate network delay
  await new Promise(resolve => setTimeout(resolve, 800))
  
  const dateStr = date.format('YYYY-MM-DD')
  const schedule = mockSchedulesData.schedules.find(s => s.date === dateStr) 
    ?? mockSchedulesData.schedules.find(s => s.date === 'default')
  
  scheduleData.value = schedule as ScheduleData
  
  // Auto-select first doctor if available
  if (scheduleData.value?.doctors && scheduleData.value.doctors.length > 0) {
    selectedDoctor.value = scheduleData.value.doctors[0]!.id
  }
  
  isLoading.value = false
}

// Available doctors from fetched data
const availableDoctors = computed<Doctor[]>(() => {
  if (!scheduleData.value) return []
  return scheduleData.value.doctors
})

// Get time slots for selected doctor and segment
const availableTimeSlots = computed<string[]>(() => {
  if (!scheduleData.value || !selectedDoctor.value) return []
  
  const doctor = scheduleData.value.doctors.find(d => d.id === selectedDoctor.value)
  if (!doctor) return []
  
  return doctor.availableSlots[selectedSegment.value as keyof DoctorSlots] ?? []
})

// Handle Continue button click
const handleContinue = () => {
  if (selectedTime.value && selectedDoctor.value) {
    alert(`Booking confirmed:\nDate: ${selectedDate.value.format('MMMM DD, YYYY')}\nTime: ${selectedTime.value}\nDoctor: ${availableDoctors.value.find(d => d.id === selectedDoctor.value)?.name}`)
  } else {
    alert('Please select a time and doctor to continue')
  }
}

// Initialize on mount
onMounted(() => {
  fetchScheduleData(selectedDate.value)
})

// Reset time when segment changes
watch(selectedSegment, () => {
  selectedTime.value = ''
})

// Fetch data when date changes
watch(selectedDate, (newDate) => {
  fetchScheduleData(newDate)
}, { immediate: true })

// Watch for calendar date changes - update to first day of selected month
watch(calendarDate, (newDate) => {
  if (newDate) {
    const selectedMonth = dayjs(newDate).startOf('month')
    selectedDate.value = selectedMonth
    showCalendarDialog.value = false
  }
})
</script>

<template>
  <div class="max-w-7xl mx-auto p-6 space-y-8">
    <!-- Header with Calendar View Link -->
    <div class="flex justify-end">
      <button @click="showCalendarDialog = true" class="flex items-center gap-2 text-blue-600 hover:text-blue-700 font-medium">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
        </svg>
        View Calendar
      </button>
    </div>

    <!-- Calendar Dialog -->
    <Dialog v-model:visible="showCalendarDialog" modal header="Select Date" :style="{ width: '25rem' }">
      <DatePicker v-model="calendarDate" inline view="month" :min-date="new Date()" />
    </Dialog>

 

    <!-- Date Strip -->
    <DateStrip v-model="selectedDate" />

    <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
      <div class="space-y-6">
        <h2 class="text-2xl font-semibold text-gray-800">Choose Doctor</h2>

        <!-- Loading State for Doctors -->
        <div v-if="isLoading" class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div v-for="i in 4" :key="i" class="p-4 rounded-xl border border-gray-200">
            <div class="flex items-center gap-4">
              <Skeleton shape="circle" size="3rem" />
              <div class="flex-1">
                <Skeleton width="60%" class="mb-2" />
                <Skeleton width="80%" height="0.8rem" />
              </div>
            </div>
          </div>
        </div>

        <!-- No Doctors Available -->
        <div v-else-if="availableDoctors.length === 0" class="text-center py-12 px-4 border border-gray-200 rounded-xl bg-gray-50">
          <svg class="w-16 h-16 mx-auto text-gray-400 mb-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.172 16.172a4 4 0 015.656 0M9 10h.01M15 10h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
          </svg>
          <p class="text-gray-600 font-medium">No doctors available</p>
          <p class="text-gray-500 text-sm mt-1">Please select a different date</p>
        </div>

        <!-- Doctors List -->
        <div v-else class="grid grid-cols-1 sm:grid-cols-2 gap-4 auto-rows-min">
          <DoctorCard 
            v-for="doctor in availableDoctors" 
            :key="doctor.id" 
            :id="doctor.id" 
            :name="doctor.name"
            :role="doctor.role" 
            :selected="selectedDoctor === doctor.id" 
            @select="selectedDoctor = doctor.id" 
          />
        </div>
      </div>
      
      <div class="space-y-6">
        <h2 class="text-2xl font-semibold text-gray-800">Select Time</h2>
        
        <TimeSegment v-model="selectedSegment" :disabled="isLoading || !selectedDoctor" />
        
        <!-- Loading State for Time Slots -->
        <div v-if="isLoading" class="grid grid-cols-3 gap-3">
          <Skeleton v-for="i in 6" :key="i" height="3rem" />
        </div>
        
        <!-- No Doctor Selected Placeholder -->
        <div v-else-if="!selectedDoctor" class="text-center py-12 px-4 border border-gray-200 rounded-xl bg-gray-50">
          <svg class="w-12 h-12 mx-auto text-gray-400 mb-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
          </svg>
          <p class="text-gray-500 text-sm">Please select a doctor first</p>
        </div>
        
        <!-- No Time Slots Available -->
        <div v-else-if="availableTimeSlots.length === 0" class="text-center py-12 px-4 border border-gray-200 rounded-xl bg-gray-50">
          <svg class="w-12 h-12 mx-auto text-gray-400 mb-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
          </svg>
          <p class="text-gray-500 text-sm">No time slots available for this segment</p>
        </div>
        
        <!-- Time Slots -->
        <div v-else>
          <TimeSlotGrid v-model="selectedTime" :slots="availableTimeSlots" />
        </div>
      </div>
    </div>  

  

    <!-- Continue Button -->
    <div class="flex justify-end pt-4">
      <button 
        @click="handleContinue"
        class="bg-blue-600 hover:bg-blue-700 text-white font-semibold px-8 py-3 rounded-full transition flex items-center gap-2"
        :class="{ 'opacity-50 cursor-not-allowed': !selectedTime || !selectedDoctor }"
      >
        Continue
        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7l5 5m0 0l-5 5m5-5H6" />
        </svg>
      </button>
    </div>
  </div>
</template>
