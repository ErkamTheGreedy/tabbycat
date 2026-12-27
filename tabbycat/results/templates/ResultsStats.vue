<script setup>
import SvgIcon from '../../templates/components/SvgIcon.vue'
import { computed } from 'vue'
import { useDjangoI18n } from '../../templates/composables/useDjangoI18n.js'

const props = defineProps({ checks: Object, statuses: Object })

const { gettext } = useDjangoI18n()

const widthForType = (value, type) => {
  const sumValues = obj => (Object.values(obj).reduce((a, b) => a + b) || 1)
  return `${value / sumValues(type) * 100}%`
}

const checksWidths = computed(() => {
  return {
    checked: widthForType(props.checks.checked, props.checks),
    missing: widthForType(props.checks.missing, props.checks),
  }
})

const statusWidths = computed(() => {
  return {
    none: widthForType(props.statuses.none, props.statuses),
    postponed: widthForType(props.statuses.postponed, props.statuses),
    draft: widthForType(props.statuses.draft, props.statuses),
    confirmed: widthForType(props.statuses.confirmed, props.statuses),
  }
})
const checksTotal = computed(() => props.checks.checked + props.checks.missing)
const statusesTotal = computed(() =>
  props.statuses.none + props.statuses.postponed + props.statuses.draft + props.statuses.confirmed,
)
</script>

<template>
  <div class="row g-3 mb-3">
    <div class="col-md-6">
      <div class="card tc-hud-card h-100">
        <div class="card-body p-3 d-flex flex-column justify-content-between">
          <div class="d-flex align-items-center justify-content-between gap-2 mb-2">
            <h6 class="tc-hud-section-title mb-0">
              {{ gettext('Ballot Check-Ins') }}
            </h6>
            <span class="tc-pixel-badge tc-pixel-badge-teal">
              <span class="tc-mono">{{ checks.checked }}/{{ checksTotal }}</span>
            </span>
          </div>

          <div class="progress tc-stats-progress mb-2">
            <div
              class="progress-bar bg-success"
              role="progressbar"
              :style="{ width: checksWidths.checked }"
              data-bs-toggle="tooltip"
              :title="checks.checked + ' ' + gettext('Checked-In')"
            >
              <span class="d-inline-flex align-items-center gap-1 tc-mono">
                <svg-icon name="check" />{{ checks.checked }}
              </span>
            </div>
            <div
              class="progress-bar bg-secondary"
              role="progressbar"
              :style="{ width: checksWidths.missing }"
              data-bs-toggle="tooltip"
              :title="checks.missing + ' ' + gettext('Not Checked-In')"
            >
              <span class="d-inline-flex align-items-center gap-1 tc-mono">
                <svg-icon name="circle" />{{ checks.missing }}
              </span>
            </div>
          </div>

          <div class="d-flex flex-wrap gap-3 small text-muted">
            <span class="d-inline-flex align-items-center gap-1">
              <span class="tc-stat-dot bg-success" />
              {{ gettext('Checked-In') }}: <strong class="tc-mono text-body">{{ checks.checked }}</strong>
            </span>
            <span class="d-inline-flex align-items-center gap-1">
              <span class="tc-stat-dot bg-secondary" />
              {{ gettext('Not Checked-In') }}: <strong class="tc-mono text-body">{{ checks.missing }}</strong>
            </span>
          </div>
        </div>
      </div>
    </div>

    <div class="col-md-6">
      <div class="card tc-hud-card h-100">
        <div class="card-body p-3 d-flex flex-column justify-content-between">
          <div class="d-flex align-items-center justify-content-between gap-2 mb-2">
            <h6 class="tc-hud-section-title mb-0">
              {{ gettext('Ballot Statuses') }}
            </h6>
            <span class="tc-pixel-badge tc-pixel-badge-emerald">
              <span class="tc-mono">{{ statuses.confirmed }}/{{ statusesTotal }}</span>
            </span>
          </div>

          <div class="progress tc-stats-progress mb-2">
            <div
              class="progress-bar bg-danger"
              role="progressbar"
              :style="{ width: statusWidths.none }"
              data-bs-toggle="tooltip"
              :title="statuses.none + ' ' + gettext('Unknown')"
            >
              <span class="d-inline-flex align-items-center gap-1 tc-mono">
                <svg-icon name="x" />{{ statuses.none }}
              </span>
            </div>
            <div
              class="progress-bar bg-warning"
              role="progressbar"
              :style="{ width: statusWidths.postponed }"
              data-bs-toggle="tooltip"
              :title="statuses.postponed + ' ' + gettext('Postponed')"
            >
              <span class="d-inline-flex align-items-center gap-1 tc-mono">
                <svg-icon name="pause" />{{ statuses.postponed }}
              </span>
            </div>
            <div
              class="progress-bar bg-info"
              role="progressbar"
              :style="{ width: statusWidths.draft }"
              data-bs-toggle="tooltip"
              :title="statuses.draft + ' ' + gettext('Unconfirmed')"
            >
              <span class="d-inline-flex align-items-center gap-1 tc-mono">
                <svg-icon name="circle" />{{ statuses.draft }}
              </span>
            </div>
            <div
              class="progress-bar bg-success"
              role="progressbar"
              :style="{ width: statusWidths.confirmed }"
              data-bs-toggle="tooltip"
              :title="statuses.confirmed + ' ' + gettext('Confirmed')"
            >
              <span class="d-inline-flex align-items-center gap-1 tc-mono">
                <svg-icon name="check" />{{ statuses.confirmed }}
              </span>
            </div>
          </div>

          <div class="d-flex flex-wrap gap-3 small text-muted">
            <span class="d-inline-flex align-items-center gap-1">
              <span class="tc-stat-dot bg-danger" />
              {{ gettext('Unknown') }}: <strong class="tc-mono text-body">{{ statuses.none }}</strong>
            </span>
            <span class="d-inline-flex align-items-center gap-1">
              <span class="tc-stat-dot bg-warning" />
              {{ gettext('Postponed') }}: <strong class="tc-mono text-body">{{ statuses.postponed }}</strong>
            </span>
            <span class="d-inline-flex align-items-center gap-1">
              <span class="tc-stat-dot bg-info" />
              {{ gettext('Unconfirmed') }}: <strong class="tc-mono text-body">{{ statuses.draft }}</strong>
            </span>
            <span class="d-inline-flex align-items-center gap-1">
              <span class="tc-stat-dot bg-success" />
              {{ gettext('Confirmed') }}: <strong class="tc-mono text-body">{{ statuses.confirmed }}</strong>
            </span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.tc-stats-progress {
  height: 1.5rem;
}

.tc-stat-dot {
  width: 0.5rem;
  height: 0.5rem;
  border-radius: 1px;
  display: inline-block;
}
</style>
