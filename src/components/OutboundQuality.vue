<script setup lang="ts">
import { computed } from 'vue'
import { Zap } from './icons'
import { duration, fecRecoveryRate, fecRedundancyRate, hasFecActivity, hasFecStats, packetLossRate } from '../lib/metrics'
import type { Outbound } from '../lib/types'

const props = defineProps<{ outbound: Outbound; probing?: boolean; disabled?: boolean }>()
defineEmits<{ probe: [] }>()

const sq = computed(() => props.outbound.quality.sq_conn_stats)
const fecLocal = computed(() => hasFecStats(sq.value?.fec_local) ? sq.value!.fec_local : null)
const fecRemote = computed(() => hasFecStats(sq.value?.fec_remote) ? sq.value!.fec_remote : null)
const fecAvailable = computed(() => !!(fecLocal.value || fecRemote.value))
const fecActive = computed(() => hasFecActivity(fecLocal.value) || hasFecActivity(fecRemote.value))
</script>

<template>
  <dl class="detail-list">
    <dt>Last probe</dt>
    <dd>{{ outbound.quality.probe?.status || 'Not tested' }}</dd>
    <dt>Probe latency</dt>
    <dd>{{ outbound.quality.probe?.latency_ms != null ? `${outbound.quality.probe.latency_ms} ms` : '—' }}</dd>
    <dt>Measured at</dt>
    <dd>{{ outbound.quality.probe ? new Date(outbound.quality.probe.measured_at).toLocaleString() : '—' }}</dd>
    <dt>Probe URL</dt>
    <dd>{{ outbound.quality.probe?.url || '—' }}</dd>
    <dt v-if="outbound.quality.probe?.error">Probe error</dt>
    <dd v-if="outbound.quality.probe?.error">{{ outbound.quality.probe.error.message }}</dd>
  </dl>
  <template v-if="sq">
    <h3 class="quality-heading">QUIC transport</h3>
    <dl class="detail-list">
      <dt title="Lifetime of the SQ connection, measured from its creation">Duration</dt>
      <dd>{{ duration(sq.duration_ms ?? null) }}</dd>
      <dt>Sample age</dt>
      <dd>{{ duration(sq.sample_age_ms) }}</dd>
      <template v-for="direction in ['uplink', 'downlink'] as const" :key="direction">
        <dt>{{ direction }} RTT</dt>
        <dd>{{ sq[direction].rtt.toFixed(1) }} ms</dd>
        <dt>{{ direction }} packet loss</dt>
        <dd>{{ packetLossRate(sq[direction].lost_packets, sq[direction].sent_packets) }} <span class="muted">({{ sq[direction].lost_packets }} / {{ sq[direction].sent_packets }} sent)</span></dd>
        <dt>{{ direction }} MTU</dt>
        <dd>{{ sq[direction].current_mtu }} B</dd>
      </template>
    </dl>
    <template v-if="fecAvailable">
      <h3 class="quality-heading">FEC</h3>
      <dl class="detail-list fec-list">
        <template v-if="fecLocal">
          <dt title="Client transmit repair share: tx_repair / (tx_source + tx_repair)">Uplink redundancy</dt>
          <dd>
            <span>{{ fecRedundancyRate(fecLocal) }}</span>
            <span class="detail-sub muted">{{ fecLocal.tx_repair_symbols.toLocaleString() }} repair · {{ fecLocal.tx_source_symbols.toLocaleString() }} source</span>
          </dd>
        </template>
        <template v-if="fecRemote">
          <dt title="Peer receive recovery share: rx_recovered / (rx_source + rx_recovered)">Uplink recovery</dt>
          <dd>
            <span>{{ fecRecoveryRate(fecRemote) }}</span>
            <span class="detail-sub muted">{{ fecRemote.rx_recovered_symbols.toLocaleString() }} recovered · {{ fecRemote.rx_source_symbols.toLocaleString() }} source · {{ fecRemote.rx_repair_symbols.toLocaleString() }} repair</span>
          </dd>
          <dt title="Peer transmit repair share: tx_repair / (tx_source + tx_repair)">Downlink redundancy</dt>
          <dd>
            <span>{{ fecRedundancyRate(fecRemote) }}</span>
            <span class="detail-sub muted">{{ fecRemote.tx_repair_symbols.toLocaleString() }} repair · {{ fecRemote.tx_source_symbols.toLocaleString() }} source</span>
          </dd>
        </template>
        <template v-if="fecLocal">
          <dt title="Client receive recovery share: rx_recovered / (rx_source + rx_recovered)">Downlink recovery</dt>
          <dd>
            <span>{{ fecRecoveryRate(fecLocal) }}</span>
            <span class="detail-sub muted">{{ fecLocal.rx_recovered_symbols.toLocaleString() }} recovered · {{ fecLocal.rx_source_symbols.toLocaleString() }} source · {{ fecLocal.rx_repair_symbols.toLocaleString() }} repair</span>
          </dd>
        </template>
      </dl>
      <p v-if="!fecActive" class="fec-note">All FEC counters are zero when FEC is disabled or idle.</p>
    </template>
  </template>
  <p v-else class="panel-note">No cached QUIC transport sample is available for this outbound.</p>
  <div class="dialog-actions">
    <button class="button primary" :disabled="probing || disabled" @click="$emit('probe')">
      <Zap :size="15"/>Test latency
    </button>
  </div>
</template>

<style scoped>
.fec-list dd {
  font-variant-numeric: tabular-nums;
}
.detail-sub {
  display: block;
  font-size: 10px;
  margin-top: 2px;
  font-variant-numeric: tabular-nums;
}
.fec-note {
  padding: 8px 23px 4px;
  font-size: 10px;
  color: var(--muted);
  line-height: 1.5;
}
@media (max-width: 740px) {
  .detail-sub {
    font-size: 9px;
  }
}
</style>
