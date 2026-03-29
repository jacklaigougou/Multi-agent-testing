<script setup>
const links = [
  { href: '#services', label: '服务' },
  { href: '#routes', label: '航线' },
  { href: '#track', label: '追踪' },
]
</script>

<template>
  <header class="nav">
    <div class="nav__inner">
      <a class="nav__brand" href="#">
        <span class="nav__logo" aria-hidden="true" />
        <span class="nav__title">蓝海航运</span>
      </a>
      <nav class="nav__links" aria-label="主导航">
        <a v-for="item in links" :key="item.href" :href="item.href" class="nav__link">
          {{ item.label }}
        </a>
      </nav>
      <a class="nav__cta" href="#track">查询运单</a>
    </div>
  </header>
</template>

<style scoped>
.nav {
  position: sticky;
  top: 0;
  z-index: 50;
  padding: 0.75rem 1.25rem;
  backdrop-filter: blur(12px);
  background: rgba(10, 21, 36, 0.75);
  border-bottom: 1px solid var(--border);
}

.nav__inner {
  max-width: 1120px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
}

.nav__brand {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  font-weight: 700;
  font-size: 1.05rem;
  letter-spacing: 0.02em;
}

.nav__logo {
  width: 36px;
  height: 36px;
  border-radius: 10px;
  background: linear-gradient(145deg, var(--ocean-light), var(--ocean-mid));
  box-shadow: 0 4px 16px rgba(56, 189, 248, 0.25);
  position: relative;
}

.nav__logo::after {
  content: '';
  position: absolute;
  inset: 8px;
  border-radius: 4px;
  background: linear-gradient(180deg, #7dd3fc, #38bdf8);
  clip-path: polygon(10% 40%, 50% 20%, 90% 40%, 85% 85%, 15% 85%);
}

.nav__links {
  display: none;
  align-items: center;
  gap: 1.75rem;
}

@media (min-width: 640px) {
  .nav__links {
    display: flex;
  }
}

.nav__link {
  font-size: 0.92rem;
  color: var(--text-muted);
  transition: color 0.2s;
}

.nav__link:hover {
  color: var(--accent);
}

.nav__cta {
  padding: 0.5rem 1.1rem;
  font-size: 0.88rem;
  font-weight: 600;
  color: var(--ocean-deep);
  background: var(--accent);
  border-radius: 999px;
  transition: transform 0.2s, box-shadow 0.2s;
}

.nav__cta:hover {
  transform: translateY(-1px);
  box-shadow: 0 8px 24px rgba(56, 189, 248, 0.35);
}
</style>
