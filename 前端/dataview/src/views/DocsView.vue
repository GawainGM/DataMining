<script setup></script>

<template>
  <div class="docs">
    <header class="docs-header">
      <router-link to="/" class="logo">
        <span class="logo-mark">房</span>
        <span class="logo-name">房价数据可视化</span>
      </router-link>
      <router-link to="/" class="back">返回首页</router-link>
    </header>

    <main class="docs-main">
      <h1>帮助文档</h1>
      <p class="lead">房价数据可视化分析系统的使用说明。当前已上线地图界面，其余模块将陆续开放。</p>

      <section>
        <h2>快速开始</h2>
        <ol>
          <li>在<router-link to="/">首页</router-link>点击“立即体验”，进入地图界面。</li>
          <li>地图按区县着色展示二手房均价，颜色越偏红表示均价越高；鼠标悬停可查看均价、环比与在售房源。</li>
          <li>点击地图中的区县，或点击右侧“区县列表”，右侧详情会同步显示该区县的均价、排名与在售房源。</li>
          <li>在地图上滚动滚轮可缩放，按住拖拽可平移，方便查看面积较小的城区。</li>
        </ol>
      </section>

      <section>
        <h2>功能模块</h2>
        <ul class="module-list">
          <li><b>地图可视化</b><span class="tag on">已上线</span>按区县分级着色展示南昌市二手房均价与区县详情。</li>
          <li><b>区县排名</b><span class="tag">规划中</span>按均价、涨跌幅、在售房源等维度排序对比。</li>
          <li><b>推荐与预测</b><span class="tag">规划中</span>按预算与偏好推荐区域，并预测未来价格走势。</li>
          <li><b>聚类分析</b><span class="tag">规划中</span>对区县或小区聚类，划分价格梯队。</li>
          <li><b>数据管理</b><span class="tag">规划中</span>房价数据的录入、编辑与删除。</li>
        </ul>
      </section>

      <section>
        <h2>数据说明</h2>
        <p>当前版本覆盖江西省南昌市 9 个区县（东湖区、西湖区、青云谱区、青山湖区、新建区、红谷滩区、南昌县、安义县、进贤县），指标包括：</p>
        <ul>
          <li><b>二手房均价</b>：单位 元/㎡；</li>
          <li><b>环比</b>：较上月均价的涨跌幅；</li>
          <li><b>在售房源</b>：当前挂牌出售的房源套数。</li>
        </ul>
        <p class="warn">所有数据均为模拟示例，仅用于功能演示，不代表真实市场价格。</p>
      </section>

      <section>
        <h2>常见问题</h2>
        <details>
          <summary>数据是真实的吗？</summary>
          <p>不是。目前没有接入真实数据源，所有数值均为模拟生成，后续接入真实数据后会更新。</p>
        </details>
        <details>
          <summary>会扩展到全省吗？</summary>
          <p>会。当前先完成南昌市，后续会扩展到江西省其他地市，并替换为省级地图数据。</p>
        </details>
        <details>
          <summary>为什么其他模块点击不了？</summary>
          <p>排名、推荐与预测、聚类分析、数据管理界面仍在开发中，首页中标记为“开发中”。</p>
        </details>
      </section>
    </main>
  </div>
</template>

<style scoped>
.docs {
  min-height: 100vh;
  background: #fff;
  color: #1f2937;
}

.docs-header {
  position: sticky;
  top: 0;
  z-index: 10;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 14px 32px;
  background: rgba(255, 255, 255, 0.92);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid rgba(15, 23, 42, 0.08);
}

.logo {
  display: flex;
  align-items: center;
  gap: 10px;
  text-decoration: none;
}

.logo-mark {
  width: 32px;
  height: 32px;
  border-radius: 8px;
  display: grid;
  place-items: center;
  font-size: 16px;
  font-weight: 700;
  color: #fff;
  background: linear-gradient(135deg, #2691d8, #6dd5fa);
}

.logo-name {
  font-size: 1.15rem;
  font-weight: 600;
  color: #2691d8;
}

.back {
  font-size: 0.9rem;
  color: #2691d8;
  text-decoration: none;
}

.back:hover {
  text-decoration: underline;
}

.docs-main {
  max-width: 860px;
  margin: 0 auto;
  padding: 48px 24px 80px;
  line-height: 1.85;
  font-size: 0.95rem;
  color: #334155;
}

.docs-main h1 {
  margin: 0;
  font-size: 2rem;
  color: #0f172a;
}

.lead {
  margin: 10px 0 0;
  color: #64748b;
}

.docs-main section {
  margin-top: 40px;
}

.docs-main h2 {
  margin: 0 0 14px;
  padding-left: 12px;
  border-left: 4px solid #2691d8;
  font-size: 1.2rem;
  line-height: 1.3;
  color: #0f172a;
}

.docs-main p {
  margin: 10px 0;
}

.docs-main ol,
.docs-main ul {
  margin: 0;
  padding-left: 22px;
}

.docs-main li {
  margin: 6px 0;
}

.docs-main a {
  color: #2691d8;
  text-decoration: none;
}

.docs-main a:hover {
  text-decoration: underline;
}

.module-list {
  list-style: none;
  padding-left: 0 !important;
}

.module-list li {
  padding: 10px 0;
  border-bottom: 1px solid rgba(15, 23, 42, 0.06);
}

.tag {
  display: inline-block;
  margin: 0 8px 0 10px;
  padding: 1px 9px;
  border-radius: 999px;
  font-size: 0.75rem;
  line-height: 1.7;
  color: #64748b;
  background: #f1f5f9;
  vertical-align: 1px;
}

.tag.on {
  color: #2691d8;
  background: rgba(38, 145, 216, 0.12);
  font-weight: 500;
}

.warn {
  padding: 10px 14px;
  border-radius: 8px;
  color: #92400e;
  background: #fef3c7;
  border: 1px solid #fde68a;
  font-size: 0.88rem;
}

details {
  border-bottom: 1px solid rgba(15, 23, 42, 0.08);
  padding: 12px 0;
}

summary {
  cursor: pointer;
  font-weight: 500;
  color: #0f172a;
}

details p {
  margin: 8px 0 0;
  color: #475569;
}

@media (max-width: 640px) {
  .docs-header {
    padding: 12px 18px;
  }

  .docs-main {
    padding: 32px 18px 60px;
  }
}
</style>
