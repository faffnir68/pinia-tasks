<template>
  <main>
    <header>
      <img src="./assets/logo.svg" alt="pinia logo" srcset="">
      <h1>Pinia Tasks</h1>
    </header>

    <nav class="filter">
      <button @click="filter = 'all'">All tasks</button>
      <button @click="filter = 'favs'">Favs tasks</button>
    </nav>

    <div class="loading" v-if="taskStore.loading">
      Loading tasks...
    </div>

    <div class="new-task-form">
      <TaskForm />
    </div>

    <div class="task-list" v-if="filter === 'all'">
      <p>You have {{ taskStore.tasksCount }} task{{ taskStore.tasksCount > 1 ? 's' : '' }} left.</p>
      <div v-for="task in taskStore.tasks" :key="task.id">
      <TaskDetails :task="task" />
      </div>
    </div>
      <div class="task-list" v-if="filter === 'favs'">
      <p>You have {{ taskStore.favsCount }} of your favorite task{{ taskStore.favsCount > 1 ? 's' : '' }} left.</p>
      <div v-for="task in taskStore.favs" :key="task.id">
      <TaskDetails :task="task" />
      </div>
    </div>

    <div class="btn-ctn">
      <button @click="taskStore.$reset">reset</button>
    </div>
  </main>
</template>

<script setup>
import { useTaskStore } from './stores/TaskStore';
import TaskDetails from "./components/TaskDetails.vue";
import TaskForm from "./components/TaskForm.vue";
import { ref } from 'vue';

const filter = ref('all')

const taskStore = useTaskStore()

taskStore.getTasks()

</script>
