<template>
  <main class="todo-app">
    <section class="todo-card" aria-label="Todo application">
      <header class="app-header">
        <div>
          <p class="eyebrow">Today</p>
          <h1>My Tasks</h1>
        </div>
        <div
          class="progress"
          :title="`${completedCount} of ${tasks.length} tasks complete`"
        >
          <span>{{ completedCount }}/{{ tasks.length }}</span>
          <div class="progress-track">
            <div
              class="progress-fill"
              :style="{
                width: tasks.length
                  ? `${(completedCount / tasks.length) * 100}%`
                  : '0%',
              }"
            />
          </div>
        </div>
      </header>

      <form class="input-row" @submit.prevent="addTasks">
        <div class="add-field">
          <svg viewBox="0 0 24 24" aria-hidden="true">
            <path d="M12 5v14M5 12h14" />
          </svg>
          <input
            v-model="newTask"
            placeholder="What needs to be done?"
            aria-label="New task"
          />
        </div>
        <button class="add-button" type="submit" :disabled="!newTask.trim()">
          Add task
        </button>
      </form>

      <div class="toolbar">
        <div class="filters" aria-label="Filter tasks">
          <button
            v-for="filter in filters"
            :key="filter"
            type="button"
            :class="{ active: activeFilter === filter }"
            @click="activeFilter = filter"
          >
            {{ filter }}
          </button>
        </div>
        <label class="search">
          <svg viewBox="0 0 24 24" aria-hidden="true">
            <circle cx="11" cy="11" r="6" />
            <path d="m16 16 4 4" />
          </svg>
          <input
            v-model="search"
            type="search"
            placeholder="Search"
            aria-label="Search tasks"
          />
        </label>
      </div>

      <ul v-if="filteredTasks.length" class="task-list">
        <li
          v-for="task in filteredTasks"
          :key="task.id"
          :class="{ done: task.completed, editing: editingId === task.id }"
        >
          <template v-if="editingId === task.id">
            <input
              v-model="editingBuffer"
              class="edit-input"
              aria-label="Edit task"
              @keyup.enter="finishEdit(task)"
              @keydown.esc="cancelEdit"
            />
            <button class="save-button" type="button" @click="finishEdit(task)">
              Save
            </button>
            <button
              class="icon-button cancel"
              type="button"
              aria-label="Cancel editing"
              @click="cancelEdit"
            >
              ×
            </button>
          </template>

          <template v-else>
            <label
              class="check-wrap"
              :title="task.completed ? 'Mark active' : 'Mark complete'"
            >
              <input v-model="task.completed" type="checkbox" />
              <span class="custom-check"
                ><svg viewBox="0 0 16 16" aria-hidden="true">
                  <path d="m3 8 3 3 7-7" /></svg
              ></span>
            </label>
            <span
              class="task-text"
              :title="'Double-click to edit'"
              @dblclick="startEdit(task)"
              >{{ task.text }}</span
            >
            <button
              class="icon-button fav"
              type="button"
              :class="{ active: task.favorite }"
              :aria-label="
                task.favorite ? 'Remove from favorites' : 'Add to favorites'
              "
              @click="toggleFav(task)"
            >
              {{ task.favorite ? '★' : '☆' }}
            </button>
            <button
              class="icon-button delete"
              type="button"
              aria-label="Delete task"
              @click="removeTask(task.id)"
            >
              <svg viewBox="0 0 24 24" aria-hidden="true">
                <path d="M4 7h16M9 7V4h6v3m3 0-1 13H7L6 7m4 4v5m4-5v5" />
              </svg>
            </button>
          </template>
        </li>
      </ul>

      <div v-else class="empty-state">
        <div class="empty-icon">✓</div>
        <h2>{{ search ? 'No matching tasks' : 'Nothing here yet' }}</h2>
        <p>
          {{
            search
              ? 'Try a different search or filter.'
              : 'Add a task to get started.'
          }}
        </p>
      </div>
    </section>
  </main>
</template>

<script setup>
import { ref, computed, watch, onMounted } from 'vue';

const newTask = ref('');
const tasks = ref([]);
const editingId = ref(null);
const editingBuffer = ref('');

function addTasks() {
  const text = newTask.value.trim();
  if (!text) return;
  tasks.value.push({ id: Date.now(), text, completed: false, favorite: false });
  newTask.value = '';
}

function removeTask(id) {
  tasks.value = tasks.value.filter((task) => task.id !== id);
}

function toggleFav(task) {
  task.favorite = !task.favorite;
}

function startEdit(task) {
  editingId.value = task.id;
  editingBuffer.value = task.text;
}

function cancelEdit() {
  editingId.value = null;
  editingBuffer.value = '';
}

function finishEdit(task) {
  const text = editingBuffer.value.trim();
  if (!text) removeTask(task.id);
  else task.text = text;
  cancelEdit();
}

const search = ref('');
const activeFilter = ref('All');
const filters = ['All', 'Active', 'Completed', 'Favorite'];

const filteredTasks = computed(() => {
  return tasks.value.filter((task) => {
    const matchesSearch = task.text
      .toLowerCase()
      .includes(search.value.toLowerCase());
    if (!matchesSearch) return false;
    switch (activeFilter.value) {
      case 'Active':
        return !task.completed;
      case 'Completed':
        return task.completed;
      case 'Favorite':
        return task.favorite;
      default:
        return true;
    }
  });
});

const completedCount = computed(
  () => tasks.value.filter((task) => task.completed).length,
);

watch(
  tasks,
  (newTasks) => {
    localStorage.setItem('tasks', JSON.stringify(newTasks));
  },
  { deep: true },
);

onMounted(() => {
  const savedTasks = localStorage.getItem('tasks');
  if (savedTasks) tasks.value = JSON.parse(savedTasks);
});
</script>

<style scoped>
:global(*) {
  box-sizing: border-box;
}
:global(html, body, #app) {
  min-width: 320px;
  min-height: 100%;
}
:global(body) {
  margin: 0;
}
:global(#app) {
  width: 100%;
  max-width: none;
  border: 0;
}

.todo-app {
  min-height: 100svh;
  display: grid;
  place-items: center;
  padding: 48px 20px;
  background:
    radial-gradient(
      circle at 15% 15%,
      rgba(139, 92, 246, 0.13),
      transparent 28%
    ),
    radial-gradient(
      circle at 85% 85%,
      rgba(59, 130, 246, 0.11),
      transparent 30%
    ),
    #f7f8fc;
  color: #24262d;
}

.todo-card {
  width: min(720px, 100%);
  min-height: 520px;
  padding: 38px;
  border: 1px solid rgba(38, 42, 56, 0.08);
  border-radius: 24px;
  background: rgba(255, 255, 255, 0.92);
  box-shadow: 0 24px 60px rgba(44, 48, 69, 0.12);
  backdrop-filter: blur(12px);
}

.app-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 28px;
}
.eyebrow {
  margin: 0 0 3px;
  color: #8b8fa1;
  font-size: 12px;
  font-weight: 800;
  letter-spacing: 0.14em;
  text-transform: uppercase;
}
h1 {
  margin: 0;
  color: #252732;
  font-size: clamp(32px, 6vw, 44px);
  line-height: 1;
  letter-spacing: -0.04em;
}
.progress {
  min-width: 94px;
  color: #777b8d;
  font-size: 13px;
  font-weight: 700;
  text-align: right;
}
.progress-track {
  height: 5px;
  margin-top: 8px;
  overflow: hidden;
  border-radius: 999px;
  background: #ececf2;
}
.progress-fill {
  height: 100%;
  border-radius: inherit;
  background: linear-gradient(90deg, #7c5cff, #9f7aea);
  transition: width 240ms ease;
}

.input-row {
  display: grid;
  grid-template-columns: 1fr auto;
  gap: 10px;
  margin-bottom: 18px;
}
.add-field,
.search {
  display: flex;
  align-items: center;
  gap: 10px;
  border: 1px solid #e5e6ed;
  background: #fff;
  transition:
    border-color 160ms ease,
    box-shadow 160ms ease;
}
.add-field {
  height: 52px;
  padding: 0 16px;
  border-radius: 12px;
}
.add-field:focus-within,
.search:focus-within {
  border-color: #9c8cf1;
  box-shadow: 0 0 0 4px rgba(124, 92, 255, 0.1);
}
.add-field svg,
.search svg {
  width: 19px;
  fill: none;
  stroke: #969aab;
  stroke-width: 1.8;
  stroke-linecap: round;
}
.add-field input,
.search input,
.edit-input {
  width: 100%;
  border: 0;
  outline: 0;
  background: transparent;
  color: #252732;
  font: inherit;
}
.add-field input::placeholder,
.search input::placeholder {
  color: #aaaebe;
}
.add-button {
  height: 52px;
  padding: 0 20px;
  border: 0;
  border-radius: 12px;
  background: #7357df;
  color: #fff;
  font-weight: 800;
  cursor: pointer;
  box-shadow: 0 8px 18px rgba(115, 87, 223, 0.24);
  transition:
    transform 160ms ease,
    background 160ms ease;
}
.add-button:hover:not(:disabled) {
  background: #6448d1;
  transform: translateY(-1px);
}
.add-button:disabled {
  opacity: 0.45;
  cursor: not-allowed;
  box-shadow: none;
}

.toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 12px;
}
.filters {
  display: flex;
  gap: 4px;
}
.filters button {
  padding: 8px 11px;
  border: 0;
  border-radius: 8px;
  background: transparent;
  color: #85899a;
  font-size: 13px;
  font-weight: 800;
  cursor: pointer;
}
.filters button.active {
  background: #efecff;
  color: #7357df;
}
.search {
  width: 150px;
  height: 38px;
  padding: 0 10px;
  border-radius: 9px;
}
.search input {
  min-width: 0;
  font-size: 13px;
}

.task-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin: 0;
  padding: 0;
  list-style: none;
}
.task-list li {
  min-height: 64px;
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 10px 12px 10px 16px;
  border: 1px solid #edeef3;
  border-radius: 12px;
  background: #fff;
  transition:
    border-color 160ms ease,
    transform 160ms ease,
    box-shadow 160ms ease;
}
.task-list li:hover {
  border-color: #dddfea;
  transform: translateY(-1px);
  box-shadow: 0 8px 20px rgba(42, 45, 60, 0.06);
}
.check-wrap {
  position: relative;
  display: grid;
  flex: 0 0 20px;
  width: 20px;
  height: 20px;
  cursor: pointer;
}
.check-wrap input {
  position: absolute;
  opacity: 0;
}
.custom-check {
  display: grid;
  width: 20px;
  height: 20px;
  place-items: center;
  border: 2px solid #d9dae3;
  border-radius: 6px;
  background: #fff;
  transition: 160ms ease;
}
.custom-check svg {
  width: 12px;
  fill: none;
  stroke: #fff;
  stroke-width: 2.2;
  stroke-linecap: round;
  stroke-linejoin: round;
  opacity: 0;
}
.check-wrap input:checked + .custom-check {
  border-color: #7357df;
  background: #7357df;
}
.check-wrap input:checked + .custom-check svg {
  opacity: 1;
}
.task-text {
  flex: 1;
  min-width: 0;
  color: #383a45;
  font-weight: 650;
  overflow-wrap: anywhere;
  cursor: default;
}
.done .task-text {
  color: #a3a6b2;
  text-decoration: line-through;
}
.icon-button {
  width: 36px;
  height: 36px;
  display: grid;
  flex: 0 0 36px;
  place-items: center;
  border: 0;
  border-radius: 9px;
  background: transparent;
  color: #a1a4b1;
  cursor: pointer;
  transition: 160ms ease;
}
.icon-button:hover {
  background: #f4f4f8;
  color: #686c7b;
}
.icon-button.fav {
  font-size: 21px;
}
.icon-button.fav.active {
  color: #f2a93b;
}
.icon-button.delete svg {
  width: 17px;
  fill: none;
  stroke: currentColor;
  stroke-width: 1.7;
  stroke-linecap: round;
  stroke-linejoin: round;
}
.icon-button.delete:hover {
  background: #fff0f0;
  color: #dc6571;
}
.editing {
  padding: 8px 8px 8px 12px !important;
}
.edit-input {
  height: 44px;
  padding: 0 10px;
  border-radius: 8px;
  background: #f7f7fa;
}
.save-button {
  height: 38px;
  padding: 0 14px;
  border: 0;
  border-radius: 8px;
  background: #7357df;
  color: #fff;
  font-weight: 800;
  cursor: pointer;
}
.cancel {
  font-size: 24px;
}

.empty-state {
  min-height: 260px;
  display: grid;
  place-content: center;
  justify-items: center;
  text-align: center;
  color: #9699a7;
}
.empty-icon {
  width: 54px;
  height: 54px;
  display: grid;
  place-items: center;
  margin-bottom: 12px;
  border-radius: 18px;
  background: #efecff;
  color: #7357df;
  font-size: 24px;
  font-weight: 800;
}
.empty-state h2 {
  margin: 0 0 4px;
  color: #555866;
  font-size: 18px;
}
.empty-state p {
  margin: 0;
  font-size: 14px;
}

@media (max-width: 640px) {
  .todo-app {
    align-items: start;
    padding: 16px;
  }
  .todo-card {
    min-height: calc(100svh - 32px);
    padding: 24px 18px;
    border-radius: 18px;
  }
  .app-header {
    margin-bottom: 22px;
  }
  .input-row {
    grid-template-columns: 1fr;
  }
  .add-button {
    width: 100%;
  }
  .toolbar {
    align-items: stretch;
    flex-direction: column-reverse;
  }
  .search {
    width: 100%;
  }
  .filters {
    justify-content: space-between;
  }
  .filters button {
    flex: 1;
    padding-inline: 4px;
  }
}
</style>
