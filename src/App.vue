<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from 'vue';
import ServiceCard from './components/ServiceCard.vue';

const seedServices = [
  {
    id: 'svc-auth',
    name: 'Auth API',
    url: 'auth.internal.local/v1',
    status: 'healthy',
    latency: 82,
    uptime: 99.97,
    region: 'us-east',
    lastChecked: new Date().toISOString()
  },
  {
    id: 'svc-users',
    name: 'Users API',
    url: 'users.internal.local/v2',
    status: 'healthy',
    latency: 96,
    uptime: 99.91,
    region: 'us-west',
    lastChecked: new Date().toISOString()
  },
  {
    id: 'svc-billing',
    name: 'Billing API',
    url: 'billing.internal.local/v1',
    status: 'degraded',
    latency: 210,
    uptime: 98.63,
    region: 'eu-central',
    lastChecked: new Date().toISOString()
  },
  {
    id: 'svc-notify',
    name: 'Notification API',
    url: 'notify.internal.local/v1',
    status: 'healthy',
    latency: 74,
    uptime: 99.8,
    region: 'ap-south',
    lastChecked: new Date().toISOString()
  },
  {
    id: 'svc-storage',
    name: 'Storage API',
    url: 'storage.internal.local/v3',
    status: 'outage',
    latency: 0,
    uptime: 93.24,
    region: 'us-east',
    lastChecked: new Date().toISOString()
  },
  {
    id: 'svc-search',
    name: 'Search API',
    url: 'search.internal.local/v2',
    status: 'healthy',
    latency: 118,
    uptime: 99.42,
    region: 'eu-west',
    lastChecked: new Date().toISOString()
  }
];

const services = ref(seedServices.map((item) => ({ ...item })));
const searchQuery = ref('');
const selectedStatus = ref('all');
const showIssuesOnly = ref(false);
const lastRefresh = ref(new Date());

const statusOrder = {
  outage: 0,
  degraded: 1,
  healthy: 2
};

const totalServices = computed(() => services.value.length);
const healthyServices = computed(() => services.value.filter((item) => item.status === 'healthy').length);
const avgLatency = computed(() => {
  if (!services.value.length) return 0;
  const active = services.value.filter((item) => item.status !== 'outage');
  if (!active.length) return 0;
  const sum = active.reduce((acc, item) => acc + item.latency, 0);
  return Math.round(sum / active.length);
});
const avgUptime = computed(() => {
  if (!services.value.length) return 0;
  const sum = services.value.reduce((acc, item) => acc + item.uptime, 0);
  return (sum / services.value.length).toFixed(2);
});

const filteredServices = computed(() => {
  const normalized = searchQuery.value.trim().toLowerCase();

  return services.value
    .filter((item) => {
      const matchesSearch =
        !normalized ||
        item.name.toLowerCase().includes(normalized) ||
        item.url.toLowerCase().includes(normalized) ||
        item.region.toLowerCase().includes(normalized);

      const matchesStatus = selectedStatus.value === 'all' || item.status === selectedStatus.value;
      const matchesIssueFlag = !showIssuesOnly.value || item.status !== 'healthy';

      return matchesSearch && matchesStatus && matchesIssueFlag;
    })
    .sort((a, b) => statusOrder[a.status] - statusOrder[b.status] || a.name.localeCompare(b.name));
});

const lastRefreshLabel = computed(() =>
  lastRefresh.value.toLocaleTimeString('en-US', {
    hour: '2-digit',
    minute: '2-digit',
    second: '2-digit'
  })
);

let timerId;

const randomRange = (min, max) => Math.floor(Math.random() * (max - min + 1)) + min;

const nextStatus = (current) => {
  const roll = Math.random();

  if (current === 'outage') {
    if (roll < 0.55) return 'degraded';
    if (roll < 0.7) return 'healthy';
    return 'outage';
  }

  if (current === 'degraded') {
    if (roll < 0.5) return 'healthy';
    if (roll < 0.7) return 'outage';
    return 'degraded';
  }

  if (roll < 0.07) return 'outage';
  if (roll < 0.25) return 'degraded';
  return 'healthy';
};

const refreshStatuses = () => {
  services.value = services.value.map((item) => {
    const status = nextStatus(item.status);
    const baseLatency = randomRange(70, 130);

    const latency =
      status === 'outage' ? 0 : status === 'degraded' ? baseLatency + randomRange(120, 260) : baseLatency;

    const uptimeShift = status === 'healthy' ? 0.02 : status === 'degraded' ? -0.09 : -0.5;

    return {
      ...item,
      status,
      latency,
      uptime: Math.max(90, Math.min(99.99, Number((item.uptime + uptimeShift).toFixed(2)))),
      lastChecked: new Date().toISOString()
    };
  });

  lastRefresh.value = new Date();
};

onMounted(() => {
  timerId = setInterval(refreshStatuses, 10000);
});

onBeforeUnmount(() => {
  clearInterval(timerId);
});
</script>

<template>
  <div class="relative min-h-screen overflow-hidden bg-slate-950 px-4 pb-12 pt-8 text-slate-100 sm:px-8">
    <div class="pointer-events-none absolute -left-24 top-8 h-64 w-64 rounded-full bg-cyan-500/25 blur-3xl" />
    <div class="pointer-events-none absolute -right-16 bottom-20 h-72 w-72 rounded-full bg-orange-500/20 blur-3xl" />

    <main class="mx-auto max-w-7xl">
      <header class="mb-8 rounded-3xl border border-white/10 bg-white/5 p-6 backdrop-blur-xl">
        <div class="flex flex-col gap-5 lg:flex-row lg:items-end lg:justify-between">
          <div>
            <p class="text-xs uppercase tracking-[0.24em] text-cyan-300">Operations</p>
            <h1 class="mt-2 text-3xl font-black text-white sm:text-4xl">API Status Dashboard</h1>
            <p class="mt-2 max-w-2xl text-sm text-slate-300 sm:text-base">
              Track service health, latency and uptime in one live overview.
            </p>
          </div>

          <div class="flex flex-wrap items-center gap-3">
            <span class="pulse inline-flex items-center gap-2 rounded-full border border-cyan-300/40 px-3 py-1 text-xs text-cyan-200">
              <span class="h-2 w-2 rounded-full bg-cyan-300" />
              Live mock feed
            </span>
            <button
              type="button"
              @click="refreshStatuses"
              class="rounded-xl bg-cyan-400 px-4 py-2 text-sm font-semibold text-slate-950 transition hover:bg-cyan-300"
            >
              Refresh now
            </button>
          </div>
        </div>

        <div class="mt-5 text-sm text-slate-300">Last update: {{ lastRefreshLabel }}</div>
      </header>

      <section class="mb-8 grid gap-4 sm:grid-cols-2 xl:grid-cols-4">
        <article class="kpi-card">
          <p>Total APIs</p>
          <h2>{{ totalServices }}</h2>
        </article>
        <article class="kpi-card">
          <p>Healthy</p>
          <h2>{{ healthyServices }}</h2>
        </article>
        <article class="kpi-card">
          <p>Avg Latency</p>
          <h2>{{ avgLatency }} ms</h2>
        </article>
        <article class="kpi-card">
          <p>Avg Uptime</p>
          <h2>{{ avgUptime }}%</h2>
        </article>
      </section>

      <section class="mb-6 rounded-2xl border border-white/10 bg-slate-900/70 p-4 backdrop-blur-md sm:p-5">
        <div class="grid gap-3 md:grid-cols-[1.3fr_0.7fr_auto]">
          <input
            v-model="searchQuery"
            type="text"
            placeholder="Search by service, region, endpoint"
            class="rounded-xl border border-white/15 bg-slate-950/70 px-4 py-2.5 text-sm text-slate-100 outline-none ring-cyan-300 transition focus:ring-2"
          />
          <select
            v-model="selectedStatus"
            class="rounded-xl border border-white/15 bg-slate-950/70 px-4 py-2.5 text-sm text-slate-100 outline-none ring-cyan-300 transition focus:ring-2"
          >
            <option value="all">All statuses</option>
            <option value="healthy">Healthy</option>
            <option value="degraded">Degraded</option>
            <option value="outage">Outage</option>
          </select>
          <label class="flex items-center gap-2 rounded-xl border border-white/15 px-4 py-2.5 text-sm text-slate-200">
            <input v-model="showIssuesOnly" type="checkbox" class="h-4 w-4 accent-orange-400" />
            Issues only
          </label>
        </div>
      </section>

      <section class="grid gap-4 md:grid-cols-2 xl:grid-cols-3">
        <ServiceCard v-for="service in filteredServices" :key="service.id" :service="service" />
      </section>

      <div
        v-if="!filteredServices.length"
        class="mt-6 rounded-2xl border border-dashed border-white/20 bg-slate-900/60 p-10 text-center text-sm text-slate-400"
      >
        No services match current filters.
      </div>
    </main>
  </div>
</template>

<style scoped>
.kpi-card {
  @apply rounded-2xl border border-white/10 bg-slate-900/60 p-4 backdrop-blur-md;
}

.kpi-card p {
  @apply text-xs uppercase tracking-[0.18em] text-slate-400;
}

.kpi-card h2 {
  @apply mt-2 text-2xl font-bold text-white;
}

.pulse {
  animation: pulseGlow 1.8s ease-in-out infinite;
}

@keyframes pulseGlow {
  0%,
  100% {
    box-shadow: 0 0 0 0 rgba(103, 232, 249, 0.45);
  }
  50% {
    box-shadow: 0 0 0 10px rgba(103, 232, 249, 0);
  }
}
</style>
