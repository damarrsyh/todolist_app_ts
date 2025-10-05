<script setup lang="ts">
    interface Todo {
        id: number;
        text: string;
        completed: boolean;
    }

    defineProps<{
        todo: Todo
    }>()

    const emit = defineEmits(['toggle-complete', 'delete-todo'])
</script>

<template>
    <li>
        <span
            :class="{ completed: todo.completed }"
            @click="emit('toggle-complete', todo.id)"
        >
            {{ todo.text }}
        </span>
        <button @click="emit('delete-todo', todo.id)" class="delete-btn">X</button>
    </li>
</template>

<style scoped>
li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.5rem 1rem;
  background-color: #2b2b2b;
  margin-bottom: 0.5rem;
  border-radius: 4px;
}

.completed {
  text-decoration: line-through;
  color: #888;
}

li span {
  cursor: pointer;
}

.delete-btn {
  border: none;
  background-color: #e74c3c;
  color: white;
  width: 24px;
  height: 24px;
  cursor: pointer;
  font-weight: bold;
  padding: 0;
}
</style>