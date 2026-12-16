<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import * as echarts from 'echarts'
import nanchangGeo from '@/assets/geo/nanchang.json'
import { districts } from '@/data/nanchangHousePrice'

echarts.registerMap('nanchang', nanchangGeo)

const formatMoney = (n) => n.toLocaleString('zh-CN')

const sorted = computed(() => [...districts].sort((a, b) => b.price - a.price))
const totalListings = computed(() => districts.reduce((sum, d) => sum + d.listings, 0))
const cityAvg = computed(() =>
  Math.round(districts.reduce((sum, d) => sum + d.price * d.listings, 0) / totalListings.value),
)
const highest = computed(() => sorted.value[0])
const lowest = computed(() => sorted.value[sorted.value.length - 1])

const selectedName = ref(highest.value.name)
const selected = computed(() => districts.find((d) => d.name === selectedName.value))
const rank = computed(() => sorted.value.findIndex((d) => d.name === selectedName.value) + 1)
const diffToCityAvg = computed(() =>
  (((selected.value.price - cityAvg.value) / cityAvg.value) * 100).toFixed(1),
)

const chartEl = ref(null)
let chart = null
let resizeObserver = null

function tooltipHtml(name) {
  const d = districts.find((x) => x.name === name)
  if (!d) return name
  return `<div style="font-weight:600;margin-bottom:4px;color:#0f172a">${d.name}</div>
    均价：<b style="color:#2691d8">${formatMoney(d.price)}</b> 元/㎡<br/>
    环比：${d.change >= 0 ? '+' : ''}${d.change}%<br/>
    在售房源：${formatMoney(d.listings)} 套`
}

function selectDistrict(name, fromMap = false) {
  const prev = selectedName.value
  selectedName.value = name
  if (!chart || fromMap || prev === name) return
  if (prev) chart.dispatchAction({ type: 'unselect', seriesIndex: 0, name: prev })
  chart.dispatchAction({ type: 'select', seriesIndex: 0, name })
}

function renderChart() {
  chart = echarts.init(chartEl.value)
  const prices = districts.map((d) => d.price)
  chart.setOption({
    tooltip: {
      trigger: 'item',
      backgroundColor: '#ffffff',
      borderColor: 'rgba(38, 145, 216, 0.35)',
      borderWidth: 1,
      padding: [10, 14],
      textStyle: { color: '#475569', fontSize: 13 },
      extraCssText: 'box-shadow: 0 6px 20px rgba(15, 23, 42, 0.12); border-radius: 8px;',
      formatter: (p) => tooltipHtml(p.name),
    },
    visualMap: {
      type: 'continuous',
      min: Math.min(...prices),
      max: Math.max(...prices),
      left: 20,
      bottom: 20,
      itemWidth: 12,
      itemHeight: 130,
      text: ['高', '低'],
      textStyle: { color: '#64748b' },
      calculable: true,
      precision: 0,
      inRange: { color: ['#bae6fd', '#7dd3fc', '#fcd34d', '#fb923c', '#ef4444'] },
    },
    series: [
      {
        name: '二手房均价',
        type: 'map',
        map: 'nanchang',
        roam: true,
        scaleLimit: { min: 1, max: 5 },
        selectedMode: 'single',
        layoutCenter: ['50%', '50%'],
        layoutSize: '96%',
        label: { show: true, color: '#334155', fontSize: 12 },
        itemStyle: { areaColor: '#e2e8f0', borderColor: '#ffffff', borderWidth: 1.5 },
        emphasis: {
          label: { color: '#0f172a', fontWeight: 'bold' },
          itemStyle: { areaColor: '#bae6fd', borderColor: '#2691d8', borderWidth: 2 },
        },
        select: {
          label: { color: '#0f172a', fontWeight: 'bold' },
          itemStyle: {
            areaColor: '#ffffff',
            borderColor: '#2691d8',
            borderWidth: 2.5,
            shadowBlur: 10,
            shadowColor: 'rgba(38, 145, 216, 0.35)',
          },
        },
        data: districts.map((d) => ({ name: d.name, value: d.price })),
      },
    ],
  })
  chart.on('click', (p) => {
    if (p.componentType === 'series' && districts.some((d) => d.name === p.name)) {
      selectDistrict(p.name, true)
    }
  })
  chart.dispatchAction({ type: 'select', seriesIndex: 0, name: selectedName.value })
}

onMounted(() => {
  renderChart()
  resizeObserver = new ResizeObserver(() => chart?.resize())
  resizeObserver.observe(chartEl.value)
})

onBeforeUnmount(() => {
  resizeObserver?.disconnect()
  chart?.dispose()
  chart = null
})
</script>

<template>
  <div class="map-page">
    <section class="stat-row">
      <div class="stat-card">
        <span class="stat-label">全市二手房均价</span>
        <span class="stat-value">{{ formatMoney(cityAvg) }}<small>元/㎡</small></span>
      </div>
      <div class="stat-card">
        <span class="stat-label">在售房源总量</span>
        <span class="stat-value">{{ formatMoney(totalListings) }}<small>套</small></span>
      </div>
      <div class="stat-card">
        <span class="stat-label">均价最高区县</span>
        <span class="stat-value">{{ highest.name }}<small>{{ formatMoney(highest.price) }} 元/㎡</small></span>
      </div>
      <div class="stat-card">
        <span class="stat-label">均价最低区县</span>
        <span class="stat-value">{{ lowest.name }}<small>{{ formatMoney(lowest.price) }} 元/㎡</small></span>
      </div>
    </section>

    <section class="content">
      <div class="panel map-panel">
        <div class="panel-head">
          <h2>南昌市各区县房价分布</h2>
          <span class="panel-sub">单位：元/㎡ · 点击区县查看详情，可滚轮缩放</span>
        </div>
        <div ref="chartEl" class="chart"></div>
      </div>

      <aside class="panel side-panel">
        <div class="panel-head">
          <h2>区县详情</h2>
          <span class="panel-sub">共 {{ districts.length }} 个区县</span>
        </div>

        <div class="detail">
          <div class="detail-name">{{ selected.name }}</div>
          <div class="detail-price">
            {{ formatMoney(selected.price) }}<small>元/㎡</small>
          </div>
          <div class="detail-tags">
            <span class="tag" :class="selected.change >= 0 ? 'up' : 'down'">
              环比 {{ selected.change >= 0 ? '+' : '' }}{{ selected.change }}%
            </span>
            <span class="tag neutral">均价排名 {{ rank }} / {{ districts.length }}</span>
            <span class="tag neutral">
              较全市均价 {{ diffToCityAvg >= 0 ? '+' : '' }}{{ diffToCityAvg }}%
            </span>
          </div>
          <div class="detail-grid">
            <div><span>在售房源</span><b>{{ formatMoney(selected.listings) }} 套</b></div>
            <div><span>全市均价</span><b>{{ formatMoney(cityAvg) }} 元/㎡</b></div>
          </div>
        </div>

        <ul class="district-list">
          <li
            v-for="(d, i) in sorted"
            :key="d.name"
            :class="{ active: d.name === selectedName }"
            @click="selectDistrict(d.name)"
          >
            <span class="idx">{{ i + 1 }}</span>
            <span class="dname">{{ d.name }}</span>
            <span class="dprice">{{ formatMoney(d.price) }}</span>
            <span class="dchange" :class="d.change >= 0 ? 'up' : 'down'">
              {{ d.change >= 0 ? '+' : '' }}{{ d.change }}%
            </span>
          </li>
        </ul>
      </aside>
    </section>
  </div>
</template>

<style scoped>
.map-page {
  flex: 1;
  min-height: 0;
  display: flex;
  flex-direction: column;
  gap: 16px;
  padding: 16px 24px 24px;
}

.stat-row {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 16px;
}

.stat-card {
  display: flex;
  flex-direction: column;
  gap: 8px;
  padding: 16px 20px;
  border-radius: 12px;
  background: #ffffff;
  border: 1px solid rgba(15, 23, 42, 0.06);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.06);
}

.stat-label {
  font-size: 13px;
  color: #64748b;
}

.stat-value {
  font-size: 24px;
  font-weight: 700;
  color: #0f172a;
  display: flex;
  align-items: baseline;
  gap: 8px;
  flex-wrap: wrap;
}

.stat-value small {
  font-size: 13px;
  font-weight: 400;
  color: #64748b;
}

.content {
  flex: 1;
  min-height: 0;
  display: grid;
  grid-template-columns: minmax(0, 1fr) 340px;
  gap: 16px;
}

.panel {
  border-radius: 12px;
  background: #ffffff;
  border: 1px solid rgba(15, 23, 42, 0.06);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.06);
  display: flex;
  flex-direction: column;
  min-height: 0;
}

.panel-head {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 12px;
  padding: 14px 18px 0;
}

.panel-head h2 {
  margin: 0;
  font-size: 16px;
  font-weight: 600;
  color: #0f172a;
}

.panel-sub {
  font-size: 12px;
  color: #94a3b8;
}

.chart {
  flex: 1;
  min-height: 440px;
}

.side-panel {
  overflow: hidden;
}

.detail {
  padding: 16px 18px;
  border-bottom: 1px solid rgba(15, 23, 42, 0.06);
}

.detail-name {
  font-size: 15px;
  color: #64748b;
}

.detail-price {
  margin-top: 4px;
  font-size: 30px;
  font-weight: 700;
  color: #2691d8;
  display: flex;
  align-items: baseline;
  gap: 6px;
}

.detail-price small {
  font-size: 13px;
  font-weight: 400;
  color: #64748b;
}

.detail-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 12px;
}

.tag {
  font-size: 12px;
  padding: 3px 10px;
  border-radius: 999px;
  border: 1px solid transparent;
}

.tag.up {
  color: #dc2626;
  background: #fef2f2;
  border-color: #fecaca;
}

.tag.down {
  color: #16a34a;
  background: #f0fdf4;
  border-color: #bbf7d0;
}

.tag.neutral {
  color: #475569;
  background: #f1f5f9;
  border-color: #e2e8f0;
}

.detail-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
  margin-top: 14px;
}

.detail-grid div {
  display: flex;
  flex-direction: column;
  gap: 4px;
  padding: 10px 12px;
  border-radius: 8px;
  background: #f8fafc;
}

.detail-grid span {
  font-size: 12px;
  color: #94a3b8;
}

.detail-grid b {
  font-size: 14px;
  font-weight: 600;
  color: #0f172a;
}

.district-list {
  list-style: none;
  margin: 0;
  padding: 8px;
  overflow-y: auto;
  flex: 1;
}

.district-list li {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 9px 10px;
  border-radius: 8px;
  cursor: pointer;
  font-size: 13px;
  color: #475569;
  transition: background 0.15s;
}

.district-list li:hover {
  background: rgba(38, 145, 216, 0.06);
}

.district-list li.active {
  background: rgba(38, 145, 216, 0.1);
  color: #0f172a;
}

.idx {
  width: 18px;
  text-align: center;
  font-size: 12px;
  color: #94a3b8;
}

.district-list li.active .idx {
  color: #2691d8;
  font-weight: 700;
}

.dname {
  flex: 1;
}

.dprice {
  font-variant-numeric: tabular-nums;
  color: #0f172a;
}

.dchange {
  width: 52px;
  text-align: right;
  font-size: 12px;
  font-variant-numeric: tabular-nums;
}

.dchange.up,
.up {
  color: #dc2626;
}

.dchange.down,
.down {
  color: #16a34a;
}

@media (max-width: 1100px) {
  .stat-row {
    grid-template-columns: repeat(2, 1fr);
  }

  .content {
    grid-template-columns: 1fr;
  }

  .side-panel {
    max-height: 520px;
  }
}
</style>
