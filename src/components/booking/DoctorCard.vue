<script setup lang="ts">
defineProps<{
  id: string
  name: string
  role: string
  selected: boolean
}>()

const emit = defineEmits(['select'])
</script>

<template>
  <div @click="emit('select')" class="flex items-center gap-4 p-4 rounded-xl border cursor-pointer transition" :class="selected
    ? 'border-blue-600 ring-2 ring-blue-100'
    : 'border-gray-300 hover:border-blue-400'">
    <div class="w-12 h-12 rounded-full bg-gray-200" />

    <div>
      <p class="font-semibold">{{ name }}</p>
      <p class="text-sm text-gray-500">{{ role }}</p>
    </div>
  </div>
</template>
