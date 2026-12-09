<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { mockRequests } from '~/utils/mockData'

const statusFilter = ref('all')
const priorityFilter = ref('all')
const isLoading = ref(true)
const isError = ref(false)

// Имитация загрузки
onMounted(() => {
  setTimeout(() => {
    isLoading.value = false
  }, 1000) // 1 секунда загрузки
})

const filteredRequests = computed(() => {
  return mockRequests.filter(req => {
    const matchStatus = statusFilter.value === 'all' || req.status === statusFilter.value
    const matchPriority = priorityFilter.value === 'all' || req.priority === priorityFilter.value
    return matchStatus && matchPriority
  })
})
</script>

<template>
  <div>
    <!-- Фильтры -->
    <div class="filters">
      <select v-model="statusFilter" class="input-field">
        <option value="all">Все статусы</option>
        <option value="open">Новая</option>
        <option value="in_progress">В работе</option>
        <option value="closed">Закрыта</option>
      </select>
      <select v-model="priorityFilter" class="input-field">
        <option value="all">Все приоритеты</option>
        <option value="low">Низкий</option>
        <option value="medium">Обычный</option>
        <option value="high">Высокий</option>
      </select>
    </div>

    <!-- Состояние загрузки -->
    <div v-if="isLoading" class="state-message">Загрузка заявок...</div>
    
    <!-- Состояние ошибки (можно вызвать кнопкой для теста) -->
    <div v-else-if="isError" class="state-message error">Ошибка при загрузке данных</div>

    <!-- Состояние пустоты -->
    <div v-else-if="filteredRequests.length === 0" class="state-message">Нет заявок с такими фильтрами</div>

    <!-- Таблица -->
    <div v-else class="table-container">
      <div class="table-header">
        <div>Номер</div>
        <div>Заявка</div>
        <div>Клиент</div>
        <div>Исполнитель</div>
        <div>Статус</div>
        <div>Приоритет</div>
      </div>
      <div>
        <RequestCard v-for="req in filteredRequests" :key="req.id" :request="req" />
      </div>
    </div>
  </div>
</template>

<style scoped>
.filters { margin-bottom: 20px; display: flex; gap: 16px; }
.input-field { background-color: #0f1423; border: 1px solid #1e293b; color: white; padding: 10px 16px; border-radius: 8px; font-size: 14px; outline: none; }
.table-container { border: 1px solid #1e293b; border-radius: 12px; overflow: hidden; }
.table-header { display: grid; grid-template-columns: 80px 1fr 150px 150px 120px 120px; padding: 12px 20px; background-color: #0f1423; color: #64748b; font-size: 12px; font-weight: 600; text-transform: uppercase; }
.state-message { padding: 40px; text-align: center; color: #94a3b8; font-size: 16px; background: #0f1423; border-radius: 12px; border: 1px dashed #1e293b; }
.state-message.error { color: #f43f5e; border-color: #f43f5e; }
@media (max-width: 768px) {
  .table-header { display: none; }
  .filters { flex-direction: column; }
}
</style>