<script setup>
import LiveCard from './LiveCard.vue'
import VoteButtons from './VoteButtons.vue'

defineProps({
  lives: { type: Array, default: () => [] },
  questions: { type: Array, default: () => [] },
  selectedLive: { type: Object, default: null },
  userVotes: { type: Object, default: () => ({}) },
  votingId: { type: Number, default: null },
})

const emit = defineEmits(['ask', 'vote'])

function onVote(id, type) {
  emit('vote', id, type)
}
</script>

<template>
  <div v-if="lives.length > 0">
    <h3 class="text-body-2 font-weight-bold text-grey-lighten-1 mb-3">
      <v-icon size="16" class="mr-1">mdi-video-wireless-outline</v-icon>
      Lives Disponíveis
    </h3>
    <div class="d-flex flex-column" style="gap: 0.5rem;">
      <LiveCard
        v-for="live in lives"
        :key="live.id"
        :live="live"
        @ask="emit('ask', $event)"
      />
    </div>
  </div>

  <div v-if="questions.length > 0" class="mt-6">
    <h3 class="text-subtitle-2 font-weight-bold text-grey-lighten-1 mb-3">
      Perguntas {{ selectedLive?.status === 'active' ? 'sendo exibidas' : 'selecionadas' }}
    </h3>
    <div class="d-flex flex-column" style="gap: 0.5rem;">
      <v-card
        v-for="q in questions"
        :key="q.id"
        class="pa-4 rounded-lg bg-black-opacity"
        variant="outlined"
        style="border-color: rgba(255,255,255,0.05);"
      >
        <div class="d-flex align-center mb-1">
          <span class="text-subtitle-2 font-weight-bold text-white">{{ q.name }}</span>
        </div>
        <p class="text-body-2 text-grey-lighten-2 mb-2">{{ q.question_text }}</p>
        <VoteButtons
          :question-id="q.id"
          :likes="q.likes_count ?? 0"
          :dislikes="q.dislikes_count ?? 0"
          :user-vote="userVotes[q.id] || null"
          :loading="votingId === q.id"
          :disabled="votingId !== null"
          @vote="onVote"
        />
      </v-card>
    </div>
  </div>
</template>
