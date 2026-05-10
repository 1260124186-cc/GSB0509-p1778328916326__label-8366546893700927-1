<script setup lang="ts">
import ExampleComponents from '@/components/ExampleComponents.vue'
</script>

<template>
  <div class="app-container">
    <header class="app-header">
      <h1>Work Safety Huatong</h1>
      <p>Vue 3 + Vite + Element Plus + TypeScript</p>
    </header>
    <main class="app-main">
      <ExampleComponents />
    </main>
  </div>
</template>

<style scoped>
.app-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
}

.app-header {
  text-align: center;
  margin-bottom: 40px;
}

.app-header h1 {
  color: #409eff;
  margin-bottom: 10px;
}

.app-header p {
  color: #909399;
}

.app-main {
  background-color: #fff;
  border-radius: 8px;
  padding: 24px;
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.1);
}
</style>
