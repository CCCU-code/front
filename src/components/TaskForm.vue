<!-- TaskForm.vue -->
<template>
  <div>添加模块</div>
  <form @submit.prevent="onSubmit" class="task-form">
    <input v-model="task.title" type="text" placeholder="任务标题" required />
    <textarea v-model="task.description" placeholder="任务描述"></textarea>
    <select v-model="task.priority">
      <option value="high">高优先级</option>
      <option value="medium">中优先级</option>
      <option value="low">低优先级</option>
    </select>
    <input v-model="task.dueDate" type="datetime-local" />
    <button type="submit">添加任务</button>
  </form>
</template>

<script setup>
import { ref } from 'vue'

const emit = defineEmits(['add-task'])
const task = ref({
  title: '',
  description: '',
  priority: 'medium',
  status: 'todo',
  dueDate: ''
})

const onSubmit = () => {
  emit('add-task', {
    ...task.value,
    id: Date.now().toString(36), // 生成简单唯一ID
    createdAt: new Date().toISOString(),
    status: 'todo'
  })
  // 重置表单
  task.value = { title: '', description: '', priority: 'medium', dueDate: '' }
}
</script>

<style>
  .task-form {
  display: flex;
  flex-direction: column;
  gap: 12px;
  max-width: 400px;
  margin: 0 auto;
  padding: 20px;
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,.08);
  font-family: system-ui, sans-serif;
}
.task-form input,
.task-form textarea,
.task-form select {
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
}
.task-form textarea {
  resize: vertical;
  min-height: 60px;
}
.task-form button {
  padding: 10px;
  background: #409eff;
  color: #fff;
  border: none;
  border-radius: 4px;
  font-size: 15px;
  cursor: pointer;
  transition: background .2s;
}
.task-form button:hover {
  background: #66b1ff;
}
</style>