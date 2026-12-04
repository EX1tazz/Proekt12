<script setup>
import { ref } from 'vue'

const newTaskText = ref('')
const tasks = ref([
  { id: 1, text: 'Свободу попугаям', done: true, isEditing: false },
  { id: 2, text: 'Слишком много практик', done: false, isEditing: false },
])

function addTask() {
  if (newTaskText.value.trim() === '') return

  tasks.value.push({
    id: Date.now(),
    text: newTaskText.value,
    done: false,
    isEditing: false,
  })
  newTaskText.value = ''
}

function deleteTask(id) {
  tasks.value = tasks.value.filter(task => task.id !== id)
}

function toggleTask(task) {
  task.done = !task.done
}

function startEditing(task) {
  task.isEditing = true
}

function stopEditing(task) {
  task.isEditing = false
}
</script>

<template>
  <div class="container">
    <h2>Список задач</h2>

    <div class="input-group">
      <input
        v-model="newTaskText"
        @keyup.enter="addTask"
        placeholder="Что нужно сделать?"
      />
      <button @click="addTask">Добавить</button>
    </div>

    <ul class="task-list">
      <li
        v-for="task in tasks"
        :key="task.id"
        :class="{ completed: task.done }"
      >
        <div v-if="task.isEditing" class="edit-mode">
          <input
            v-model="task.text"
            type="text"
            class="edit-input"
            @keyup.enter="stopEditing(task)"
            @blur="stopEditing(task)"
          />
          <button @click="stopEditing(task)" class="btn-save">💾</button>
        </div>

        <div v-else class="view-mode" @click="toggleTask(task)">
          <div class="task-content">
            <input
              v-model="task.done"
              type="checkbox"
              @click.stop
            />
            <span>{{ task.text }}</span>
          </div>
          <div class="actions">
            <button
              @click.stop="startEditing(task)"
              class="icon-btn"
              title="Редактировать"
            >
              ✏
            </button>
            <button
              @click.stop="deleteTask(task.id)"
              class="icon-btn delete-btn"
              title="Удалить"
            >
              ❌
            </button>
          </div>
        </div>
      </li>
    </ul>
  </div>
</template>

<style scoped>
.container {
  max-width: 400px;
  margin: 40px auto;
  font-family: sans-serif;
  background: #ffffff;
  padding: 30px;
  border-radius: 12px;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
}

h2 {
  text-align: center;
  color: #2d3436;
  margin-top: 0;
}

.input-group {
  display: flex;
  gap: 10px;
  margin-bottom: 25px;
}

input[type='text'] {
  flex: 1;
  padding: 12px;
  border: 1px solid #dfe6e9;
  border-radius: 6px;
  font-size: 16px;
  outline: none;
}

input[type='text']:focus {
  border-color: #42b883;
}

button {
  padding: 12px 20px;
  background-color: #42b883;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-weight: bold;
  font-size: 16px;
  transition: background 0.2s;
}

button:hover {
  background-color: #33a06f;
}

button:active {
  transform: translateY(2px);
}

.task-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.task-list li {
  padding: 12px 0;
  border-bottom: 1px solid #f1f2f6;
  font-size: 16px;
  transition: all 0.3s ease;
}

.task-list li:last-child {
  border-bottom: none;
}

.task-content {
  display: flex;
  align-items: center;
  gap: 12px;
  cursor: pointer;
  min-width: 0;
}

.task-content input[type='checkbox'] {
  width: 18px;
  height: 18px;
  cursor: pointer;
  flex: 0 0 auto;
}

.task-content span {
  overflow-wrap: anywhere;
}

.completed .task-content span {
  text-decoration: line-through;
  color: #b2bec3;
}

.view-mode {
  display: flex;
  justify-content: space-between;
  align-items: center;
  width: 100%;
  gap: 8px;
  cursor: pointer;
}

.edit-mode {
  display: flex;
  gap: 8px;
  width: 100%;
}

.edit-input {
  flex: 1;
  padding: 6px 10px;
  font-size: 16px;
  border: 1px solid #dfe6e9;
  border-radius: 6px;
}

.actions {
  display: flex;
  gap: 4px;
  flex: 0 0 auto;
}

.icon-btn,
.btn-save {
  padding: 6px;
  font-size: 16px;
  line-height: 1;
}

.icon-btn {
  background: transparent;
  color: #2d3436;
}

.icon-btn:hover {
  background: #f1f2f6;
}

.delete-btn:hover {
  background: #fff0f0;
}
</style>
