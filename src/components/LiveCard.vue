<script setup>
import LiveBadge from './LiveBadge.vue'

const props = defineProps({
  live: { type: Object, required: true },
})

const emit = defineEmits(['ask'])

function formatDateTime(dtStr) {
  if (!dtStr) return ''
  const d = new Date(dtStr)
  const day = String(d.getDate()).padStart(2, '0')
  const month = String(d.getMonth() + 1).padStart(2, '0')
  const hours = String(d.getHours()).padStart(2, '0')
  const minutes = String(d.getMinutes()).padStart(2, '0')
  return `${day}/${month} ${hours}:${minutes}`
}
</script>

<template>
  <v-card
    variant="flat"
    class="pa-3 pa-sm-4"
    :style="{
      background: 'radial-gradient(ellipse at 0% 50%, rgba(100, 100, 110, 0.06) 0%, rgba(18, 18, 22, 0.8) 80%)',
      backdropFilter: 'blur(20px)',
      border: '1px solid ' + (live.status === 'active' ? 'rgba(239, 68, 68, 0.3)' : 'rgba(255,255,255,0.04)'),
      borderTop: '3px solid #b84a3a',
      borderRadius: '12px',
      boxShadow: live.status === 'active'
        ? '0 4px 40px rgba(239, 68, 68, 0.25), 0 0 0 1px rgba(239, 68, 68, 0.15)'
        : '0 2px 12px rgba(0,0,0,0.15)',
      opacity: live.status === 'active' ? 1 : 0.65,
    }"
  >
    <div class="d-flex flex-column flex-sm-row align-start align-sm-center justify-sm-space-between" style="gap: 0.5rem;">
      <div class="flex-grow-1" style="min-width: 0;">
        <div :class="live.status === 'active' ? 'text-white' : 'text-grey-lighten-1'" style="font-weight: 700; font-size: 1rem; display: flex; align-items: center; gap: 0.4rem;">
          <LiveBadge v-if="live.status === 'active'" />
          {{ live.title }}
          <span
            v-if="live.streamer_name"
            :class="live.status === 'active' ? 'text-primary' : 'text-grey'"
            style="font-weight: 400;"
          >
            por {{ live.streamer_name }}
          </span>
        </div>
        <div
          :class="live.status === 'active' ? 'text-grey-lighten-1' : 'text-grey-darken-1'"
          style="font-size: 0.7rem; margin-top: 0.25rem;"
        >
          {{ formatDateTime(live.scheduled_at) }}
        </div>
      </div>
      <div class="d-flex align-center" style="gap: 0.25rem; flex-shrink: 0;">
        <v-btn
          v-if="live.live_url"
          :href="live.live_url"
          target="_blank"
          size="x-small"
          icon="mdi-open-in-new"
          variant="text"
          color="grey-lighten-1"
          title="Abrir transmissão"
        ></v-btn>
        <v-btn
          color="primary"
          size="small"
          variant="flat"
          class="font-weight-bold"
          @click="emit('ask', live)"
        >
          <v-icon start size="x-small">mdi-plus</v-icon>
          Perguntar
        </v-btn>
        <v-chip
          v-if="live.status === 'active'"
          size="x-small"
          color="error"
          variant="flat"
        >
          Ao Vivo
        </v-chip>
      </div>
    </div>
  </v-card>
</template>
