<!-- TaskFilter.vue -->
<template>
  <div>查询模块</div>
  <div class="task-filter">
    <br>
    <select v-model="filterPriority" @change="$emit('filter-change', filterPriority)">
      <option value="">全部优先级</option>
      <option value="high">高优先级</option>
      <option value="medium">中优先级</option>
      <option value="low">低优先级</option>
    </select>
    <select v-model="filterStatus" @change="$emit('filter-change', { priority: filterPriority, status: filterStatus })">
      <option value="">全部状态</option>
      <option value="todo">待办</option>
      <option value="doing">进行中</option>
      <option value="done">已完成</option>
    </select>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const filterPriority = ref('')
const filterStatus = ref('')
</script>

<style>
  .task-filter {
  display: flex;
  gap: 12px;
  max-width: 400px;
  margin: 0 auto 20px;
  padding: 12px 16px;
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,.08);
  font-family: system-ui, sans-serif;
}
.task-filter select {
  flex: 1;
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
  background: #fff;
  cursor: pointer;
}
</style>