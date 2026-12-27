<script setup>
import SvgIcon from '../components/SvgIcon.vue'
import _ from 'lodash'
import { computed, ref } from 'vue'
import AutoSaveCounter from '../../templates/allocations/AutoSaveCounter.vue'
import TablesContainer from './TablesContainer.vue'
import { useAjax } from '../composables/useAjax.js'
import { useCheckboxAutosave } from '../composables/useCheckboxAutosave.js'
import { useCookie } from '../composables/useCookie.js'
import { useDjangoI18n } from '../composables/useDjangoI18n.js'

const props = defineProps({
  tablesData: Array,
  categories: Array,
  urls: Object,
  navigation: Array,
  roundInfo: Object,
  translations: Object,
  hideAutoSave: Boolean,
})

const { gettext } = useDjangoI18n()
const { getCookie } = useCookie()

const lastSaved = ref(null)
const onSaveSuccess = (time) => {
  lastSaved.value = time
}

const { ajaxSave } = useAjax(onSaveSuccess)
const queueSave = useCheckboxAutosave(ajaxSave)

const tablesData = ref(props.tablesData)

const checked = computed(() => {
  const checked = {}
  _.forEach(props.categories, (category) => {
    checked[category.id] = {}
  })
  _.forEach(tablesData.value[0].data, (row) => {
    _.forEach(row, (column) => {
      if (!_.isUndefined(column.type)) {
        const breakData = { type: column.type, checked: column.checked }
        checked[column.type][column.id] = breakData
      }
    })
  })
  return checked
})

const csrftoken = computed(() => getCookie('csrftoken'))

const saveChecks = (type) => {
  const payload = checked.value[type]
  const message = `Checks for ${payload?.id} as ${payload?.checked}`
  queueSave(type, props.urls.save, payload, message)
}

const toggleChecked = (cd) => {
  saveChecks(cd.type)
}

const copyFromPrevious = () => {
  _.forEach(tablesData.value[0].data, (row) => {
    row[0].checked = row[0].prev
    row[0].sort = row[0].prev
  })
  saveChecks(0)
}

const setFromCheckIns = (set, unset) => {
  _.forEach(tablesData.value[0].data, (row) => {
    if (set && row[0].checked_in) {
      row[0].checked = true
      row[0].sort = true
    } else if (unset && !row[0].checked_in) {
      row[0].checked = false
      row[0].sort = false
    }
  })
  saveChecks(0)
}

const massSelect = (state, type) => {
  _.forEach(tablesData.value[0].data, (row) => {
    _.forEach(row, (column) => {
      if (column.type === type) {
        column.checked = state
        column.sort = state
      }
    })
  })
  if (!props.hideAutoSave) {
    saveChecks(type)
  }
}

const summaryCounts = computed(() => {
  const data = tablesData.value?.[0]?.data ?? []
  let total = 0
  let selected = 0
  let checkedIn = 0
  let hasCheckInData = false
  _.forEach(data, (row) => {
    const firstCell = row?.[0]
    if (firstCell && !_.isUndefined(firstCell.checked_in)) {
      hasCheckInData = true
      if (firstCell.checked_in) {
        checkedIn += 1
      }
    }
    _.forEach(row, (column) => {
      if (column && !_.isUndefined(column.type)) {
        total += 1
        if (column.checked) {
          selected += 1
        }
      }
    })
  })
  return { total, selected, checkedIn, hasCheckInData }
})

</script>

<template>
  <div>
    <div class="tc-toolbar-dock tc-hud-card mb-3 d-print-none">
      <!-- Zone 1: Navigation, live summary pills, and autosave status -->
      <div class="tc-dock-top d-flex flex-wrap align-items-center justify-content-between gap-2 pb-2 mb-2">
        <div class="d-flex flex-wrap align-items-center gap-2">
          <div
            v-if="navigation && navigation.length"
            class="btn-group btn-group-sm"
          >
            <a
              v-for="item in navigation"
              :key="item.title"
              :href="item.url"
              class="btn btn-outline-primary d-inline-flex align-items-center gap-1"
            >
              <svg-icon
                v-if="item.back"
                name="chevron-left"
              />{{ item.title }}
            </a>
          </div>

          <div
            class="d-flex flex-wrap align-items-center gap-2"
            role="status"
            aria-live="polite"
          >
            <span class="tc-pixel-badge tc-pixel-badge-emerald">
              <span>{{ gettext('Selected') }}</span>
              <span class="tc-mono">{{ summaryCounts.selected }}/{{ summaryCounts.total }}</span>
            </span>
            <span
              v-if="summaryCounts.hasCheckInData"
              class="tc-pixel-badge tc-pixel-badge-teal"
            >
              <span>{{ gettext('Checked in') }}</span>
              <span class="tc-mono">{{ summaryCounts.checkedIn }}</span>
            </span>
          </div>
        </div>

        <auto-save-counter
          v-if="!hideAutoSave"
          :css="'btn-sm'"
          :last-saved="lastSaved"
        />
      </div>

      <!-- Zone 2: Segmented action clusters -->
      <div class="tc-dock-actions d-flex flex-wrap align-items-end gap-3 w-100">
        <div class="tc-toolbar-group tc-cluster">
          <div class="tc-hud-section-title mb-0">
            {{ gettext('Category Selection') }}
          </div>
          <div class="d-flex flex-wrap align-items-center gap-2">
            <div
              v-for="(bc, index) in categories"
              :key="index"
              class="btn-group btn-group-sm"
              role="group"
              :aria-label="bc.name || gettext('Category Selection')"
            >
              <span
                v-if="categories.length > 1"
                class="btn btn-outline-secondary pe-none"
              >
                {{ bc.name }}
              </span>
              <button
                class="btn btn-primary d-inline-flex align-items-center gap-1"
                type="button"
                @click="massSelect(true, bc.id)"
              >
                <svg-icon name="circle-check-big" /> {{ gettext('All') }}
              </button>
              <button
                class="btn btn-outline-primary d-inline-flex align-items-center gap-1"
                type="button"
                @click="massSelect(false, bc.id)"
              >
                <svg-icon name="circle-x" /> {{ gettext('None') }}
              </button>
            </div>
          </div>
        </div>

        <template v-if="roundInfo">
          <div class="tc-dock-divider d-none d-lg-block" />

          <!-- Extensions just for availabilities -->
          <div class="tc-toolbar-group tc-cluster flex-grow-1">
            <div class="tc-hud-section-title mb-0">
              {{ gettext('Round Sync & Check-In Actions') }}
            </div>
            <div class="d-flex flex-wrap align-items-center gap-2">
              <form
                v-if="roundInfo.break === 'True' && roundInfo.model === 'participants.Adjudicator'"
                :action="urls.breakingAdjs"
                method="post"
              >
                <input
                  type="hidden"
                  name="csrfmiddlewaretoken"
                  :value="csrftoken"
                >
                <button
                  class="btn btn-sm btn-primary d-inline-flex align-items-center gap-1"
                  type="submit"
                >
                  <svg-icon name="star" /> {{ gettext("Set Breaking") }}
                </button>
              </form>
              <div class="btn-group btn-group-sm flex-wrap">
                <button
                  v-if="roundInfo.prev"
                  class="btn btn-outline-primary d-inline-flex align-items-center gap-1"
                  type="button"
                  data-bs-toggle="tooltip"
                  :title="gettext(`Set all the availabilities to exactly match
                                     what they were in the previous round.`)"
                  @click="copyFromPrevious"
                >
                  <svg-icon name="repeat" /> {{ gettext("Match") }} {{ roundInfo.prev }}
                </button>
                <button
                  class="btn btn-outline-primary d-inline-flex align-items-center gap-1"
                  type="button"
                  data-bs-toggle="tooltip"
                  :title="gettext('Set all availabilities to exactly match check-ins.')"
                  @click="setFromCheckIns(true, true)"
                >
                  <svg-icon name="repeat" /> {{ gettext("Match Check-Ins") }}
                </button>
                <button
                  class="btn btn-outline-primary d-inline-flex align-items-center gap-1"
                  type="button"
                  data-bs-toggle="tooltip"
                  :title="gettext(`Set people who are checked in as available
                                     (leave people not checked in unchanged)`)"
                  @click="setFromCheckIns(true, false)"
                >
                  <svg-icon name="corner-up-right" /> {{ gettext(" Set Checked-In as Available") }}
                </button>
                <button
                  class="btn btn-outline-primary d-inline-flex align-items-center gap-1"
                  type="button"
                  data-bs-toggle="tooltip"
                  :title="gettext(`Set people who are not checked in as unavailable
                                     (leave people who are checked in unchanged)`)"
                  @click="setFromCheckIns(false, true)"
                >
                  <svg-icon name="corner-down-left" /> {{ gettext(" Set Not Checked-In as Unavailable") }}
                </button>
              </div>
            </div>
          </div>
        </template>
      </div>
    </div>

    <slot name="summary" />
    <div class="row">
      <div class="col">
        <tables-container
          :tables-data="tablesData"
          @toggle-checked="toggleChecked"
        />
      </div>
    </div>
  </div>
</template>

<style scoped>
.tc-toolbar-dock {
  flex-direction: column;
  align-items: stretch;
  gap: 0.65rem;
}

.tc-dock-top {
  border-bottom: 1px solid var(--bs-border-color, #d5e5dc);
}

.tc-cluster {
  flex-direction: column;
  align-items: flex-start;
  gap: 0.35rem;
}

.tc-dock-divider {
  width: 1px;
  align-self: stretch;
  min-height: 2.5rem;
  background-color: var(--bs-border-color, #d5e5dc);
}
</style>
