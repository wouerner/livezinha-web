<script setup>
defineProps({
  passcode: { type: String, default: '' },
  copySuccess: { type: Boolean, default: false },
})

const emit = defineEmits(['copy', 'reset'])
</script>

<template>
  <v-card class="mx-auto text-center pa-6 glass-panel" max-width="600">
    <v-avatar color="success" size="64" class="mb-4">
      <v-icon size="36" color="white">mdi-check</v-icon>
    </v-avatar>
    <h2 class="text-h5 font-weight-bold mb-2 text-white">Pergunta Enviada!</h2>
    <p class="text-body-2 text-grey-lighten-1 mb-6">
      Sua pergunta foi cadastrada com sucesso. Copie a sua <strong>Palavra-Passe</strong> abaixo e envie no chat da live para validar sua identidade!
    </p>

    <v-card variant="outlined" color="primary" class="pa-4 mb-6 rounded-lg bg-black-opacity" style="border-style: dashed;">
      <span class="text-caption text-uppercase text-grey-lighten-1 d-block mb-1">Sua Palavra-Passe</span>
      <span class="text-h4 font-weight-bold text-white d-block py-2" style="letter-spacing: 0.05em;">{{ passcode }}</span>
      <v-btn
        @click="emit('copy')"
        color="primary"
        class="mt-2"
        size="small"
        :prepend-icon="copySuccess ? 'mdi-check' : 'mdi-content-copy'"
      >
        {{ copySuccess ? 'Copiado!' : 'Copiar Código' }}
      </v-btn>
    </v-card>

    <v-btn @click="emit('reset')" variant="text" color="grey-lighten-1">
      Enviar outra pergunta
    </v-btn>
  </v-card>
</template>
