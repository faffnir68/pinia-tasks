<template>
    <div class="task">
        <h3>
            {{ task.title }}
        </h3>
        <div class="icons">
            <i class="material-icons" @click="taskStore.deleteTask(props.task.id)">delete</i>
            <i class="material-icons" :class="{ favorite: task.isFav }" @click="taskStore.toggleFav(props.task.id)">favorite</i>
        </div>
    </div>
</template>

<script setup>
import { useTaskStore } from '../stores/TaskStore';
import { ref } from 'vue';

const taskStore = useTaskStore()

const props = defineProps({
    task: {
        type: Object,
        required: true
    }
})
</script>