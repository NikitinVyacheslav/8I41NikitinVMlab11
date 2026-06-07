<template>
  <div>
    <h1> Профиль пользователя</h1>
    <p v-if="route.params.id">ID пользователя: {{ route.params.id }}</p>
    <p v-else>ID не указан</p>
  </div>
</template>

<script setup>
import { useRoute } from 'vue-router'

const route = useRoute()
</script>