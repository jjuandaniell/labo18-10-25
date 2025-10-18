<script setup>
import { defineProps, defineEmits } from 'vue'

const props = defineProps({
  tarea: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['eliminar-tarea', 'toggle-completado'])

function eliminar() {
  emit('eliminar-tarea', props.tarea.id)
}

function toggleCompletado() {
  emit('toggle-completado', props.tarea.id)
}
</script>

<template>
  <li :class="{ completada: tarea.completada }">
    <span @click="toggleCompletado">{{ tarea.texto }}</span>
    <button @click="eliminar">Eliminar</button>
  </li>
</template>

<style scoped>
li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px;
  border-bottom: 1px solid #eee;
  transition: background-color 0.2s;
}

li:hover {
  background-color: #f9f9f9;
}

span {
  cursor: pointer;
  flex-grow: 1;
}

.completada span {
  text-decoration: line-through;
  color: #999;
}

button {
  background-color: #ff4d4d;
  color: white;
  border: none;
  padding: 5px 10px;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.2s;
}

button:hover {
  background-color: #cc0000;
}
</style>
