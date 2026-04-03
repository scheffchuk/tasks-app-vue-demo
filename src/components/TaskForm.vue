<script setup lang="ts">
import { ref } from 'vue'

const emit = defineEmits<{
  addTask: [newTask: string]
}>()

const newTask = ref('')
const error = ref("")

function formSubmit() {
  if (newTask.value.trim()) {
    emit('addTask', newTask.value)
    newTask.value = ''
  } else {
    error.value = "Task can not be empty"
  }
}
</script>

<template>
  <form @submit.prevent="formSubmit">
    <label>
      New Task
      <input v-model="newTask" name="newTask" />
      <small v-if="error"  id="invalid-helper" :aria-invalid="!!error || undefined">{{ error }}</small>
    </label>
    <div class="button-container">
      <button>Add</button>
    </div>
  </form>
</template>
