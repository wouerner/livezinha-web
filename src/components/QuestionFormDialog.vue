<script setup>
defineProps({
  modelValue: { type: Boolean, default: false },
  live: { type: Object, default: null },
  form: { type: Object, default: () => ({ name: '', tiktok_handle: '', question_text: '' }) },
  submitting: { type: Boolean, default: false },
  error: { type: String, default: '' },
})

const emit = defineEmits(['update:modelValue', 'submit', 'update:form'])
</script>

<template>
  <v-dialog
    :model-value="modelValue"
    @update:model-value="emit('update:modelValue', $event)"
    fullscreen
    transition="dialog-bottom-transition"
    scrim
  >
    <v-card class="bg-dark" style="max-width: 500px; margin: 0 auto;">
      <v-toolbar color="transparent" density="compact">
        <v-btn
          icon="mdi-close"
          variant="text"
          @click="emit('update:modelValue', false)"
        ></v-btn>
        <v-toolbar-title class="text-body-1 font-weight-bold">
          {{ live?.title }}
        </v-toolbar-title>
      </v-toolbar>

      <v-card-text class="pa-4">
        <v-form @submit.prevent="emit('submit')">
          <v-text-field
            :model-value="form.name"
            @update:model-value="emit('update:form', { ...form, name: $event })"
            label="Seu Nome / Apelido"
            placeholder="Ex: Carlos Silva"
            variant="outlined"
            required
            :disabled="submitting"
            class="mb-2"
            density="comfortable"
          ></v-text-field>

          <v-text-field
            :model-value="form.tiktok_handle"
            @update:model-value="emit('update:form', { ...form, tiktok_handle: $event })"
            label="TikTok Username (Opcional)"
            placeholder="Ex: @carlostiktok"
            variant="outlined"
            :disabled="submitting"
            class="mb-2"
            density="comfortable"
            prepend-inner-icon="mdi-music-note"
          ></v-text-field>

          <v-textarea
            :model-value="form.question_text"
            @update:model-value="emit('update:form', { ...form, question_text: $event })"
            label="Sua Pergunta"
            placeholder="Digite a sua pergunta aqui de forma clara..."
            variant="outlined"
            required
            maxlength="280"
            counter
            rows="4"
            :disabled="submitting"
            class="mb-2"
            density="comfortable"
          ></v-textarea>

          <div v-if="error" class="text-error text-caption mb-3">
            {{ error }}
          </div>

          <v-btn
            type="submit"
            color="primary"
            block
            size="large"
            :loading="submitting"
            :disabled="!form.name.trim() || !form.question_text.trim()"
            append-icon="mdi-send"
          >
            Enviar Pergunta
          </v-btn>
        </v-form>
      </v-card-text>
    </v-card>
  </v-dialog>
</template>
