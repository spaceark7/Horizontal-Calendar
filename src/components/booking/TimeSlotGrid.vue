<script setup lang="ts">
defineProps<{
  slots: string[]
}>()

const modelValue = defineModel<string>()
</script>

<template>
  <div class="grid grid-cols-3 gap-3">
    <button 
      v-for="time in slots" 
      :key="time" 
      @click="modelValue = time" 
      class="rounded-lg border px-4 py-3 font-medium transition"
      :class="modelValue === time
        ? 'border-blue-600 bg-blue-50 text-blue-700 ring-2 ring-blue-100'
        : 'border-gray-300 text-gray-700 hover:bg-gray-50 hover:border-gray-400'">
      {{ time }}
    </button>
  </div>
</template>
