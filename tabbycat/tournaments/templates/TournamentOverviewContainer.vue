<script setup>
import _ from 'lodash'

import { computed, defineAsyncComponent, ref, toRef } from 'vue'
import UpdatesList from '../../templates/graphs/UpdatesList.vue'
import { useWebSocket } from '../../templates/composables/useWebSocket.js'
import { useDjangoI18n } from '../../templates/composables/useDjangoI18n.js'

const BallotsGraph = defineAsyncComponent(() => import('../../templates/graphs/BallotsGraph.vue'))

const props = defineProps({
  tournamentSlug: String,
  totalDebates: Number,
  roundName: { type: String, default: '' },
  roundStatus: { type: String, default: '' },
  initialActions: Array,
  initialBallots: Array,
  initialGraphData: Array,
  permissions: Object,
})

const { gettext } = useDjangoI18n()

const actionLogs = ref(props.initialActions)
const ballotResults = ref(props.initialBallots)
const ballotStatuses = ref(props.initialGraphData)

const tournamentSlugForWSPath = toRef(props, 'tournamentSlug')

const sockets = computed(() => {
  const s = []
  if (props.permissions.actionlog) {
    s.push('action_logs')
  }
  if (props.permissions.graph) {
    s.push('ballot_statuses')
  }
  if (props.permissions.results) {
    s.push('ballot_results')
  }
  return s
})

const latestBallotsByDebate = computed(() => {
  const byDebate = new Map()
  const items = Array.isArray(ballotStatuses.value) ? ballotStatuses.value : []

  items.forEach((item) => {
    const ballot = item && item.ballot ? item.ballot : item
    if (!ballot || ballot.discarded === true || ballot.debate_id == null) {
      return
    }
    const ts = ballot.confirmed_timestamp || ballot.created_timestamp || ''
    const existing = byDebate.get(ballot.debate_id)
    if (!existing || ts >= existing.ts) {
      byDebate.set(ballot.debate_id, {
        ts,
        confirmed: ballot.confirmed_timestamp !== null && ballot.confirmed_timestamp !== undefined,
        created: ballot.created_timestamp !== null && ballot.created_timestamp !== undefined,
      })
    }
  })

  return Array.from(byDebate.values())
})

const confirmedCount = computed(() => {
  return latestBallotsByDebate.value.filter(b => b.confirmed).length
})

const draftCount = computed(() => {
  return latestBallotsByDebate.value.filter(b => !b.confirmed && b.created).length
})

const pendingCount = computed(() => {
  return Math.max(0, (props.totalDebates || 0) - confirmedCount.value - draftCount.value)
})

const confirmedPct = computed(() => {
  if (!props.totalDebates) return 0
  return Math.min(100, Math.round((confirmedCount.value / props.totalDebates) * 100))
})

const draftPct = computed(() => {
  if (!props.totalDebates) return 0
  return Math.min(100 - confirmedPct.value, Math.round((draftCount.value / props.totalDebates) * 100))
})

const pendingPct = computed(() => {
  if (!props.totalDebates) return 0
  return Math.max(0, 100 - confirmedPct.value - draftPct.value)
})

const recentActivityCount = computed(() => {
  return Array.isArray(actionLogs.value) ? actionLogs.value.length : 0
})

const confirmedResultsCount = computed(() => {
  return Array.isArray(ballotResults.value) ? ballotResults.value.length : 0
})

const roundStatusBadgeClass = computed(() => {
  const status = (props.roundStatus || '').toLowerCase()
  if (status.includes('release')) return 'tc-pixel-badge-emerald'
  if (status.includes('draft')) return 'tc-pixel-badge-amber'
  return 'tc-pixel-badge-teal'
})

const handleSocketReceive = (socketLabel, payload) => {
  const data = payload.data
  if (socketLabel === 'ballot_statuses') {
    ballotStatuses.value.push(data)
    return
  }
  const target = (socketLabel === 'ballot_results') ? ballotResults : actionLogs
  if (socketLabel === 'ballot_results') {
    if (data.confirmed === false || data.result_status !== 'C') {
      return
    }
  }
  const duplicateIndex = _.findIndex(target.value, i => i.id === data.id)
  if (duplicateIndex !== -1) {
    target.value[duplicateIndex] = data
  } else {
    target.value.unshift(data)
    if (target.value.length >= 15) {
      target.value.pop()
    }
  }
}

useWebSocket({
  sockets: sockets.value,
  tournamentSlugForWSPath,
  handleSocketReceive,
})
</script>

<template>
  <div class="hud-overview">
    <section
      class="tc-cmd-grid hud-kpi-grid mb-3"
      :aria-label="gettext('Tournament telemetry summary')"
    >
      <div class="tc-hud-card card hud-kpi-tile hud-kpi-emerald">
        <div class="card-body py-3">
          <div class="d-flex align-items-center justify-content-between gap-2 mb-1">
            <span class="hud-kpi-label text-muted">{{ gettext('Ballots Confirmed') }}</span>
            <span class="tc-pixel-badge tc-pixel-badge-emerald tc-pixel-font">{{ confirmedPct }}%</span>
          </div>
          <div class="hud-kpi-value tc-mono">
            {{ confirmedCount }}<span class="hud-kpi-sub text-muted"> / {{ totalDebates || 0 }}</span>
          </div>
        </div>
      </div>

      <div class="tc-hud-card card hud-kpi-tile hud-kpi-amber">
        <div class="card-body py-3">
          <div class="d-flex align-items-center justify-content-between gap-2 mb-1">
            <span class="hud-kpi-label text-muted">{{ gettext('Pending Ballots') }}</span>
            <span class="tc-pixel-badge tc-pixel-badge-amber tc-pixel-font">{{ draftCount }} {{ gettext('DRAFT') }}</span>
          </div>
          <div class="hud-kpi-value tc-mono">
            {{ pendingCount }}
          </div>
        </div>
      </div>

      <div class="tc-hud-card card hud-kpi-tile hud-kpi-teal">
        <div class="card-body py-3">
          <div class="d-flex align-items-center justify-content-between gap-2 mb-1">
            <span class="hud-kpi-label text-muted">{{ gettext('Recent Activity') }}</span>
            <span class="tc-pixel-badge tc-pixel-badge-teal tc-pixel-font">{{ gettext('LOG') }}</span>
          </div>
          <div class="hud-kpi-value tc-mono">
            {{ recentActivityCount }}
            <span class="hud-kpi-sub text-muted">· {{ confirmedResultsCount }} {{ gettext('results') }}</span>
          </div>
        </div>
      </div>

      <div class="tc-hud-card card hud-kpi-tile hud-kpi-forest">
        <div class="card-body py-3">
          <div class="d-flex align-items-center justify-content-between gap-2 mb-1">
            <span class="hud-kpi-label text-muted">{{ gettext('Current Round') }}</span>
            <span
              class="tc-pixel-badge tc-pixel-font d-inline-flex align-items-center gap-1"
              :class="roundStatusBadgeClass"
            >
              <span
                class="tc-live-dot"
                aria-hidden="true"
              />
              {{ roundStatus || gettext('ACTIVE') }}
            </span>
          </div>
          <div class="hud-kpi-round fw-semibold text-truncate">
            {{ roundName || tournamentSlug }}
          </div>
        </div>
      </div>
    </section>

    <div
      v-if="totalDebates > 0"
      class="row"
    >
      <div class="col">
        <div class="tc-hud-card card mb-3">
          <div class="card-header d-flex flex-wrap align-items-center justify-content-between gap-2">
            <h5 class="tc-hud-section-title mb-0 d-flex align-items-center gap-2">
              <span
                class="tc-live-dot"
                aria-hidden="true"
              />
              {{ gettext('Ballots Status') }}
            </h5>
            <div class="d-flex flex-wrap align-items-center gap-3 small tc-mono">
              <span class="d-inline-flex align-items-center gap-1">
                <span class="hud-legend-swatch hud-swatch-confirmed" />
                {{ gettext('Confirmed') }} ({{ confirmedCount }})
              </span>
              <span class="d-inline-flex align-items-center gap-1">
                <span class="hud-legend-swatch hud-swatch-draft" />
                {{ gettext('Draft') }} ({{ draftCount }})
              </span>
              <span class="d-inline-flex align-items-center gap-1">
                <span class="hud-legend-swatch hud-swatch-pending" />
                {{ gettext('Pending') }} ({{ pendingCount }})
              </span>
            </div>
          </div>

          <div class="card-body pb-2 pt-3">
            <div
              class="hud-progress-track"
              role="progressbar"
              :aria-valuenow="confirmedPct"
              aria-valuemin="0"
              aria-valuemax="100"
            >
              <div
                class="hud-progress-segment hud-swatch-confirmed"
                :style="{ width: `${confirmedPct}%` }"
              />
              <div
                class="hud-progress-segment hud-swatch-draft"
                :style="{ width: `${draftPct}%` }"
              />
              <div
                class="hud-progress-segment hud-swatch-pending"
                :style="{ width: `${pendingPct}%` }"
              />
            </div>
          </div>

          <ul class="list-group list-group-flush">
            <li
              v-if="permissions.graph"
              class="list-group-item text-secondary px-2 hud-ballots-graph"
            >
              <ballots-graph
                :graph-data="ballotStatuses"
                :total-debates="totalDebates"
              />
            </li>
            <li
              v-else
              class="list-group-item text-secondary text-center"
            >
              {{ gettext('No Results Yet') }}
            </li>
          </ul>
        </div>
      </div>
    </div>

    <div class="row g-3">
      <div class="col-lg-6">
        <div class="tc-hud-card card h-100">
          <div class="card-header d-flex align-items-center justify-content-between gap-2">
            <h5 class="tc-hud-section-title mb-0">
              {{ gettext('Latest Actions') }}
            </h5>
            <span class="tc-pixel-badge tc-pixel-badge-teal tc-pixel-font">{{ recentActivityCount }}</span>
          </div>
          <ul
            v-if="permissions.actionlog && actionLogs.length"
            class="list-group list-group-flush hud-feed-list"
          >
            <updates-list
              v-for="action in actionLogs"
              :key="action.id"
              :item="action"
            />
          </ul>
          <ul
            v-else
            class="list-group list-group-flush"
          >
            <li class="list-group-item text-secondary">
              {{ gettext('No Actions Yet') }}
            </li>
          </ul>
        </div>
      </div>

      <div class="col-lg-6">
        <div class="tc-hud-card card h-100">
          <div class="card-header d-flex align-items-center justify-content-between gap-2">
            <h5 class="tc-hud-section-title mb-0">
              {{ gettext('Latest Results') }}
            </h5>
            <span class="tc-pixel-badge tc-pixel-badge-emerald tc-pixel-font">{{ confirmedResultsCount }}</span>
          </div>
          <ul
            v-if="permissions.results && ballotResults.length"
            class="list-group list-group-flush hud-feed-list"
          >
            <updates-list
              v-for="ballot in ballotResults"
              :key="ballot.id"
              :item="ballot"
            />
          </ul>
          <ul
            v-else
            class="list-group list-group-flush"
          >
            <li class="list-group-item text-secondary">
              {{ gettext('No Confirmed Results Yet') }}
            </li>
          </ul>
        </div>
      </div>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.hud-kpi-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
  gap: 0.9rem;
}

.hud-kpi-tile {
  border-top: 3px solid #124734;
}

.hud-kpi-emerald {
  border-top-color: #00ae42;
}

.hud-kpi-amber {
  border-top-color: #f5b335;
}

.hud-kpi-teal {
  border-top-color: #02adb3;
}

.hud-kpi-forest {
  border-top-color: #124734;
}

.hud-kpi-label {
  font-size: 0.78rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.04em;
}

.hud-kpi-value {
  font-size: 1.55rem;
  font-weight: 700;
  line-height: 1.2;
  font-variant-numeric: tabular-nums;
}

.hud-kpi-sub {
  font-size: 0.85rem;
  font-weight: 500;
}

.hud-kpi-round {
  font-size: 1.15rem;
  line-height: 1.5;
}

.hud-progress-track {
  display: flex;
  width: 100%;
  height: 10px;
  overflow: hidden;
  border-radius: 2px;
  background: var(--bs-tertiary-bg);
}

.hud-progress-segment {
  height: 100%;
  transition: width 220ms ease;
}

.hud-swatch-confirmed {
  background: #00ae42;
}

.hud-swatch-draft {
  background: #02adb3;
}

.hud-swatch-pending {
  background: #f5b335;
}

.hud-legend-swatch {
  display: inline-block;
  width: 10px;
  height: 10px;
  border-radius: 1px;
}

.hud-ballots-graph :deep(.layer:nth-child(1) .area) {
  fill: #f5b335 !important;
  fill-opacity: 0.78;
}

.hud-ballots-graph :deep(.layer:nth-child(2) .area) {
  fill: #02adb3 !important;
  fill-opacity: 0.9;
}

.hud-ballots-graph :deep(.layer:nth-child(3) .area) {
  fill: #00ae42 !important;
  fill-opacity: 0.95;
}

.hud-ballots-graph :deep(.axis text) {
  fill: var(--bs-secondary-color);
  font-family: var(--tc-font-mono, monospace);
  font-size: 11px;
}

.hud-ballots-graph :deep(.axis path),
.hud-ballots-graph :deep(.axis line) {
  stroke: var(--bs-border-color);
}

.hud-feed-list :deep(.list-group-item) {
  gap: 0.75rem;
  color: var(--bs-body-color) !important;
  font-size: 0.9rem;
}

.hud-feed-list :deep(.badge:last-child) {
  flex-shrink: 0;
  color: var(--bs-secondary-color) !important;
  background: var(--bs-tertiary-bg) !important;
  font-family: var(--tc-font-mono, monospace);
  font-variant-numeric: tabular-nums;
  font-weight: 500;
}
</style>
