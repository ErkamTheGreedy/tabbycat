<script setup>
import SvgIcon from '../components/SvgIcon.vue'
import SmartTable from './SmartTable.vue'
import SearchInput from '../components/SearchInput.vue'
import { computed, onUnmounted, ref } from 'vue'
import AutoSaveCounter from '../allocations/AutoSaveCounter.vue'
import { useDjangoI18n } from '../composables/useDjangoI18n.js'

const props = defineProps({
  tablesData: Array, // Passed down from main.js
  orientation: String, // Passed down from template
})

const emit = defineEmits(['toggle-checked'])

const { gettext } = useDjangoI18n()
const filterKey = ref('')
const lastSaved = ref(null)

const tableRefs = ref({})
const copiedTableIndex = ref(null)
let copyTimeout
onUnmounted(() => {
  clearTimeout(copyTimeout)
})

const hasAjaxSelectCells = computed(() => props.tablesData.some(table =>
  table.data.some(row => row.some(cell => cell.component === 'ajax-select-cell')),
))

const setTableRef = (i) => (el) => {
  if (el) {
    tableRefs.value[i] = el
  } else {
    delete tableRefs.value[i]
  }
}

const tableClass = computed(() => {
  if (props.tablesData.length === 1) {
    return 'col-md-12'
  }
  if (props.orientation === 'rows') {
    return 'col-md-12'
  }
  if (props.orientation === 'columns') {
    return 'col-md-6'
  }
  return 'col-md-12'
})

const getTableId = (i) => `tableContainer-${i}`

const copyTableTrigger = async (i) => {
  const child = tableRefs.value[i]
  if (!child) return
  await child.copyTableData()
  if (tableRefs.value[i] !== child) return
  clearTimeout(copyTimeout)
  copiedTableIndex.value = i
  copyTimeout = setTimeout(() => {
    copiedTableIndex.value = null
  }, 1500)
}
</script>

<template>
  <div class="row">
    <div class="col-12 mb-3 d-print-none">
      <div class="d-flex align-items-center gap-2">
        <div class="tc-search-wrapper flex-grow-1 position-relative">
          <search-input
            id="table-search"
            v-model="filterKey"
            :label="gettext('Find in Table')"
            :placeholder="gettext('Find in Table')"
          />
          <kbd
            v-if="!filterKey"
            class="tc-search-kbd tc-pixel-font tc-mono d-none d-md-inline-flex align-items-center justify-content-center"
            aria-hidden="true"
          >/</kbd>
        </div>
        <auto-save-counter
          v-if="hasAjaxSelectCells"
          :last-saved="lastSaved"
        />
      </div>
    </div>

    <div
      v-for="(table, i) in tablesData"
      :key="i"
      class="col mb-3"
      :class="tableClass"
    >
      <div
        :id="getTableId(i)"
        class="card tc-hud-card table-container ps-1 ps-sm-0"
      >
        <div class="card-body ps-3 pe-0 pe-sm-3 pt-2 pb-0">
          <div class="d-flex justify-content-between align-items-center gap-2 mb-2">
            <h4
              v-if="table.title"
              class="card-title tc-hud-section-title my-0"
            >
              {{ table.title }}
              <small
                v-if="table.subtitle"
                class="text-muted d-md-inline d-none"
              >
                {{ table.subtitle }}
              </small>
            </h4>
            <div
              class="d-flex align-items-center gap-2 ms-auto me-3 me-sm-0 d-print-none"
            >
              <span
                class="small text-success tc-mono"
                role="status"
              >{{ copiedTableIndex === i ? gettext('Copied!') : '' }}</span>
              <button
                class="btn btn-outline-secondary btn-sm d-inline-flex align-items-center justify-content-center gap-1 tc-csv-btn"
                type="button"
                data-bs-toggle="tooltip"
                data-bs-trigger="hover focus"
                :title="gettext('Copy table data to clipboard in a CSV format')"
                :aria-label="gettext('Copy table data to clipboard')"
                @click="copyTableTrigger(i)"
              >
                <svg-icon name="clipboard" />
                <span class="tc-pixel-font tc-csv-label d-none d-sm-inline">CSV</span>
              </button>
            </div>
          </div>
          <smart-table
            :ref="setTableRef(i)"
            :table-headers="table.head"
            :table-content="table.data"
            :table-class="table.class"
            :default-sort-key="table.sort_key"
            :default-sort-order="table.sort_order"
            :default-sort-history="table.sort_history"
            :empty-title="table.empty_title"
            :highlight-column="table.highlight_column"
            :external-filter-key="filterKey"
            @saved="lastSaved = $event"
            @toggle-checked="emit('toggle-checked', $event)"
          />
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.tc-search-kbd {
  position: absolute;
  top: 50%;
  inset-inline-end: 0.65rem;
  transform: translateY(-50%);
  z-index: 4;
  min-width: 1.5rem;
  height: 1.5rem;
  padding: 0 0.35rem;
  font-size: 0.72rem;
  line-height: 1;
  color: var(--bs-secondary-color, #4a6658);
  background-color: var(--bs-tertiary-bg, #edf7ef);
  border: 1px solid var(--bs-border-color, #d5e5dc);
  border-radius: 3px;
  pointer-events: none;
}

.tc-csv-btn {
  line-height: 1;
  padding: 0.35rem 0.55rem;
}

.tc-csv-label {
  font-size: 0.68rem;
  letter-spacing: 0.04em;
}
</style>
