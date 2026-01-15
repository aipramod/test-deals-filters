<template>
  <div class="deals-inbox">
    <h1>Deals Inbox</h1>
    <div class="deals-list">
      <div v-for="deal in deals" :key="deal.id" class="deal-card">
        {{ deal.name }}
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const deals = ref([
  { id: 1, name: 'Portfolio Alpha' },
  { id: 2, name: 'Portfolio Beta' },
  { id: 3, name: 'Portfolio Gamma' }
])
</script>

<style scoped>
.deals-inbox {
  padding: 20px;
}
.deal-card {
  padding: 10px;
  margin: 10px 0;
  border: 1px solid #ccc;
}
</style>
