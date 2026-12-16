<script setup>
import { RouterLink } from 'vue-router'

const modules = [
  {
    key: '01',
    name: '地图可视化',
    desc: '按区县分级着色展示南昌市二手房均价，悬停查看环比与在售房源，点击联动详情。',
    status: '已上线',
    to: '/map',
  },
  {
    key: '02',
    name: '区县排名',
    desc: '按均价、涨跌幅、在售房源等维度对各区县排序对比，快速定位热门区域。',
    status: '开发中',
  },
  {
    key: '03',
    name: '推荐与预测',
    desc: '结合预算与偏好推荐区域，并给出未来一段时间内的价格走势预测。',
    status: '开发中',
  },
  {
    key: '04',
    name: '聚类分析',
    desc: '对区县或小区进行聚类，划分价格梯队，发现价格走势相似的板块。',
    status: '开发中',
  },
  {
    key: '05',
    name: '数据管理',
    desc: '维护房价数据记录，支持新增、编辑与删除，为各分析界面提供数据来源。',
    status: '开发中',
  },
]

const scrollToFeatures = () => {
  document.querySelector('#features')?.scrollIntoView({ behavior: 'smooth' })
}
</script>

<template>
  <div class="home">
    <header class="home-header">
      <router-link to="/" class="logo">
        <span class="logo-mark">房</span>
        <span class="logo-name">房价数据可视化</span>
      </router-link>
    </header>

    <section class="hero">
      <div class="hero-inner">
        <span class="hero-badge">叮~ 您的专属房价数据看板已就绪</span>
        <h1 class="hero-title">看房价，如此简单</h1>
        <p class="hero-sub">
          覆盖南昌市 <strong>9 个区县</strong> 的二手房均价、环比涨跌与在售房源，用地图、排名、预测与聚类分析，一站式看懂<strong>每一块区域的价格</strong>。
        </p>
        <div class="hero-actions">
          <router-link to="/map" class="btn primary">立即体验</router-link>
          <router-link to="/docs" class="btn ghost">帮助文档</router-link>
        </div>
        <ul class="hero-chips">
          <li>地图可视化</li>
          <li>区县排名</li>
          <li>推荐与预测</li>
          <li>聚类分析</li>
          <li>数据管理</li>
        </ul>
        <p class="hero-note">当前展示数据为模拟示例，仅用于功能演示</p>
      </div>
      <button class="scroll-hint" type="button" @click="scrollToFeatures">
        <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <path d="M6 9l6 6 6-6" />
        </svg>
        <span>向下滚动</span>
      </button>
    </section>

    <section id="features" class="features">
      <div class="section-head">
        <h2>核心功能模块</h2>
        <p>从空间分布到趋势预测，多维度读懂房价</p>
      </div>
      <div class="feature-grid">
        <component
          :is="m.to ? RouterLink : 'div'"
          v-for="m in modules"
          :key="m.key"
          :to="m.to"
          class="feature-card"
          :class="{ clickable: m.to }"
        >
          <div class="feature-top">
            <span class="feature-key">{{ m.key }}</span>
            <span class="feature-status" :class="{ on: m.to }">{{ m.status }}</span>
          </div>
          <h3>{{ m.name }}</h3>
          <p>{{ m.desc }}</p>
        </component>
      </div>
    </section>

    <footer class="home-footer">
      <div class="footer-cta">
        <h2>现在就开始探索南昌房价</h2>
        <router-link to="/map" class="btn primary">立即体验</router-link>
      </div>
      <div class="footer-meta">
        <span>房价数据可视化分析系统</span>
        <span>课程项目 · 数据为模拟示例</span>
      </div>
    </footer>
  </div>
</template>

<style scoped>
.home {
  min-height: 100vh;
  background: #fff;
  color: #1f2937;
}

.home-header {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  z-index: 10;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 20px 36px;
}

.logo {
  display: flex;
  align-items: center;
  gap: 10px;
  text-decoration: none;
}

.logo-mark {
  width: 34px;
  height: 34px;
  border-radius: 9px;
  display: grid;
  place-items: center;
  font-size: 17px;
  font-weight: 700;
  color: #fff;
  background: linear-gradient(135deg, #2691d8, #6dd5fa);
}

.logo-name {
  font-size: clamp(1.2rem, 1.6vw, 1.5rem);
  font-weight: 600;
  color: #2691d8;
}

.home-nav {
  display: flex;
  gap: 24px;
}

.home-nav a {
  font-size: 0.92rem;
  color: #475569;
  text-decoration: none;
  transition: color 0.2s;
}

.home-nav a:hover,
.home-nav a.router-link-active {
  color: #2691d8;
}

.hero {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 110px 24px 88px;
  background: rgba(0, 0, 0, 0.035);
}

.hero-inner {
  max-width: 860px;
}

.hero-badge {
  display: inline-block;
  padding: 6px 16px;
  border-radius: 999px;
  font-size: 0.9rem;
  font-weight: 500;
  color: #2691d8;
  background: rgba(38, 145, 216, 0.1);
}

.hero-title {
  margin: 22px 0 0;
  font-size: clamp(2.6rem, 7vw, 4.5rem);
  line-height: 1.1;
  font-weight: 600;
  letter-spacing: -0.5px;
  background: linear-gradient(to right, #2691d8, #6dd5fa);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

.hero-sub {
  margin: 22px auto 0;
  max-width: 660px;
  font-size: 1.05rem;
  line-height: 1.9;
  color: #4b5563;
}

.hero-sub strong {
  color: #2691d8;
  font-weight: 600;
}

.hero-actions {
  margin-top: 34px;
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 16px;
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 140px;
  height: 48px;
  padding: 0 28px;
  border-radius: 10px;
  font-size: 1rem;
  font-weight: 500;
  text-decoration: none;
  transition: transform 0.25s ease, box-shadow 0.25s ease, background 0.25s ease;
}

.btn.primary {
  color: #fff;
  background: linear-gradient(135deg, #2691d8, #3aa9e8);
  box-shadow: 0 6px 16px rgba(38, 145, 216, 0.35);
}

.btn.primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 24px rgba(38, 145, 216, 0.42);
}

.btn.ghost {
  color: #2691d8;
  background: #fff;
  border: 1px solid rgba(38, 145, 216, 0.45);
}

.btn.ghost:hover {
  transform: translateY(-2px);
  background: rgba(38, 145, 216, 0.06);
  box-shadow: 0 6px 16px rgba(38, 145, 216, 0.14);
}

.hero-chips {
  list-style: none;
  margin: 36px 0 0;
  padding: 0;
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 10px 12px;
}

.hero-chips li {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  padding: 6px 14px;
  border-radius: 999px;
  font-size: 0.85rem;
  color: #475569;
  background: rgba(255, 255, 255, 0.85);
  border: 1px solid rgba(38, 145, 216, 0.18);
}

.hero-chips li::before {
  content: '';
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #2691d8;
}

.hero-note {
  margin: 20px 0 0;
  font-size: 0.8rem;
  color: #94a3b8;
}

.scroll-hint {
  position: absolute;
  bottom: 28px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  background: none;
  border: none;
  padding: 0;
  color: #2691d8;
  font-size: 0.85rem;
  font-weight: 500;
  cursor: pointer;
  opacity: 0.85;
  transition: opacity 0.3s;
}

.scroll-hint:hover {
  opacity: 1;
}

.scroll-hint svg {
  animation: bounce 2s infinite;
}

@keyframes bounce {
  0%,
  20%,
  50%,
  80%,
  100% {
    transform: translateY(0);
  }
  40% {
    transform: translateY(-8px);
  }
  60% {
    transform: translateY(-4px);
  }
}

.features {
  max-width: 1120px;
  margin: 0 auto;
  padding: 88px 24px 96px;
}

.section-head {
  text-align: center;
}

.section-head h2 {
  margin: 0;
  font-size: clamp(1.7rem, 3vw, 2.2rem);
  color: #0f172a;
}

.section-head p {
  margin: 10px 0 0;
  color: #64748b;
}

.feature-grid {
  margin-top: 40px;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 20px;
}

.feature-card {
  display: flex;
  flex-direction: column;
  padding: 24px 22px;
  border-radius: 12px;
  background: #fff;
  border: 1px solid rgba(15, 23, 42, 0.06);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.08);
  text-decoration: none;
  color: inherit;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.feature-card.clickable:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 26px rgba(0, 0, 0, 0.13);
}

.feature-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.feature-key {
  font-size: 1.35rem;
  font-weight: 700;
  color: rgba(38, 145, 216, 0.4);
}

.feature-status {
  font-size: 0.75rem;
  padding: 2px 10px;
  border-radius: 999px;
  color: #64748b;
  background: #f1f5f9;
}

.feature-status.on {
  color: #2691d8;
  background: rgba(38, 145, 216, 0.12);
  font-weight: 500;
}

.feature-card h3 {
  margin: 16px 0 0;
  font-size: 1.05rem;
  color: #0f172a;
}

.feature-card p {
  margin: 10px 0 0;
  font-size: 0.88rem;
  line-height: 1.75;
  color: #64748b;
}

.home-footer {
  border-top: 1px solid rgba(15, 23, 42, 0.08);
  background: rgba(0, 0, 0, 0.02);
  padding: 56px 24px 32px;
}

.footer-cta {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 22px;
  text-align: center;
}

.footer-cta h2 {
  margin: 0;
  font-size: clamp(1.3rem, 2.4vw, 1.6rem);
  color: #0f172a;
}

.footer-meta {
  max-width: 1120px;
  margin: 40px auto 0;
  padding-top: 20px;
  border-top: 1px solid rgba(15, 23, 42, 0.06);
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 8px;
  font-size: 0.8rem;
  color: #94a3b8;
}

@media (max-width: 640px) {
  .home-header {
    padding: 16px 18px;
  }

  .home-nav {
    gap: 14px;
  }

  .hero {
    padding: 96px 18px 84px;
  }

  .features {
    padding: 64px 18px 72px;
  }
}
</style>
