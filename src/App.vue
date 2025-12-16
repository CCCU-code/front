<!-- App.vue -->
<template>
  <div id="app">
    <h1>Vue 3 任务管理器</h1>
    <TaskForm @add-task="handleAddTask" />
    <TaskFilter @filter-change="handleFilterChange" />
    
    <div>显示模块</div>
    <div class="stats">
      <p>总任务: {{ totalTasks }} | 高优先级: {{ highPriorityTasks.length }} | 待办: {{ pendingTasks }}</p>
    </div>
    
    <TaskList 
      :tasks="filteredTasks" 
      @update-status="handleUpdateStatus"
      @delete-task="handleDeleteTask"
    />
  </div>
</template>

<script setup>
import { ref, reactive, computed, watch, onMounted } from 'vue'
import TaskForm from './components/TaskForm.vue'
import TaskList from './components/TaskList.vue'
import TaskFilter from './components/TaskFilter.vue'
import { useTaskStorage } from '../useTaskStorage.js'

// 使用自定义组合式函数管理存储
const { data: storedTasks } = useTaskStorage()

// 响应式任务列表
const tasks = reactive(storedTasks.value || [])

// 筛选条件
const filters = ref({
  priority: '',
  status: ''
})

// 计算属性
const totalTasks = computed(() => tasks.length)
const highPriorityTasks = computed(() => tasks.filter(task => task.priority === 'high'))
const pendingTasks = computed(() => tasks.filter(task => task.status !== 'done').length)


const filteredTasks = computed(() => {
  return tasks.filter(task => {
    const matchesPriority = !filters.value.priority || task.priority === filters.value.priority
    const matchesStatus = !filters.value.status || task.status === filters.value.status
    return matchesPriority && matchesStatus
  })
})

// 方法
const handleAddTask = (newTask) => {
  tasks.push(newTask)
}

const handleUpdateStatus = (taskId, newStatus) => {
  const task = tasks.find(t => t.id === taskId)
  if (task) {
    task.status = newStatus
    task.updatedAt = new Date().toISOString()
  }
}

const handleDeleteTask = (taskId) => {
  const index = tasks.findIndex(t => t.id === taskId)
  if (index !== -1) {
    tasks.splice(index, 1)
  }
}

const handleFilterChange = (newFilters) => {
  if (typeof newFilters === 'string') {
    filters.value.priority = newFilters
  } else {
    filters.value = { ...filters.value, ...newFilters }
  }
}

// 通知逻辑
const checkDueDates = () => {
  const now = new Date()
  const oneDayMs = 24 * 60 * 60 * 1000
  
  tasks.forEach(task => {
    if (task.dueDate && task.status !== 'done') {
      const dueDate = new Date(task.dueDate)
      const timeDiff = dueDate - now
      
      if (timeDiff > 0 && timeDiff <= oneDayMs) {
        if (Notification.permission === 'granted') {
          new Notification('任务即将到期', {
            body: `任务"${task.title}"将在24小时内截止`,
            icon: '/favicon.ico'
          })
        }
      }
    }
  })
}



// 请求通知权限并设置检查
onMounted(() => {
  if ('Notification' in window && Notification.permission === 'default') {
    Notification.requestPermission()
  }
  
  // 每小时检查一次截止日期
  setInterval(checkDueDates, 60 * 60 * 1000)
  checkDueDates() // 立即检查一次
})

// 监听任务变化，深度监听确保捕捉所有更新
watch(() => [...tasks], (newTasks) => {
  // 同步到存储函数管理的响应式数据
  storedTasks.value = newTasks
}, { deep: true })
</script>

<style>
#app {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

.task-form, .task-filter, .stats {
  margin-bottom: 20px;
  padding: 15px;
  background: #f5f5f5;
  border-radius: 8px;
}

.task-item {
  border: 1px solid #ddd;
  padding: 15px;
  margin-bottom: 10px;
  border-radius: 8px;
}

.task-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.task-actions {
  margin-top: 10px;
}

.delete-btn {
  background-color: #ff4444;
  color: white;
}
</style>