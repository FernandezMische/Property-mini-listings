<script setup>
import { ref } from 'vue'

const emit = defineEmits(['update:sortOrder'])

const sortOrder = ref('default') // 'default', 'high', 'low'

// Toggle between High → Low and Low → High
const toggleSort = () => {
  if (sortOrder.value === 'default' || sortOrder.value === 'low') {
    sortOrder.value = 'high'
  } else if (sortOrder.value === 'high') {
    sortOrder.value = 'low'
  }
  emit('update:sortOrder', sortOrder.value)
}
</script>

<template>
  <button class="btn btn-primary mb-3" @click="toggleSort">
    Sort:
    <span v-if="sortOrder === 'high'">High → Low</span>
    <span v-else-if="sortOrder === 'low'">Low → High</span>
    <span v-else>Default</span>
  </button>
</template>

<style scoped>
.btn {
  cursor: pointer;
}
</style>
