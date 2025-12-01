<script setup>
import { ref } from 'vue'

const searchTerm = ref("")

const emit = defineEmits(['update:search'])

const handleInput = () => {
  emit('update:search', searchTerm.value)
}
</script>

<template>
  <input
    type="text"
    v-model="searchTerm"
    @input="handleInput"
    class="form-control mb-4"
    placeholder="Search properties..."
  />
</template>
