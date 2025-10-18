<script setup>
import { ref, computed, watch } from 'vue'
import TareaItem from './components/TareaItem.vue'

const nuevaTarea = ref('')
const tareas = ref(JSON.parse(localStorage.getItem('tareas') || '[]'))

watch(
  tareas,
  (nuevasTareas) => {
    localStorage.setItem('tareas', JSON.stringify(nuevasTareas))
  },
  { deep: true }
)

const tareasPendientes = computed(() => tareas.value.filter(t => !t.completada).length)

function agregarTarea() {
  if (nuevaTarea.value.trim() === '') return
  tareas.value.unshift({ id: Date.now(), texto: nuevaTarea.value, completada: false })
  nuevaTarea.value = ''
}

function eliminarTarea(id) {
  tareas.value = tareas.value.filter(t => t.id !== id)
}

function toggleCompletado(id) {
  const tarea = tareas.value.find(t => t.id === id)
  if (tarea) {
    tarea.completada = !tarea.completada
  }
}
</script>

<template>
  <div id="app-container">
    <header>
      <h1>Lista de Tareas</h1>
      <p>Tienes {{ tareasPendientes }} tareas pendientes.</p>
    </header>

    <form @submit.prevent="agregarTarea" class="form-agregar">
      <input
        v-model="nuevaTarea"
        placeholder="Añade una nueva tarea..."
      />
      <button type="submit">Agregar</button>
    </form>

    <ul class="lista-tareas">
      <TareaItem
        v-for="tarea in tareas"
        :key="tarea.id"
        :tarea="tarea"
        @eliminar-tarea="eliminarTarea"
        @toggle-completado="toggleCompletado"
      />
    </ul>
  </div>
</template>

<style scoped>
#app-container {
  max-width: 600px;
  margin: 40px auto;
  padding: 20px;
  background-color: #f7f9fc;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
}

header {
  text-align: center;
  margin-bottom: 20px;
}

h1 {
  color: #333;
  font-size: 2.5em;
}

p {
  color: #666;
}

.form-agregar {
  display: flex;
  margin-bottom: 20px;
}

input {
  flex-grow: 1;
  padding: 12px;
  border: 1px solid #ccc;
  border-radius: 4px 0 0 4px;
  font-size: 1em;
  transition: border-color 0.2s;
}

input:focus {
  outline: none;
  border-color: #4a90e2;
}

button {
  padding: 12px 20px;
  background-color: #4a90e2;
  color: white;
  border: none;
  border-radius: 0 4px 4px 0;
  cursor: pointer;
  font-size: 1em;
  transition: background-color 0.2s;
}

button:hover {
  background-color: #357abd;
}

.lista-tareas {
  list-style: none;
  padding: 0;
}
</style>