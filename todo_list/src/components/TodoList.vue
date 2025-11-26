<template>
  <div class="todo-app">
    <h1>本周待办事项</h1>

    <!-- 待办事项列表 -->
    <div class="todo-list">
      <div v-if="todos.length === 0" class="empty-state">
        目前没有待办事项。
      </div>
      <div v-for="todo in todos" :key="todo.id" class="todo-item-container">
        <div class="todo-item-text">{{ todo.text }}</div>
        <button class="delete-btn" @click="deleteTodo(todo.id)">删除</button>
      </div>
    </div>

    <!-- 输入和添加区域 -->
    <div class="input-area">
      <input
        type="text"
        v-model="newTodoText"
        placeholder="请输入待办事项..."
        @keyup.enter="addTodo"
      />
      <button class="add-btn" @click="addTodo">添加</button>
    </div>

    <!-- 清空所有按钮 -->
    <button class="clear-all-btn" @click="clearAll">清空所有</button>
  </div>
</template>

<script setup>
import { ref, watch, onMounted } from 'vue';

// --- 状态管理 ---
const STORAGE_KEY = 'vue-todos-list';
const todos = ref([]);
const newTodoText = ref('');

// --- 本地存储操作 ---
const loadTodos = () => {
  const stored = localStorage.getItem(STORAGE_KEY);
  if (stored) {
    todos.value = JSON.parse(stored);
  }
};

const saveTodos = () => {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(todos.value));
};

// 监听 todos 数组，有变化时自动保存
watch(todos, saveTodos, { deep: true });

// 页面加载时从本地存储中恢复数据
onMounted(() => {
  loadTodos();
});

// --- 功能函数 ---

/**
 * 添加待办事项
 */
const addTodo = () => {
  const text = newTodoText.value.trim();
  if (text) {
    todos.value.unshift({ // unshift 确保新事项在顶部显示
      id: Date.now(), // 使用时间戳作为唯一ID
      text: text,
      completed: false
    });
    newTodoText.value = ''; // 清空输入框
  }
};

/**
 * 删除单个待办事项
 * @param {number} id - 待办事项的唯一ID
 */
const deleteTodo = (id) => {
  // 过滤掉匹配 ID 的事项
  todos.value = todos.value.filter(todo => todo.id !== id);
};

/**
 * 清空所有待办事项
 */
const clearAll = () => {
  // 在实际应用中应使用自定义模态框替代 confirm()
  if (confirm('确定要清空所有待办事项吗？')) {
    todos.value = [];
  }
};
</script>

<style scoped>
/* 使用 scoped 样式，确保样式只应用于此组件 */

.todo-app {
  max-width: 600px;
  margin: 50px auto;
  padding: 30px;
  background-color: #f7f7f7;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
}

h1 {
  text-align: center;
  margin-bottom: 30px;
  font-size: 28px;
  color: #333;
}

/* 列表项样式 */
.todo-list {
  margin-bottom: 25px;
  min-height: 100px; /* 确保在空状态下也有一定高度 */
}

.todo-item-container {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 20px;
  margin-bottom: 10px;
  background-color: #fff;
  border-radius: 6px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05);
}

.todo-item-text {
  flex-grow: 1;
  font-size: 16px;
  color: #555;
}

/* 输入和添加区域样式 */
.input-area {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

.input-area input {
  flex-grow: 1;
  padding: 12px;
  border: 2px solid #ddd;
  border-radius: 4px;
  font-size: 16px;
  outline: none;
}

.input-area input:focus {
  border-color: #42b983; /* Vue 绿色 */
}

/* 按钮基础样式 */
button {
  cursor: pointer;
  padding: 10px 15px;
  border: none;
  border-radius: 4px;
  font-size: 15px;
  color: white;
  transition: background-color 0.2s;
}

/* "添加" 按钮样式 (蓝色) */
.add-btn {
  background-color: #1e90ff; /* 蓝色 */
}

.add-btn:hover {
  background-color: #007bff;
}

/* "删除" 按钮样式 (红色) */
.delete-btn {
  background-color: #e53935; /* 红色 */
  padding: 8px 12px;
  font-size: 14px;
}

.delete-btn:hover {
  background-color: #c62828;
}

/* "清空所有" 按钮样式 (灰色) */
.clear-all-btn {
  display: block;
  width: 100%;
  background-color: #6c757d; /* 灰色 */
  margin-top: 10px;
}

.clear-all-btn:hover {
  background-color: #5a6268;
}

/* 列表为空时的提示 */
.empty-state {
  text-align: center;
  padding: 30px;
  color: #888;
  font-style: italic;
}
</style>