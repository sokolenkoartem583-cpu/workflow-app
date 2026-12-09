<script setup lang="ts">
import RequestList from '~/components/RequestList.vue'
</script>

<template>
  <div>
    <h1 style="font-size: 28px; font-weight: 700; margin-bottom: 24px;">Заявки</h1>
    <NuxtLink to="/login" class="btn-create">Создать заявку</NuxtLink>
    <RequestList />
  </div>
</template>

<style scoped>
.btn-create {
  display: inline-block; padding: 10px 20px;
  background: #4a4a8a; color: white; text-decoration: none; border-radius: 5px; font-size: 14px; margin-bottom: 20px;
}
</style>