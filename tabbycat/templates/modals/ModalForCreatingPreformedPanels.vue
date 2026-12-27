<script setup>
import { computed, ref, toRef } from 'vue'
import { useModalAction } from '../composables/useModalAction.js'
import { useDjangoI18n } from '../composables/useDjangoI18n.js'

const props = defineProps({
  introText: String,
  contextOfAction: String,
  panelsExist: Boolean,
})

const { gettext } = useDjangoI18n()
const modal = ref(null)
const { loading, performWSAction } = useModalAction({
  modalRef: modal,
  contextOfAction: toRef(props, 'contextOfAction'),
})

const id = 'confirmCreatePreformedPanelsModal'
const actionLabel = computed(() => (props.panelsExist
  ? gettext('Refresh Brackets and Liveness')
  : gettext('Create Preformed Panels')))
</script>

<template>
  <div
    :id="id"
    ref="modal"
    class="modal fade"
    tabindex="-1"
    role="dialog"
    aria-labelledby="confirmCreatePreformedPanelsModalLabel"
    aria-hidden="true"
  >
    <div class="modal-dialog modal-dialog-centered">
      <div class="modal-content tc-hud-card overflow-hidden">
        <div class="modal-header align-items-center">
          <div class="d-flex align-items-center gap-2">
            <span class="tc-pixel-badge tc-pixel-badge-emerald tc-pixel-font">
              {{ gettext('PANELS') }}
            </span>
            <h5
              id="confirmCreatePreformedPanelsModalLabel"
              class="modal-title mb-0"
            >
              {{ actionLabel }}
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
            class="small text-muted mb-2"
          >
            {{ introText }}
          </p>
          <p
            v-if="panelsExist"
            class="mb-4"
          >
            {{ gettext('Re-estimate the general brackets and liveness of the existing preformed panels using the latest results. Panels keep their adjudicators and priorities, and new panels are added if more debates are expected.') }}
          </p>
          <p
            v-else
            class="mb-4"
          >
            {{ gettext('Create preformed panels by estimating the general brackets that will occur during this round.') }}
          </p>
          <button
            type="submit"
            :class="['btn btn-success w-100', loading ? 'disabled' : '']"
            :disabled="loading"
            @click="performWSAction()"
          >
            {{ loading ? gettext('Loading...') : actionLabel }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>
