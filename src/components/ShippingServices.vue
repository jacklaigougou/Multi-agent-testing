<script setup>
const services = [
  {
    title: '整箱海运 FCL',
    desc: '标准箱与特种箱资源，优先舱位与合约价，适合货量稳定的大宗与项目货。',
    icon: 'box',
  },
  {
    title: '拼箱 LCL',
    desc: '按立方计费，灵活集货，覆盖主要枢纽港，降低中小批量出运成本。',
    icon: 'cube',
  },
  {
    title: '报关与单证',
    desc: '进出口申报、产地证与信用证审单，合规团队缩短在港停留时间。',
    icon: 'doc',
  },
  {
    title: '仓储与分拨',
    desc: '保税与非保税仓配，越库与区域配送，衔接最后一公里。',
    icon: 'wh',
  },
]
</script>

<template>
  <section id="services" class="section" aria-labelledby="services-title">
    <div class="section__head">
      <h2 id="services-title" class="section__title">核心服务</h2>
      <p class="section__sub">
        从订舱到目的港交付，模块化组合，按行业与航线定制 SLA。
      </p>
    </div>
    <div class="cards">
      <article v-for="item in services" :key="item.title" class="card">
        <div class="card__icon" :data-icon="item.icon" aria-hidden="true" />
        <h3 class="card__title">{{ item.title }}</h3>
        <p class="card__desc">{{ item.desc }}</p>
      </article>
    </div>
  </section>
</template>

<style scoped>
.section {
  padding: 2rem 1.25rem 4rem;
  max-width: 1120px;
  margin: 0 auto;
}

.section__head {
  margin-bottom: 2rem;
  text-align: center;
}

.section__title {
  margin: 0 0 0.5rem;
  font-size: 1.65rem;
  font-weight: 700;
  letter-spacing: -0.02em;
}

.section__sub {
  margin: 0 auto;
  max-width: 36rem;
  font-size: 0.98rem;
  line-height: 1.6;
  color: var(--text-muted);
}

.cards {
  display: grid;
  gap: 1.25rem;
}

@media (min-width: 640px) {
  .cards {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 960px) {
  .cards {
    grid-template-columns: repeat(4, 1fr);
  }
}

.card {
  padding: 1.35rem;
  border-radius: var(--radius);
  background: var(--surface);
  border: 1px solid var(--border);
  transition: border-color 0.2s, transform 0.2s;
}

.card:hover {
  border-color: rgba(56, 189, 248, 0.35);
  transform: translateY(-3px);
}

.card__icon {
  width: 44px;
  height: 44px;
  margin-bottom: 1rem;
  border-radius: 12px;
  background: var(--accent-soft);
  position: relative;
}

.card__icon[data-icon='box']::after {
  content: '';
  position: absolute;
  inset: 10px;
  border: 2px solid var(--accent);
  border-radius: 4px;
}

.card__icon[data-icon='cube']::after {
  content: '';
  position: absolute;
  inset: 11px;
  background: linear-gradient(135deg, var(--accent), #0284c7);
  border-radius: 4px;
  opacity: 0.85;
}

.card__icon[data-icon='doc']::after {
  content: '';
  position: absolute;
  left: 12px;
  right: 12px;
  top: 11px;
  bottom: 11px;
  border: 2px solid var(--accent);
  border-radius: 4px;
  border-top-width: 6px;
}

.card__icon[data-icon='wh']::after {
  content: '';
  position: absolute;
  left: 10px;
  right: 10px;
  bottom: 10px;
  height: 14px;
  border: 2px solid var(--accent);
  border-radius: 2px 2px 0 0;
  border-bottom: none;
}

.card__icon[data-icon='wh']::before {
  content: '';
  position: absolute;
  left: 14px;
  right: 14px;
  top: 12px;
  height: 10px;
  border: 2px solid var(--accent);
  border-radius: 2px;
  opacity: 0.6;
}

.card__title {
  margin: 0 0 0.5rem;
  font-size: 1.05rem;
  font-weight: 700;
}

.card__desc {
  margin: 0;
  font-size: 0.88rem;
  line-height: 1.55;
  color: var(--text-muted);
}
</style>
