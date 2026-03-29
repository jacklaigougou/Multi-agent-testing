<script setup>
import { ref, computed } from 'vue'

const billNo = ref('')
const submitted = ref(false)

const demoResult = computed(() => {
  if (!billNo.value.trim()) return null
  const n = billNo.value.trim().toUpperCase()
  return {
    no: n,
    status: '海上运输中',
    vessel: 'COSCO SHIPPING · 航次 042W',
    eta: '预计抵港 2026-04-12',
    nodes: [
      { label: '已离港', place: '上海洋山港', time: '2026-03-28 14:20', done: true },
      { label: '在途', place: '太平洋', time: '—', done: true },
      { label: '下一港', place: '鹿特丹', time: '预计到港见 ETA', done: false },
    ],
  }
})

function onSubmit(e) {
  e.preventDefault()
  submitted.value = true
}
</script>

<template>
  <section id="track" class="track" aria-labelledby="track-title">
    <div class="track__inner">
      <div class="track__intro">
        <h2 id="track-title" class="track__title">货物追踪</h2>
        <p class="track__lead">
          输入提单号或我司运单号，查看在途状态。以下为前端演示数据，接入 API 后可替换为实时查询。
        </p>
      </div>
      <form class="track__form" @submit="onSubmit">
        <label class="track__label" for="bill-input">运单 / 提单号</label>
        <div class="track__row">
          <input
            id="bill-input"
            v-model="billNo"
            type="text"
            class="track__input"
            placeholder="例如 BOSU1234567890"
            autocomplete="off"
          />
          <button type="submit" class="track__submit">查询</button>
        </div>
      </form>
      <div v-if="submitted && billNo.trim() && demoResult" class="track__result" role="status">
        <div class="track__result-head">
          <span class="track__result-no">{{ demoResult.no }}</span>
          <span class="track__result-status">{{ demoResult.status }}</span>
        </div>
        <p class="track__meta">{{ demoResult.vessel }} · {{ demoResult.eta }}</p>
        <ol class="track__timeline">
          <li
            v-for="(node, i) in demoResult.nodes"
            :key="i"
            class="track__node"
            :data-done="node.done"
          >
            <span class="track__node-label">{{ node.label }}</span>
            <span class="track__node-place">{{ node.place }}</span>
            <span class="track__node-time">{{ node.time }}</span>
          </li>
        </ol>
      </div>
      <p v-else-if="submitted && !billNo.trim()" class="track__hint">请输入单号后再查询。</p>
    </div>
  </section>
</template>

<style scoped>
.track {
  padding: 0 1.25rem 4.5rem;
}

.track__inner {
  max-width: 640px;
  margin: 0 auto;
  padding: 2rem 1.5rem;
  border-radius: calc(var(--radius) + 4px);
  background: linear-gradient(165deg, rgba(15, 40, 71, 0.9), rgba(10, 21, 36, 0.95));
  border: 1px solid var(--border);
  box-shadow: var(--shadow);
}

.track__intro {
  margin-bottom: 1.5rem;
}

.track__title {
  margin: 0 0 0.5rem;
  font-size: 1.5rem;
  font-weight: 700;
}

.track__lead {
  margin: 0;
  font-size: 0.9rem;
  line-height: 1.6;
  color: var(--text-muted);
}

.track__label {
  display: block;
  margin-bottom: 0.45rem;
  font-size: 0.82rem;
  font-weight: 600;
  color: var(--text-muted);
}

.track__row {
  display: flex;
  gap: 0.65rem;
}

.track__input {
  flex: 1;
  min-width: 0;
  padding: 0.75rem 1rem;
  font-size: 0.95rem;
  color: var(--text);
  background: rgba(12, 25, 41, 0.8);
  border: 1px solid var(--border);
  border-radius: 10px;
  outline: none;
  transition: border-color 0.2s;
}

.track__input:focus {
  border-color: rgba(56, 189, 248, 0.55);
}

.track__input::placeholder {
  color: var(--text-muted);
  opacity: 0.7;
}

.track__submit {
  padding: 0.75rem 1.35rem;
  font-size: 0.92rem;
  font-weight: 600;
  color: var(--ocean-deep);
  background: var(--accent);
  border: none;
  border-radius: 10px;
  cursor: pointer;
  transition: filter 0.2s;
}

.track__submit:hover {
  filter: brightness(1.05);
}

.track__result {
  margin-top: 1.75rem;
  padding-top: 1.5rem;
  border-top: 1px solid var(--border);
}

.track__result-head {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.75rem;
  margin-bottom: 0.35rem;
}

.track__result-no {
  font-family: ui-monospace, monospace;
  font-size: 0.95rem;
  font-weight: 600;
}

.track__result-status {
  padding: 0.2rem 0.6rem;
  font-size: 0.78rem;
  font-weight: 600;
  border-radius: 999px;
  background: rgba(34, 197, 94, 0.15);
  color: #4ade80;
}

.track__meta {
  margin: 0 0 1.25rem;
  font-size: 0.85rem;
  color: var(--text-muted);
}

.track__timeline {
  list-style: none;
  margin: 0;
  padding: 0;
}

.track__node {
  display: grid;
  grid-template-columns: 1fr auto;
  gap: 0.15rem 1rem;
  padding: 0.75rem 0;
  border-left: 2px solid var(--border);
  padding-left: 1rem;
  margin-left: 0.35rem;
  position: relative;
}

.track__node::before {
  content: '';
  position: absolute;
  left: -6px;
  top: 1rem;
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: var(--text-muted);
  border: 2px solid var(--ocean-mid);
}

.track__node[data-done='true']::before {
  background: var(--accent);
  box-shadow: 0 0 0 3px var(--accent-soft);
}

.track__node-label {
  font-weight: 600;
  font-size: 0.9rem;
}

.track__node-place {
  grid-column: 1 / -1;
  font-size: 0.82rem;
  color: var(--text-muted);
}

.track__node-time {
  grid-column: 2;
  grid-row: 1;
  font-size: 0.78rem;
  color: var(--text-muted);
  align-self: start;
}

@media (max-width: 520px) {
  .track__node {
    grid-template-columns: 1fr;
  }
  .track__node-time {
    grid-column: 1;
    grid-row: auto;
  }
}

.track__hint {
  margin: 1rem 0 0;
  font-size: 0.88rem;
  color: #fbbf24;
}
</style>
