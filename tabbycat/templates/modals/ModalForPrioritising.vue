<script setup>
import { ref, toRef } from 'vue'
import { useModalAction } from '../composables/useModalAction.js'
import { useDjangoI18n } from '../composables/useDjangoI18n.js'

const props = defineProps({
  introText: String,
  contextOfAction: String,
})

const { gettext } = useDjangoI18n()
const modal = ref(null)
const { loading, performWSAction } = useModalAction({
  modalRef: modal,
  contextOfAction: toRef(props, 'contextOfAction'),
})

const id = 'confirmPrioritiseModal'
</script>

<template>
  <div
    :id="id"
    ref="modal"
    class="modal fade"
    tabindex="-1"
    role="dialog"
    aria-labelledby="confirmPrioritiseModalLabel"
    aria-hidden="true"
  >
    <div class="modal-dialog modal-lg modal-dialog-centered">
      <div class="modal-content tc-hud-card overflow-hidden">
        <div class="modal-header align-items-center">
          <div class="d-flex align-items-center gap-2">
            <span class="tc-pixel-badge tc-pixel-badge-amber tc-pixel-font">
              {{ gettext('PRIORITY') }}
            </span>
            <h5
              id="confirmPrioritiseModalLabel"
              class="modal-title mb-0"
            >
              {{ gettext('Prioritise Debates') }}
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
            class="text-muted small mb-3"
          >
            {{ introText }}
          </p>

          <div class="row g-3">
            <div class="col-md-6">
              <div class="card tc-hud-card h-100">
                <div class="card-body d-flex flex-column p-3">
                  <div class="d-flex align-items-center justify-content-between gap-2 mb-2">
                    <h6 class="tc-hud-section-title mb-0">
                      {{ gettext('By Bracket') }}
                    </h6>
                    <span class="tc-pixel-badge tc-pixel-badge-emerald tc-pixel-font">
                      {{ gettext('QUARTILES') }}
                    </span>
                  </div>
                  <p class="small text-muted flex-grow-1 mb-3">
                    {{ gettext('Splits the draw into quartiles by bracket and assigns higher priorities to higher brackets.') }}
                  </p>
                  <button
                    type="submit"
                    :class="['btn btn-success w-100', loading ? 'disabled' : '']"
                    :disabled="loading"
                    @click="performWSAction({ type: 'bracket' })"
                  >
                    {{ loading ? gettext('Loading...') : gettext('Assign Automatic Priorities by Bracket') }}
                  </button>
                </div>
              </div>
            </div>

            <div class="col-md-6">
              <div class="card tc-hud-card h-100">
                <div class="card-body d-flex flex-column p-3">
                  <div class="d-flex align-items-center justify-content-between gap-2 mb-2">
                    <h6 class="tc-hud-section-title mb-0">
                      {{ gettext('By Liveness') }}
                    </h6>
                    <span class="tc-pixel-badge tc-pixel-badge-teal tc-pixel-font">
                      {{ gettext('LATE ROUNDS') }}
                    </span>
                  </div>
                  <p class="small text-muted mb-2">
                    {{ gettext('Sets live rooms to important, safe rooms (all teams guaranteed to break) to neutral, and dead rooms (no team can break) to meh.') }}
                  </p>
                  <div class="d-flex flex-wrap gap-1 mb-3 flex-grow-1 align-items-start">
                    <span class="tc-pixel-badge tc-pixel-badge-emerald tc-pixel-font">{{ gettext('LIVE → HIGH') }}</span>
                    <span class="tc-pixel-badge tc-pixel-badge-teal tc-pixel-font">{{ gettext('SAFE → NEUTRAL') }}</span>
                    <span class="tc-pixel-badge tc-pixel-badge-forest tc-pixel-font">{{ gettext('DEAD → MEH') }}</span>
                  </div>
                  <button
                    type="submit"
                    :class="['btn btn-outline-success w-100', loading ? 'disabled' : '']"
                    :disabled="loading"
                    @click="performWSAction({ type: 'liveness' })"
                  >
                    {{ loading ? gettext('Loading...') : gettext('Assign Automatic Priorities by Liveness') }}
                  </button>
                </div>
              </div>
            </div>
          </div>

          <div class="alert alert-warning small py-2 px-3 mt-3 mb-0">
            {{ gettext("Note: 'liveness' only considers a strict mathematical break and does not factor in special rules. Double-check the results.") }}
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
