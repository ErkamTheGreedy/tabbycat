<script setup>
import { computed, onMounted, reactive, ref } from 'vue'
import BallotEntryHeader from './BallotEntryHeader.vue'
import BallotEntryScoresheet from './BallotEntryScoresheet.vue'
import BallotEntryFooter from './BallotEntryFooter.vue'


const props = defineProps({
  debateName: String,
  debateVenue: String,
  debateRound: String,
  isNew: Boolean,
  isAdmin: Boolean,
  isConfirmed: Boolean,
  isDiscarded: Boolean,
  currentStatus: String,
  hasIron: Boolean,
  blindEntry: Boolean,
  author: String,
  ballotAuthor: String,
  totalBallotsubs: Number,
  sendReceipts: Boolean,
})

const blindReveal = ref(false)
const blindFormIsValid = ref(true)
const ballotSheets = ref([])
const speakerScores = reactive({})
const teamScores = reactive({})
const showDuplicates = ref(false)

const canSubmit = computed(() => {
  const individualTeamScores = Object.values(teamScores)
  if (props.author === props.ballotAuthor && !props.isNew && !props.isAdmin) {
    return 'Ballot cannot be confirmed because you authored it'
  }
  if (individualTeamScores.indexOf(0) >= 0 || individualTeamScores.indexOf('') >= 0) {
    return 'Ballot cannot be submitted because a team score is missing'
  }
  if ([...new Set(individualTeamScores)].length < individualTeamScores.length) {
    return 'Ballot cannot be submitted because there is a tie'
  }
  if (!blindFormIsValid.value && blindReveal.value) {
    return 'Ballot cannot be confirmed because the re-entered data does not match the original'
  }
  return ''
})

const revealDuplicates = () => {
  showDuplicates.value = true
}

const revealBlindCheck = () => {
  blindReveal.value = true
}

const blindValidationFail = () => {
  blindFormIsValid.value = false
}

const setSpeakerScore = (teamPosition, speakerPosition, speakerScore) => {
  const existing = speakerScores[teamPosition] || {}
  existing[speakerPosition] = Number(speakerScore)
  speakerScores[teamPosition] = existing
  const teamScore = Object.values(existing).reduce((a, b) => a + b, 0)
  teamScores[teamPosition] = teamScore
}
onMounted(() => {
  const $ = window.$ || window.jQuery
  if (!$) {
    return
  }
  const ballotForm = $('#ballot').first()
  for (const sheet of $(ballotForm).find('div[data-type="sheet"]')) {
    const sheetData = {
      teams: [],
      title: sheet.getAttribute('data-title'),
      subtitle: sheet.getAttribute('data-subtitle'),
    }
    for (const team of $(sheet).find('div[data-type="team"]')) {
      const speakersData = []
      for (const speaker of $(team).find('div[data-type="speaker"]')) {
        speakersData.push({
          position: speaker.getAttribute('data-position'),
          nameField: $(speaker).find('select')[0],
          duplicateField: $(speaker).find('input[type="checkbox"]')[0],
          scoreField: $(speaker).find('input[type="number"]')[0],
        })
      }
      const side = team.getAttribute('data-side')
      sheetData.teams.push({
        name: team.getAttribute('data-name'),
        position: side,
        id: team.getAttribute('data-id'),
        speakers: speakersData,
      })
      speakerScores[side] = {}
    }
    ballotSheets.value.push(sheetData)
  }
})
</script>

<template>
  <div>
    <ballot-entry-header
      :debate="debateName"
      :venue="debateVenue"
      :round="debateRound"
      :is-new="isNew"
      :is-admin="isAdmin"
      :has-iron="hasIron"
      :show-duplicates="showDuplicates"
      @set-duplicates="revealDuplicates"
    />

    <div
      v-for="sheet in ballotSheets"
      class="card tc-hud-card mt-3"
    >
      <div class="list-group list-group-flush">
        <div class="list-group-item py-3 d-flex flex-wrap align-items-center justify-content-between gap-2">
          <h4
            class="card-title tc-hud-section-title my-0"
            v-html="sheet.title"
          />
          <span
            v-if="sheet.subtitle !== ''"
            class="tc-pixel-badge tc-pixel-badge-teal tc-pixel-font"
          >
            {{ sheet.subtitle }}
          </span>
        </div>

        <div class="list-group-item scoresheet p-3">
          <div class="row row-cols-1 row-cols-lg-2 g-3">
            <div
              v-for="team in sheet.teams.slice(0, 2)"
              :key="team.id"
              class="col"
            >
              <ballot-entry-scoresheet
                :team-scores="teamScores"
                :team="team"
                :teams-count="sheet.teams.length"
                :has-iron="hasIron"
                :is-new="isNew"
                :is-admin="isAdmin"
                :blind-entry="blindEntry"
                :blind-reveal="blindReveal"
                :show-duplicates="showDuplicates"
                @update-speaker-score="setSpeakerScore"
                @blind-validation-fail="blindValidationFail"
              />
            </div>
          </div>
          <div
            v-if="sheet.teams.length > 2"
            class="row row-cols-1 row-cols-lg-2 g-3 mt-0"
          >
            <div
              v-for="team in sheet.teams.slice(2)"
              :key="team.id"
              class="col"
            >
              <ballot-entry-scoresheet
                :team-scores="teamScores"
                :team="team"
                :teams-count="sheet.teams.length"
                :has-iron="hasIron"
                :is-new="isNew"
                :is-admin="isAdmin"
                :blind-entry="blindEntry"
                :blind-reveal="blindReveal"
                :show-duplicates="showDuplicates"
                @update-speaker-score="setSpeakerScore"
                @blind-validation-fail="blindValidationFail"
              />
            </div>
          </div>
        </div>
      </div>
    </div>

    <ballot-entry-footer
      :is-new="isNew"
      :is-admin="isAdmin"
      :can-submit="canSubmit"
      :send-receipts="sendReceipts"
      :is-confirmed="isConfirmed"
      :is-discarded="isDiscarded"
      :current-status="currentStatus"
      :author="author"
      :ballot-author="ballotAuthor"
      :total-ballotsubs="totalBallotsubs"
      :blind-entry="blindEntry"
      :blind-reveal="blindReveal"
      :blind-form-is-valid="blindFormIsValid"
      @reveal-blind-check="revealBlindCheck"
    />
  </div>
</template>
