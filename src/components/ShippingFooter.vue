<script setup>
const year = new Date().getFullYear()
</script>

<template>
  <footer class="footer">
    <div class="footer__inner">
      <div class="footer__brand">
        <span class="footer__name">蓝海航运 BlueOcean</span>
        <p class="footer__tagline">连接全球主要港口，值得信赖的海运伙伴。</p>
      </div>
      <div class="footer__cols">
        <div>
          <h3 class="footer__heading">联系</h3>
          <p>400-000-0000</p>
          <p>cargo@blueocean.example</p>
        </div>
        <div>
          <h3 class="footer__heading">办公</h3>
          <p>中国 · 上海市浦东新区</p>
          <p>演示页面 · 非真实企业</p>
        </div>
      </div>
    </div>
    <p class="footer__copy">© {{ year }} 蓝海航运演示站 · Vue 3</p>
  </footer>
</template>

<style scoped>
.footer {
  padding: 2.5rem 1.25rem 2rem;
  border-top: 1px solid var(--border);
  background: rgba(7, 16, 24, 0.85);
}

.footer__inner {
  max-width: 1120px;
  margin: 0 auto;
  display: grid;
  gap: 2rem;
}

@media (min-width: 640px) {
  .footer__inner {
    grid-template-columns: 1fr 1fr;
    align-items: start;
  }
}

.footer__name {
  font-weight: 700;
  font-size: 1.05rem;
}

.footer__tagline {
  margin: 0.5rem 0 0;
  font-size: 0.88rem;
  color: var(--text-muted);
  max-width: 22rem;
  line-height: 1.5;
}

.footer__cols {
  display: grid;
  gap: 1.5rem;
}

@media (min-width: 480px) {
  .footer__cols {
    grid-template-columns: 1fr 1fr;
  }
}

.footer__heading {
  margin: 0 0 0.5rem;
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--text-muted);
}

.footer__cols p {
  margin: 0.25rem 0;
  font-size: 0.88rem;
  color: var(--text-muted);
}

.footer__copy {
  margin: 2rem auto 0;
  max-width: 1120px;
  padding-top: 1.5rem;
  border-top: 1px solid var(--border);
  font-size: 0.78rem;
  text-align: center;
  color: var(--text-muted);
}
</style>
