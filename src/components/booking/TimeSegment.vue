<script setup lang="ts">
defineProps<{
  disabled?: boolean
}>()

const modelValue = defineModel<string>()

const segments = [
  { id: 'morning', label: 'Morning' },
  { id: 'early', label: 'Early Afternoon' },
  { id: 'late', label: 'Late Afternoon' },
  { id: 'evening', label: 'Evening' },
]
</script>

<template>
  <div class="flex flex-wrap gap-3">
    <button 
      v-for="s in segments" 
      :key="s.id" 
      @click="modelValue = s.id" 
      :disabled="disabled"
      class="px-5 py-2 rounded-lg border transition"
      :class="modelValue === s.id
        ? 'bg-blue-600 text-white border-blue-600'
        : 'border-gray-300 text-gray-700 hover:bg-gray-100 disabled:opacity-50 disabled:cursor-not-allowed disabled:hover:bg-transparent'">
      {{ s.label }}
    </button>
  </div>
</template>
