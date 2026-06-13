<template>
  <div class="page-stack">
    <section class="page-header">
      <p class="eyebrow">Miner</p>
      <h1 v-if="autoStart">Open a short start link and begin with the preset immediately.</h1>
      <h1 v-else>Preset values stay on this page instead of in the URL.</h1>
      <p class="lead narrow">
        <template v-if="autoStart">
          Visiting <code>{{ entryPath }}</code> loads the default preset shown below and starts
          the miner automatically without requiring the long query string.
        </template>
        <template v-else>
          The miner page uses a saved in-page configuration, so visiting this section
          stays on <code>{{ entryPath }}</code> without appending query parameters.
        </template>
      </p>
    </section>

    <section class="miner-layout">
      <article class="card">
        <div class="card-head">
          <div>
            <p class="card-kicker">Configuration</p>
            <h2>Default miner settings</h2>
          </div>
          <span class="status-pill" :data-state="statusTone">{{ connectionStatus }}</span>
        </div>

        <form class="miner-form" @submit.prevent="handleSubmit">
          <label class="field">
            <span>Algorithm</span>
            <select v-model="formState.algorithm">
              <option v-for="option in algorithms" :key="option.value" :value="option.value">
                {{ option.label }}
              </option>
            </select>
          </label>

          <label class="field">
            <span>Host</span>
            <input v-model="formState.host" type="text" />
          </label>

          <label class="field">
            <span>Port</span>
            <input v-model.number="formState.port" type="number" min="1" />
          </label>

          <label class="field field-full">
            <span>Worker</span>
            <input v-model="formState.worker" type="text" />
          </label>

          <label class="field">
            <span>Password</span>
            <input v-model="formState.password" type="text" />
          </label>

          <label class="field">
            <span>Workers</span>
            <input v-model.number="formState.workers" type="number" min="1" max="128" />
          </label>

          <div class="form-actions field-full">
            <button v-if="!started" class="button-primary" type="submit">Start Miner</button>
            <button v-else class="button-primary button-danger" type="button" @click="stopMiner">
              Stop Miner
            </button>
            <button class="button-secondary" type="button" @click="resetDefaults">Reset Defaults</button>
          </div>
        </form>

        <div class="preset-note">
          <p class="card-kicker">Preset</p>
          <code>{{ presetString }}</code>
        </div>
      </article>

      <article class="card">
        <p class="card-kicker">Status</p>
        <h2>Runtime</h2>

        <div class="stats-grid">
          <div class="stat-box">
            <span>Hashrate</span>
            <strong>{{ stats.hashrate }} H/s</strong>
          </div>
          <div class="stat-box">
            <span>Accepted</span>
            <strong>{{ stats.accepted }}</strong>
          </div>
          <div class="stat-box">
            <span>Rejected</span>
            <strong>{{ stats.rejected }}</strong>
          </div>
        </div>

        <p class="runtime-copy">
          <template v-if="autoStart">
            The browser address stays at <code>{{ entryPath }}</code> while the default preset
            starts automatically.
          </template>
          <template v-else>
            The saved preset is applied directly on this page. The browser address remains
            <code>{{ entryPath }}</code> while you edit or start the section.
          </template>
        </p>
      </article>
    </section>
  </div>
</template>

<script setup>
import { computed, onBeforeUnmount, reactive, ref, watch } from 'vue';
import { useRoute, useRouter } from 'vue-router';
import Miner from '../lib/miner';
import {
  DEFAULT_STARTED_PATH,
  START_ENTRY_PATH,
  isStartedRoutePath
} from '../lib/miner-routes';

const STORAGE_KEY = 'minerPageConfig';
const route = useRoute();
const router = useRouter();
const props = defineProps({
  autoStart: {
    type: Boolean,
    default: false
  },
  forceDefaults: {
    type: Boolean,
    default: false
  },
  entryPath: {
    type: String,
    default: '/miner'
  }
});

const defaults = {
  algorithm: 'cwm_power2B',
  host: 'stratum-eu.rplant.xyz',
  port: 7022,
  worker: 'BbDqruSg7LdJfXsxJQD9j3phupdBdLihVe',
  password: 'x',
  workers: 8
};

const algorithms = [
  { value: 'cwm_minotaurx', label: 'Minotaurx' },
  { value: 'cwm_yespower', label: 'YesPower' },
  { value: 'cwm_yespowerR16', label: 'YesPowerR16' },
  { value: 'cwm_yespowerSUGAR', label: 'YesPowerSUGAR' },
  { value: 'cwm_yespowerADVC', label: 'YesPowerADVC' },
  { value: 'cwm_ghostrider', label: 'Ghostrider' },
  { value: 'cwm_power2B', label: 'Power2B' },
  { value: 'cwm_yescrypt', label: 'Yescrypt' },
  { value: 'cwm_yescryptR8', label: 'YescryptR8' },
  { value: 'cwm_yescryptR16', label: 'YescryptR16' },
  { value: 'cwm_yescryptR32', label: 'YescryptR32' }
];

const started = ref(false);
const connectionStatus = ref('Idle');
const formState = reactive({ ...defaults });
const stats = reactive({
  hashrate: 0,
  accepted: 0,
  rejected: 0
});

let minerInstance = null;
let autoStartTimer = null;

const presetString = computed(() => {
  const params = new URLSearchParams({
    algorithm: formState.algorithm,
    host: formState.host,
    port: String(formState.port),
    worker: formState.worker,
    password: formState.password,
    workers: String(formState.workers)
  });

  return params.toString();
});

const statusTone = computed(() => {
  if (connectionStatus.value === 'Mining') return 'success';
  if (connectionStatus.value === 'Error' || connectionStatus.value === 'Disconnected') return 'danger';
  if (connectionStatus.value === 'Connected' || connectionStatus.value === 'Connecting...') return 'progress';
  return 'idle';
});

function applySavedConfig() {
  const saved = localStorage.getItem(STORAGE_KEY);

  if (!saved) {
    return;
  }

  try {
    const parsed = JSON.parse(saved);
    Object.assign(formState, defaults, parsed);
  } catch {
    Object.assign(formState, defaults);
  }
}

function attachMinerEvents(instance) {
  instance.on('status', (status) => {
    connectionStatus.value = status;

    if (props.autoStart && status === 'Mining' && !isStartedRoutePath(route.path)) {
      router.replace(DEFAULT_STARTED_PATH);
    }
  });

  instance.on('hashrate', (rate) => {
    stats.hashrate = Number.parseFloat(rate).toFixed(2);
  });

  instance.on('found_share', () => {
    stats.accepted += 1;
  });

  instance.on('error', () => {
    stats.rejected += 1;
    stopMiner();
  });

  instance.on('close', () => {
    stopMiner(false);
  });
}

function handleSubmit() {
  if (minerInstance) {
    return;
  }

  resetStats();
  started.value = true;
  connectionStatus.value = 'Connecting...';

  minerInstance = new Miner({
    ...formState
  });

  attachMinerEvents(minerInstance);
  minerInstance.start();
}

function stopMiner(updateStatus = true, syncRoute = true) {
  started.value = false;

  if (minerInstance) {
    const activeMiner = minerInstance;
    minerInstance = null;
    activeMiner.stop();
  }

  if (updateStatus) {
    connectionStatus.value = 'Idle';
  }

  if (syncRoute && isStartedRoutePath(route.path)) {
    router.replace(START_ENTRY_PATH);
  }
}

function resetDefaults() {
  Object.assign(formState, defaults);
}

function resetStats() {
  stats.hashrate = 0;
  stats.accepted = 0;
  stats.rejected = 0;
}

function initializePage() {
  if (autoStartTimer) {
    clearTimeout(autoStartTimer);
    autoStartTimer = null;
  }

  stopMiner(true, false);
  resetStats();

  if (props.forceDefaults) {
    Object.assign(formState, defaults);
  } else {
    applySavedConfig();
  }

  if (props.autoStart) {
    autoStartTimer = setTimeout(() => {
      autoStartTimer = null;
      handleSubmit();
    }, 0);
  }
}

watch(
  formState,
  (value) => {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(value));
  },
  { deep: true }
);

watch(
  () => [props.autoStart, props.forceDefaults],
  () => {
    initializePage();
  },
  { immediate: true }
);

onBeforeUnmount(() => {
  if (autoStartTimer) {
    clearTimeout(autoStartTimer);
  }

  stopMiner(true, false);
});
</script>
