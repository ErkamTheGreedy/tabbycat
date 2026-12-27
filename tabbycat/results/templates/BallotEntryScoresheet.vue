<script setup>
import { computed } from 'vue'
import BallotEntrySpeaker from './BallotEntrySpeaker.vue'

const props = defineProps({
  team: Object,
  teamScores: Object,
  teamsCount: Number,
  showDuplicates: Boolean,
  isNew: Boolean,
  isAdmin: Boolean,
  blindEntry: Boolean,
  blindReveal: Boolean,
  hasIron: Boolean,
})

const emit = defineEmits(['update-speaker-score', 'blind-validation-fail'])

const rankLabels = {
  1: '1st',
  2: '2nd',
  3: '3rd',
  4: '4th',
  '?': '?',
  tie: 'TIE',
}

const rankClasses = {
  1: 'btn-success',
  2: 'btn-info',
  3: 'btn-warning',
  4: 'btn-danger',
  '?': 'btn-secondary',
  tie: 'btn-dark',
}

const teamPoints = computed(() => props.teamScores?.[props.team.position])

const teamMargin = computed(() => {
  const nonZeroScores = Object.values(props.teamScores || {}).filter(s => s > 0)
  if (nonZeroScores.length !== props.teamsCount) { return '?   ' }
  const top = Object.values(props.teamScores).sort().slice(-1)
  return props.teamScores[props.team.position] - top
})

const teamRank = computed(() => {
  const nonZeroScores = Object.values(props.teamScores || {}).filter(s => s > 0)
  if (nonZeroScores.length !== props.teamsCount) { return '?' }
  const scores = Object.values(props.teamScores).sort((a, b) => a - b).reverse()
  for (const [index, score] of scores.entries()) {
    if (score === props.teamScores[props.team.position]) {
      if (Object.values(props.teamScores).filter(s => s === score).length > 1) {
        return 'tie'
      }
      return index + 1
    }
  }
  return '?'
})

const setSpeakerScore = (teamPosition, speakerPosition, speakerScore) => {
  emit('update-speaker-score', teamPosition, speakerPosition, speakerScore)
}

const blindValidationFail = () => {
  emit('blind-validation-fail', {})
}
</script>

<template>
  <div class="card tc-hud-card h-100">
    <div class="list-group list-group-flush h-100">
      <div class="list-group-item py-2 px-3">
        <div class="d-flex align-items-center justify-content-between gap-2">
          <!-- team-name class used by unknown sides switcher -->
          <div
            class="card-title mb-0 fw-semibold"
            v-html="team.name"
          />
          <span class="tc-pixel-badge tc-pixel-badge-forest flex-shrink-0">
            {{ team.position }}
          </span>
        </div>
      </div>

      <ballot-entry-speaker
        v-for="(speaker, index) in team.speakers"
        :key="index"
        :is-new="isNew"
        :is-admin="isAdmin"
        :blind-entry="blindEntry"
        :blind-reveal="blindReveal"
        :speaker="speaker"
        :team="team"
        :index="index"
        :show-duplicates="showDuplicates"
        :has-iron="hasIron"
        @set-speaker-score="setSpeakerScore"
        @blind-validation-fail="blindValidationFail"
      />

      <div class="list-group-item mt-auto py-2 px-3">
        <div class="row g-2 align-items-center">
          <div class="col">
            <div class="btn-group btn-group-sm d-flex">
              <button
                tabindex="-1"
                type="button"
                class="btn btn-outline-secondary btn-no-hover tc-pixel-font tc-readout-label"
                readonly
              >
                R<span class="d-none d-sm-inline">ank</span>
              </button>
              <button
                tabindex="-1"
                type="button"
                :class="['btn btn-no-hover flex-grow-1 tc-mono border-end-0 fw-semibold', rankClasses[teamRank]]"
                readonly
              >
                {{ rankLabels[teamRank] }}
              </button>
              <button
                tabindex="-1"
                type="button"
                class="btn btn-outline-secondary btn-no-hover tc-pixel-font tc-readout-label"
                readonly
              >
                M<span class="d-none d-sm-inline">argin</span>
              </button>
              <button
                tabindex="-1"
                type="button"
                :class="['btn btn-no-hover flex-grow-1 tc-mono fw-semibold', rankClasses[teamRank]]"
                readonly
              >
                <span v-if="teamMargin >= 0">+</span>{{ teamMargin }}
              </button>
            </div>
          </div>

          <div class="col-3">
            <button
              tabindex="-1"
              type="button"
              :class="['btn btn-sm w-100 btn-no-hover tc-mono fw-bold', rankClasses[teamRank]]"
              readonly
            >
              {{ teamPoints }}
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.tc-readout-label {
  font-size: 0.72rem;
  letter-spacing: 0.03em;
}
</style>
