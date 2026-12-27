<script setup>
import { computed, ref } from 'vue'
import { storeToRefs } from 'pinia'
import { useDragAndDropStore } from '../allocations/DragAndDropStore.js'
import { useModalAction } from '../composables/useModalAction.js'
import { useDjangoI18n } from '../composables/useDjangoI18n.js'

defineProps({
  introText: String,
})

const { gettext } = useDjangoI18n()
const store = useDragAndDropStore()
const { sharding } = storeToRefs(store)

const modal = ref(null)
const { resetModal } = useModalAction({ modalRef: modal })

const splitOptions = [
  { label: 'Halves', value: 2 },
  { label: 'Thirds', value: 3 },
  { label: 'Quarters', value: 4 },
  { label: 'Fifths', value: 5 },
  { label: 'Sixths', value: 6 },
]
const mixOptions = ['Top-to-Bottom', 'Interleaved']
const sortOptions = ['Bracket', 'Importance']
const explanationText = 'Use identical split, mix, and sort settings across computers, then open a different shard on each.'
const splitExplanation = 'Top-to-Bottom groups top/bottom brackets together; Interleaved distributes an even mix across shards.'

const index = computed(() => sharding.value.index)
const split = computed(() => sharding.value.split)
const mix = computed(() => sharding.value.mix)
const sort = computed(() => sharding.value.sort)

const shardOptions = computed(() => {
  if (split.value === 2) {
    return ['A', 'B']
  } else if (split.value === 3) {
    return ['A', 'B', 'C']
  } else if (split.value === 4) {
    return ['A', 'B', 'C', 'D']
  } else if (split.value === 5) {
    return ['A', 'B', 'C', 'D', 'E']
  } else if (split.value === 6) {
    return ['A', 'B', 'C', 'D', 'E', 'F']
  }
  return null
})

const setSharding = (payload) => {
  store.setSharding(payload)
}

const setState = (key, value) => {
  setSharding({ option: key, value: value })
}

const openShard = (shardIdentifier, selectedIndex) => {
  resetModal()
  setSharding({ option: 'index', value: selectedIndex })
  window.$?.fn?.showAlert?.('success', `Opened shard ${split.value} ${shardIdentifier}
                                 (sorted by ${mix.value} using ${sort.value})`)
}

const closeShard = () => {
  resetModal()
  setState('index', null)
  window.$?.fn?.showAlert?.('success', 'Closed shard')
}

const id = 'confirmShardModal'
</script>

<template>
  <div
    :id="id"
    ref="modal"
    class="modal fade"
    tabindex="-1"
    role="dialog"
    aria-labelledby="confirmShardModalLabel"
    aria-hidden="true"
  >
    <div class="modal-dialog modal-lg modal-dialog-centered">
      <div class="modal-content tc-hud-card overflow-hidden">
        <div class="modal-header align-items-center">
          <div class="d-flex align-items-center gap-2">
            <span class="tc-pixel-badge tc-pixel-badge-teal tc-pixel-font">
              {{ gettext('SHARD') }}
            </span>
            <h5
              id="confirmShardModalLabel"
              class="modal-title mb-0"
            >
              {{ gettext('Workspace Sharding') }}
            </h5>
          </div>
          <button
            type="button"
            class="btn-close"
            data-bs-dismiss="modal"
            :aria-label="gettext('Close')"
          />
        </div>

        <div class="modal-body p-4">
          <p
            v-if="introText"
            class="mb-2"
          >
            {{ introText }}
          </p>
          <p class="small text-muted mb-3">
            {{ gettext(explanationText) }} {{ gettext(splitExplanation) }}
          </p>

          <div class="tc-hud-card p-3 mb-3">
            <div class="row align-items-center g-2 pb-3 mb-3 border-bottom">
              <div class="col-sm-3">
                <span class="tc-hud-section-title mb-0">
                  {{ gettext('Shard Mix') }}
                </span>
              </div>
              <div class="col-sm-9">
                <div
                  class="d-flex flex-wrap gap-2"
                  role="group"
                  :aria-label="gettext('Shard Mix')"
                >
                  <button
                    v-for="option in mixOptions"
                    type="button"
                    :class="['btn btn-sm', mix === option ? 'btn-primary' : 'btn-outline-primary']"
                    @click="setState('mix', option)"
                  >
                    {{ gettext(option) }}
                  </button>
                </div>
              </div>
            </div>

            <div class="row align-items-center g-2 pb-3 mb-3 border-bottom">
              <div class="col-sm-3">
                <span class="tc-hud-section-title mb-0">
                  {{ gettext('Shard Split') }}
                </span>
              </div>
              <div class="col-sm-9">
                <div
                  class="d-flex flex-wrap gap-2"
                  role="group"
                  :aria-label="gettext('Shard Split')"
                >
                  <button
                    v-for="option in splitOptions"
                    type="button"
                    :class="['btn btn-sm tc-mono', split === option.value ? 'btn-primary' : 'btn-outline-primary']"
                    @click="setState('split', option.value)"
                  >
                    {{ gettext('In ' + option.label) }}
                  </button>
                </div>
              </div>
            </div>

            <div class="row align-items-center g-2">
              <div class="col-sm-3">
                <span class="tc-hud-section-title mb-0">
                  {{ gettext('Shard Sort') }}
                </span>
              </div>
              <div class="col-sm-9">
                <div
                  class="d-flex flex-wrap gap-2"
                  role="group"
                  :aria-label="gettext('Shard Sort')"
                >
                  <button
                    v-for="option in sortOptions"
                    type="button"
                    :class="['btn btn-sm', sort === option ? 'btn-primary' : 'btn-outline-primary']"
                    @click="setState('sort', option)"
                  >
                    {{ gettext('By ' + option) }}
                  </button>
                </div>
              </div>
            </div>
          </div>

          <div class="d-flex flex-wrap align-items-center justify-content-between gap-2">
            <div class="d-flex flex-wrap align-items-center gap-2">
              <span
                v-if="!split || !sort || !mix"
                class="small text-muted"
              >
                {{ gettext('Select a count, sort, and mix to open a shard') }}
              </span>
              <template v-else>
                <button
                  v-for="(shard, shardIndex) in shardOptions"
                  type="button"
                  :class="['btn btn-sm tc-mono', index === shardIndex ? 'btn-success active' : 'btn-outline-success']"
                  @click="openShard(shard, shardIndex)"
                >
                  {{ gettext('Open') + ' ' + gettext(split) + ' ' + shard }}
                </button>
              </template>
            </div>
            <button
              v-if="index !== null"
              type="button"
              class="btn btn-sm btn-danger"
              @click="closeShard()"
            >
              {{ gettext('Close Shard') }}
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
