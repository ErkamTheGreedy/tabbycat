<script setup>
import { computed, ref, toRef } from 'vue'
import { useDragAndDropStore } from '../allocations/DragAndDropStore.js'
import { useModalAction } from '../composables/useModalAction.js'
import { useDjangoI18n } from '../composables/useDjangoI18n.js'

const props = defineProps({
  introText: String,
  forPanels: {
    type: Boolean,
    default: false,
  },
  forVenues: {
    type: Boolean,
    default: false,
  },
  contextOfAction: String,
})

const store = useDragAndDropStore()
const { gettext } = useDjangoI18n()

const modal = ref(null)
const { loading, performWSAction } = useModalAction({
  modalRef: modal,
  contextOfAction: toRef(props, 'contextOfAction'),
})

const extra = computed(() => store.extra)
const settings = ref(JSON.parse(JSON.stringify(extra.value?.allocationSettings ?? {})))

const smartAllocateWithPreformed = () => {
  settings.value.usePreformedPanels = true
  settings.value.allocationMethod = 'hungarian'
  performWSAction(settings.value)
}

const directAllocateWithPreformed = () => {
  settings.value.usePreformedPanels = true
  settings.value.allocationMethod = 'direct'
  performWSAction(settings.value)
}

const allocateIndividualAdjs = () => {
  settings.value.usePreformedPanels = false
  performWSAction(settings.value)
}

const id = 'confirmAllocateModal'
</script>

<template>
  <div
    :id="id"
    ref="modal"
    class="modal fade"
    tabindex="-1"
    role="dialog"
    aria-labelledby="confirmAllocateModalLabel"
    aria-hidden="true"
  >
    <div class="modal-dialog modal-lg modal-dialog-centered">
      <div class="modal-content tc-hud-card overflow-hidden">
        <div class="modal-header align-items-center">
          <div class="d-flex align-items-center gap-2">
            <span class="tc-pixel-badge tc-pixel-badge-emerald tc-pixel-font">
              {{ gettext('ALLOC') }}
            </span>
            <h5
              id="confirmAllocateModalLabel"
              class="modal-title mb-0"
            >
              {{ forPanels ? gettext('Auto-Allocate Panels') : gettext('Auto-Allocate Adjudicators') }}
            </h5>
          </div>
          <button
            type="button"
            class="btn-close"
            data-bs-dismiss="modal"
            :aria-label="gettext('Close')"
          />
        </div>

        <div class="modal-body p-4 bg-bg">
          <p
            v-if="introText"
            class="text-muted small mb-3"
          >
            {{ introText }}
          </p>

          <div
            v-if="!forPanels"
            class="card tc-hud-card mb-3"
          >
            <div class="card-header d-flex align-items-center justify-content-between py-2 px-3">
              <h6 class="tc-hud-section-title mb-0">
                {{ gettext('Auto-Allocate Preformed Panels') }}
              </h6>
              <span class="tc-pixel-badge tc-pixel-badge-teal tc-pixel-font">
                {{ gettext('PANELS') }}
              </span>
            </div>
            <div
              v-if="extra?.hasPreformedPanels"
              class="list-group list-group-flush"
            >
              <div class="list-group-item p-3">
                <div class="row align-items-center g-2">
                  <div class="col-md-8 text-start">
                    <div class="fw-semibold">
                      {{ gettext('Smart Allocate') }}
                    </div>
                    <p class="text-muted small mb-0">
                      {{ gettext('Allocates preformed panels to debates of similar priority level, while avoiding conflicts.') }}
                    </p>
                  </div>
                  <div class="col-md-4">
                    <button
                      type="submit"
                      :class="['btn btn-success w-100', loading ? 'disabled' : '']"
                      :disabled="loading"
                      @click="smartAllocateWithPreformed"
                    >
                      {{ loading ? gettext('Loading...') : gettext('Smart Allocate') }}
                    </button>
                  </div>
                </div>
              </div>
              <div class="list-group-item p-3">
                <div class="row align-items-center g-2">
                  <div class="col-md-8 text-start">
                    <div class="fw-semibold">
                      {{ gettext('Direct Allocate') }}
                    </div>
                    <p class="text-muted small mb-0">
                      {{ gettext('Allocates panels in exact order going from top to bottom (ignoring debate priority and conflicts.)') }}
                    </p>
                  </div>
                  <div class="col-md-4">
                    <button
                      type="submit"
                      :class="['btn btn-outline-success w-100', loading ? 'disabled' : '']"
                      :disabled="loading"
                      @click="directAllocateWithPreformed"
                    >
                      {{ loading ? gettext('Loading...') : gettext('Direct Allocate') }}
                    </button>
                  </div>
                </div>
              </div>
            </div>
            <div
              v-else
              class="card-body p-3 text-muted small"
            >
              {{ gettext('No preformed panels exist for this round. You can create some by going to Setup, and then Preformed Panels.') }}
            </div>
          </div>

          <div class="card tc-hud-card">
            <div class="card-header d-flex align-items-center justify-content-between py-2 px-3">
              <h6 class="tc-hud-section-title mb-0">
                {{ gettext('Auto-Allocate Individual Adjudicators') }}
              </h6>
              <span class="tc-pixel-badge tc-pixel-badge-forest tc-pixel-font">
                {{ gettext('RULES') }}
              </span>
            </div>

            <div
              v-if="!forPanels"
              class="card-body p-3"
            >
              <div
                v-if="settings.draw_rules__adj_min_voting_score > extra?.adjMaxScore"
                class="alert alert-warning small py-2 mb-3"
              >
                {{ gettext('The score required to be allocated as voting panellist') }}
                (<span class="tc-mono">{{ settings.draw_rules__adj_min_voting_score }}</span>)
                {{ gettext('is higher than the maximum adjudicator score') }}
                (<span class="tc-mono">{{ extra.adjMaxScore }}</span>).
              </div>
              <div
                v-if="settings.draw_rules__adj_min_voting_score < extra?.adjMinScore"
                class="alert alert-warning small py-2 mb-3"
              >
                {{ gettext('The score required to be allocated as voting panellist') }}
                (<span class="tc-mono">{{ settings.draw_rules__adj_min_voting_score }}</span>)
                {{ gettext('is lower than the minimum adjudicator score') }}
                (<span class="tc-mono">{{ extra.adjMinScore }}</span>).
              </div>

              <div class="row align-items-center g-2 mb-3">
                <div class="col-sm-3">
                  <input
                    id="allocMinVotingScore"
                    v-model.number="settings.draw_rules__adj_min_voting_score"
                    type="number"
                    class="form-control form-control-sm tc-mono"
                  >
                </div>
                <label
                  for="allocMinVotingScore"
                  class="col-sm-9 col-form-label col-form-label-sm"
                >
                  {{ gettext('Minimum feedback score required to be a chair or panellist') }}
                </label>
              </div>

              <div class="row align-items-center g-2 mb-3">
                <div class="col-sm-3">
                  <input
                    id="allocHistoryPenalty"
                    v-model.number="settings.draw_rules__adj_history_penalty"
                    type="number"
                    class="form-control form-control-sm tc-mono"
                  >
                </div>
                <label
                  for="allocHistoryPenalty"
                  class="col-sm-9 col-form-label col-form-label-sm"
                >
                  {{ gettext('History penalty — higher values more strongly avoid repeat matches') }}
                </label>
              </div>

              <div class="row align-items-center g-2 mb-3">
                <div class="col-sm-3">
                  <input
                    id="allocConflictPenalty"
                    v-model.number="settings.draw_rules__adj_conflict_penalty"
                    type="number"
                    class="form-control form-control-sm tc-mono"
                  >
                </div>
                <label
                  for="allocConflictPenalty"
                  class="col-sm-9 col-form-label col-form-label-sm"
                >
                  {{ gettext('Conflict penalty — higher values more strongly avoid recorded conflicts') }}
                </label>
              </div>

              <div
                v-if="forPanels"
                class="row align-items-center g-2 mb-3"
              >
                <div class="col-sm-3">
                  <input
                    id="allocImportancePenalty"
                    v-model.number="settings.draw_rules__preformed_panel_mismatch_penalty"
                    type="number"
                    class="form-control form-control-sm tc-mono"
                  >
                </div>
                <label
                  for="allocImportancePenalty"
                  class="col-sm-9 col-form-label col-form-label-sm"
                >
                  {{ gettext('Importance mismatch penalty — higher values more strongly match panel strengths to importances') }}
                </label>
              </div>

              <div class="d-flex flex-wrap gap-4 pt-2 border-top">
                <div class="form-check form-switch mb-0">
                  <input
                    id="allocNoPanellist"
                    v-model="settings.draw_rules__no_panellist_position"
                    type="checkbox"
                    class="form-check-input"
                  >
                  <label
                    for="allocNoPanellist"
                    class="form-check-label small"
                  >
                    {{ gettext('Do not allocate panellists') }}
                  </label>
                </div>
                <div class="form-check form-switch mb-0">
                  <input
                    id="allocNoTrainee"
                    v-model="settings.draw_rules__no_trainee_position"
                    type="checkbox"
                    class="form-check-input"
                  >
                  <label
                    for="allocNoTrainee"
                    class="form-check-label small"
                  >
                    {{ gettext('Do not allocate trainees') }}
                  </label>
                </div>
              </div>
            </div>

            <div class="card-footer p-3">
              <button
                type="submit"
                :class="['btn btn-success w-100', loading ? 'disabled' : '']"
                :disabled="loading"
                @click="allocateIndividualAdjs"
              >
                {{ loading ? gettext('Loading...') : gettext('Auto-Allocate Adjudicators') }}
              </button>
              <p class="text-muted small mb-0 mt-2">
                {{ gettext('Stronger panels are assigned to higher-importance debates (or higher brackets if importances are unset).') }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
