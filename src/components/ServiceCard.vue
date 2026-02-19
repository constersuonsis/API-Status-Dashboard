<script setup>
import { computed } from 'vue';

const props = defineProps({
  service: {
    type: Object,
    required: true
  }
});

const statusMeta = computed(() => {
  if (props.service.status === 'healthy') {
    return {
      label: 'Healthy',
      badge: 'bg-emerald-400/15 text-emerald-300 border-emerald-300/30',
      dot: 'bg-emerald-300'
    };
  }

  if (props.service.status === 'degraded') {
    return {
      label: 'Degraded',
      badge: 'bg-amber-400/15 text-amber-300 border-amber-300/30',
      dot: 'bg-amber-300'
    };
  }

  return {
    label: 'Outage',
    badge: 'bg-rose-400/15 text-rose-300 border-rose-300/30',
    dot: 'bg-rose-300'
  };
});

const checkedAt = computed(() =>
  new Date(props.service.lastChecked).toLocaleTimeString('en-US', {
    hour: '2-digit',
    minute: '2-digit',
    second: '2-digit'
  })
);

const uptimeWidth = computed(() => `${props.service.uptime}%`);
</script>

<template>
  <article class="service-card rounded-2xl border border-white/10 bg-slate-900/70 p-4 backdrop-blur-md">
    <div class="flex items-start justify-between gap-3">
      <div>
        <h3 class="text-lg font-bold text-white">{{ service.name }}</h3>
        <p class="mt-1 text-xs text-slate-400">{{ service.url }}</p>
      </div>
      <span
        class="inline-flex items-center gap-2 rounded-full border px-2.5 py-1 text-xs font-semibold"
        :class="statusMeta.badge"
      >
        <span class="h-2 w-2 rounded-full" :class="statusMeta.dot" />
        {{ statusMeta.label }}
      </span>
    </div>

    <div class="mt-4 grid grid-cols-3 gap-2 text-center text-sm">
      <div class="metric-block">
        <p>Latency</p>
        <strong>{{ service.latency }} ms</strong>
      </div>
      <div class="metric-block">
        <p>Uptime</p>
        <strong>{{ service.uptime }}%</strong>
      </div>
      <div class="metric-block">
        <p>Region</p>
        <strong>{{ service.region }}</strong>
      </div>
    </div>

    <div class="mt-4">
      <div class="mb-1 flex items-center justify-between text-xs text-slate-400">
        <span>Stability</span>
        <span>{{ service.uptime }}%</span>
      </div>
      <div class="h-2 overflow-hidden rounded-full bg-slate-800">
        <div
          class="h-full rounded-full bg-gradient-to-r from-cyan-300 to-teal-300 transition-all duration-500"
          :style="{ width: uptimeWidth }"
        />
      </div>
    </div>

    <p class="mt-4 text-xs text-slate-500">Checked at {{ checkedAt }}</p>
  </article>
</template>

<style scoped>
.service-card {
  transition: transform 200ms ease, border-color 200ms ease;
}

.service-card:hover {
  transform: translateY(-2px);
  border-color: rgba(125, 211, 252, 0.5);
}

.metric-block {
  @apply rounded-xl border border-white/5 bg-slate-950/50 p-2;
}

.metric-block p {
  @apply text-xs text-slate-400;
}

.metric-block strong {
  @apply mt-1 block text-slate-100;
}
</style>
