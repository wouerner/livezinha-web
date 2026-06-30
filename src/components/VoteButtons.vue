<script setup>
defineProps({
  questionId: { type: Number, required: true },
  likes: { type: Number, default: 0 },
  dislikes: { type: Number, default: 0 },
  userVote: { type: String, default: null },
  loading: { type: Boolean, default: false },
  disabled: { type: Boolean, default: false },
})

const emit = defineEmits(['vote'])
</script>

<template>
  <div class="d-flex align-center" style="gap: 0.75rem;">
    <v-btn
      size="x-small"
      :color="userVote === 'like' ? 'success' : 'grey-darken-1'"
      variant="text"
      :loading="loading"
      :disabled="disabled"
      @click="emit('vote', questionId, 'like')"
      class="pa-1"
      style="min-width: 0;"
    >
      <v-icon size="small" class="mr-1">mdi-thumb-up</v-icon>
      <span class="text-caption">{{ likes }}</span>
    </v-btn>
    <v-btn
      size="x-small"
      :color="userVote === 'dislike' ? 'error' : 'grey-darken-1'"
      variant="text"
      :loading="loading"
      :disabled="disabled"
      @click="emit('vote', questionId, 'dislike')"
      class="pa-1"
      style="min-width: 0;"
    >
      <v-icon size="small" class="mr-1">mdi-thumb-down</v-icon>
      <span class="text-caption">{{ dislikes }}</span>
    </v-btn>
  </div>
</template>
