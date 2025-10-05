<script setup lang="ts">
  import { ref, watch } from 'vue';
  import TodoItem from './components/TodoItem.vue';

  interface Todo {
    id: number;
    text: string;
    completed: boolean;
  }

  const savedTodos = localStorage.getItem('todos')
  const initialTodos = savedTodos ? JSON.parse(savedTodos) : []

  const todos = ref<Todo[]>(initialTodos)

  const newTodoText = ref<string>('')

  function addTodo() {
    if (newTodoText.value.trim() === '') return
    const newTodo: Todo = {
      id: Date.now(),
      text: newTodoText.value,
      completed: false
    }
    todos.value.push(newTodo)
    newTodoText.value = ''
  }

  function toggleComplete(id: number) {
    const todo = todos.value.find(t => t.id === id);
    if (todo) {
      todo.completed = !todo.completed;
    }
  }

  function deleteTodo(id: number) {
    todos.value = todos.value.filter(t => t.id !== id);
  }

  watch(todos, (newValue) => {
    localStorage.setItem('todos', JSON.stringify(newValue))
  }, {deep: true})
</script> 

<template>
  <div class="app-container">
    <h1>My To-Do App with TypeScript</h1>

    <form @submit.prevent="addTodo" class="add-todo-form">
      <input
        type="text"
        v-model="newTodoText"
        placeholder="Ketik Tugas Baru..."
      />
      <button type="submit">Add</button>
    </form>

    <ul>
      <TodoItem
        v-for="todo in todos"
        :key="todo.id"
        :todo="todo"
        @toggle-complete="toggleComplete"
        @delete-todo="deleteTodo"
      />
    </ul>
  </div>
</template>

<style scoped>
.app-container {
  max-width: 500px;
  margin: 2rem auto;
  padding: 1rem;
  font-family: sans-serif;
  background-color: #868686;
  border-radius: 8px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
}

.add-todo-form {
  display: flex;
  margin-bottom: 1rem;
}

.add-todo-form input {
  flex-grow: 1;
  padding: 0.5rem;
  border: 1px solid #ccc;
  border-radius: 4px 0 0 4px;
}

.add-todo-form button {
  padding: 0.5rem 1rem;
  border: none;
  background-color: #42b883;
  color: white;
  border-radius: 0 4px 4px 0;
  cursor: pointer;
}

ul {
  list-style: none;
  padding: 0;
}
</style>