<script setup>
defineProps({
  icon: { type: String, default: 'mdi-video-off-outline' },
  title: { type: String, default: '' },
  message: { type: String, default: '' },
})
</script>

<template>
  <v-card class="text-center pa-6 bg-transparent" variant="flat">
    <v-icon size="48" color="grey-lighten-1" class="mb-3">{{ icon }}</v-icon>
    <h3 v-if="title" class="text-h6 text-white mb-1">{{ title }}</h3>
    <p v-if="message" class="text-body-2 text-grey-lighten-1">{{ message }}</p>
    <slot />
  </v-card>
</template>
