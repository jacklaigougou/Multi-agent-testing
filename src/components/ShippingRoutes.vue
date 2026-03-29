<script setup>
const routes = [
  { line: '远东 — 欧洲', time: '28–35 天', freq: '周班' },
  { line: '中国 — 美西', time: '14–18 天', freq: '周班' },
  { line: '中国 — 东南亚', time: '5–10 天', freq: '多班' },
  { line: '中国 — 中东', time: '18–24 天', freq: '周班' },
]
</script>

<template>
  <section id="routes" class="section" aria-labelledby="routes-title">
    <div class="section__head">
      <h2 id="routes-title" class="section__title">热门航线</h2>
      <p class="section__sub">典型航程与班期仅供参考，以订舱确认为准。</p>
    </div>
    <div class="table-wrap">
      <table class="table">
        <thead>
          <tr>
            <th scope="col">航线</th>
            <th scope="col">航程</th>
            <th scope="col">班期</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="r in routes" :key="r.line">
            <td>{{ r.line }}</td>
            <td>{{ r.time }}</td>
            <td><span class="pill">{{ r.freq }}</span></td>
          </tr>
        </tbody>
      </table>
    </div>
  </section>
</template>

<style scoped>
.section {
  padding: 0 1.25rem 4rem;
  max-width: 1120px;
  margin: 0 auto;
}

.section__head {
  margin-bottom: 1.5rem;
  text-align: center;
}

.section__title {
  margin: 0 0 0.5rem;
  font-size: 1.65rem;
  font-weight: 700;
  letter-spacing: -0.02em;
}

.section__sub {
  margin: 0;
  font-size: 0.98rem;
  color: var(--text-muted);
}

.table-wrap {
  border-radius: var(--radius);
  border: 1px solid var(--border);
  overflow: hidden;
  background: var(--surface);
}

.table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.92rem;
}

.table th,
.table td {
  padding: 0.95rem 1.15rem;
  text-align: left;
  border-bottom: 1px solid var(--border);
}

.table th {
  font-weight: 600;
  color: var(--text-muted);
  background: rgba(12, 25, 41, 0.5);
}

.table tbody tr:last-child td {
  border-bottom: none;
}

.table tbody tr:hover td {
  background: rgba(56, 189, 248, 0.06);
}

.pill {
  display: inline-block;
  padding: 0.2rem 0.6rem;
  font-size: 0.78rem;
  font-weight: 600;
  border-radius: 999px;
  background: var(--accent-soft);
  color: var(--accent);
}
</style>
