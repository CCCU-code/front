<!-- TaskList.vue -->
<template>
  <div class="task-list">
    <div v-for="task in tasks" :key="task.id" class="task-item">
      <div class="task-header">
        <h3>{{ task.title }}</h3>
        <PriorityBadge :priority="task.priority" />
      </div>
      <p v-if="task.description">{{ task.description }}</p>
      <div class="task-meta">
        <span>截止: {{ formatDate(task.dueDate) }}</span>
        <br>
        <span>状态: {{ task.status }}</span>
      </div>
      <div class="task-actions">
        <button @click="$emit('update-status', task.id, 'doing')" v-if="task.status === 'todo'">开始</button>
        <button @click="$emit('update-status', task.id, 'done')" v-if="task.status === 'doing'">完成</button>
        <button @click="$emit('delete-task', task.id)" class="delete-btn">删除</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import PriorityBadge from './PriorityBadge.vue'

defineProps({
  tasks: {
    type: Array,
    required: true
  }
})

defineEmits(['update-status', 'delete-task'])

const formatDate = (dateString) => {
  if (!dateString) return '未设置'
  return new Date(dateString).toLocaleString()
}
</script>
