<script setup>
const stats = [
  { value: '120+', label: '合作港口' },
  { value: '48h', label: '平均报关时效' },
  { value: '99.2%', label: '准班率' },
]
</script>

<template>
  <section class="hero" aria-labelledby="hero-title">
    <div class="hero__grid">
      <div class="hero__copy">
        <p class="hero__eyebrow">全球海运 · 端到端供应链</p>
        <h1 id="hero-title" class="hero__title">
          连接港口与城市<br />
          <span class="hero__title-accent">可靠送达每一程</span>
        </h1>
        <p class="hero__lead">
          整箱与拼箱海运、报关与保税仓储一体化方案。以透明追踪与稳定船期，支撑您的跨境贸易。
        </p>
        <div class="hero__actions">
          <a class="hero__btn hero__btn--primary" href="#track">立即追踪货物</a>
          <a class="hero__btn hero__btn--ghost" href="#services">了解服务</a>
        </div>
        <dl class="hero__stats">
          <div v-for="s in stats" :key="s.label" class="hero__stat">
            <dt class="hero__stat-value">{{ s.value }}</dt>
            <dd class="hero__stat-label">{{ s.label }}</dd>
          </div>
        </dl>
      </div>
      <div class="hero__visual" aria-hidden="true">
        <div class="hero__card">
          <div class="hero__card-header">
            <span class="hero__dot" />
            <span class="hero__card-title">在途订单</span>
          </div>
          <ul class="hero__list">
            <li>
              <span class="hero__route">上海 → 鹿特丹</span>
              <span class="hero__badge hero__badge--sea">海运</span>
            </li>
            <li>
              <span class="hero__route">宁波 → 洛杉矶</span>
              <span class="hero__badge hero__badge--ok">在港</span>
            </li>
            <li>
              <span class="hero__route">深圳 → 新加坡</span>
              <span class="hero__badge">报关中</span>
            </li>
          </ul>
          <div class="hero__wave" />
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  padding: 3rem 1.25rem 4rem;
  max-width: 1120px;
  margin: 0 auto;
}

.hero__grid {
  display: grid;
  gap: 2.5rem;
  align-items: center;
}

@media (min-width: 900px) {
  .hero__grid {
    grid-template-columns: 1fr 1fr;
    gap: 3rem;
  }
}

.hero__eyebrow {
  margin: 0 0 0.75rem;
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--accent);
}

.hero__title {
  margin: 0 0 1rem;
  font-size: clamp(1.85rem, 4vw, 2.65rem);
  font-weight: 700;
  line-height: 1.2;
  letter-spacing: -0.02em;
}

.hero__title-accent {
  background: linear-gradient(120deg, #e0f2fe, var(--accent));
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

.hero__lead {
  margin: 0 0 1.75rem;
  max-width: 32rem;
  font-size: 1.02rem;
  line-height: 1.65;
  color: var(--text-muted);
}

.hero__actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
  margin-bottom: 2.25rem;
}

.hero__btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.75rem 1.35rem;
  font-size: 0.95rem;
  font-weight: 600;
  border-radius: 12px;
  transition: transform 0.2s, box-shadow 0.2s, background 0.2s;
}

.hero__btn--primary {
  color: var(--ocean-deep);
  background: var(--accent);
  box-shadow: 0 12px 40px rgba(56, 189, 248, 0.3);
}

.hero__btn--primary:hover {
  transform: translateY(-2px);
}

.hero__btn--ghost {
  color: var(--text);
  border: 1px solid var(--border);
  background: var(--surface);
}

.hero__btn--ghost:hover {
  border-color: rgba(56, 189, 248, 0.45);
  background: var(--accent-soft);
}

.hero__stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
  margin: 0;
  padding: 1.25rem 0 0;
  border-top: 1px solid var(--border);
}

.hero__stat {
  margin: 0;
  text-align: left;
}

.hero__stat-value {
  margin: 0 0 0.2rem;
  font-size: 1.35rem;
  font-weight: 700;
  color: var(--text);
}

.hero__stat-label {
  margin: 0;
  font-size: 0.78rem;
  color: var(--text-muted);
}

.hero__visual {
  display: flex;
  justify-content: center;
}

.hero__card {
  width: 100%;
  max-width: 400px;
  padding: 1.35rem;
  border-radius: var(--radius);
  background: var(--surface);
  border: 1px solid var(--border);
  box-shadow: var(--shadow);
  position: relative;
  overflow: hidden;
}

.hero__card-header {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

.hero__dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #22c55e;
  box-shadow: 0 0 12px rgba(34, 197, 94, 0.6);
}

.hero__card-title {
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--text-muted);
}

.hero__list {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 0.85rem;
}

.hero__list li {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.75rem;
  font-size: 0.9rem;
}

.hero__route {
  color: var(--text);
}

.hero__badge {
  padding: 0.2rem 0.55rem;
  font-size: 0.72rem;
  font-weight: 600;
  border-radius: 6px;
  background: rgba(148, 163, 184, 0.15);
  color: var(--text-muted);
}

.hero__badge--sea {
  background: var(--accent-soft);
  color: var(--accent);
}

.hero__badge--ok {
  background: rgba(34, 197, 94, 0.15);
  color: #4ade80;
}

.hero__wave {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 48px;
  background: linear-gradient(
    180deg,
    transparent,
    rgba(56, 189, 248, 0.08)
  );
  mask-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 1200 48'%3E%3Cpath fill='%23000' d='M0 24c200-16 400 16 600 0s400-16 600 0v24H0z'/%3E%3C/svg%3E");
  mask-size: cover;
  pointer-events: none;
}
</style>
