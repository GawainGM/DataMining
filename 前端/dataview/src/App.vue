<script setup>
import { useRoute } from 'vue-router'

const route = useRoute()
</script>

<template>
  <router-view v-if="route.meta.plain" />
  <div v-else class="app-shell">
    <header class="app-header">
      <router-link to="/" class="brand">
        <span class="brand-mark">房</span>
        <div>
          <h1>房价数据可视化分析系统</h1>
          <p>江西省 · 南昌市</p>
        </div>
      </router-link>
      <div class="header-right">
        <router-link to="/" class="header-link">首页</router-link>
        <span class="header-badge">数据为模拟示例</span>
      </div>
    </header>
    <main class="app-main">
      <router-view />
    </main>
  </div>
</template>

<style scoped>
.app-shell {
  height: 100vh;
  display: flex;
  flex-direction: column;
  background: #f5f7fb;
  color: #1f2937;
}

.app-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 28px;
  background: #ffffff;
  border-bottom: 1px solid rgba(15, 23, 42, 0.08);
}

.brand {
  display: flex;
  align-items: center;
  gap: 12px;
  text-decoration: none;
}

.brand-mark {
  width: 36px;
  height: 36px;
  border-radius: 10px;
  display: grid;
  place-items: center;
  font-size: 18px;
  font-weight: 700;
  color: #ffffff;
  background: linear-gradient(135deg, #2691d8, #6dd5fa);
}

.brand h1 {
  margin: 0;
  font-size: 17px;
  font-weight: 600;
  color: #0f172a;
  letter-spacing: 0.5px;
}

.brand p {
  margin: 2px 0 0;
  font-size: 12px;
  color: #64748b;
}

.header-right {
  display: flex;
  align-items: center;
  gap: 16px;
}

.header-link {
  font-size: 13px;
  color: #475569;
  text-decoration: none;
  transition: color 0.2s;
}

.header-link:hover {
  color: #2691d8;
}

.header-badge {
  font-size: 12px;
  color: #b45309;
  padding: 4px 12px;
  border-radius: 999px;
  border: 1px solid #fde68a;
  background: #fef3c7;
}

.app-main {
  flex: 1;
  min-height: 0;
  display: flex;
  flex-direction: column;
  overflow: auto;
}
</style>
