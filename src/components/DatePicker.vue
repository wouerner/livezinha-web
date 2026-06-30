<script setup>
import { ref, computed, watch } from 'vue'

const props = defineProps({
  modelValue: { type: String, default: '' },
  placeholder: { type: String, default: 'Selecione data e hora' },
})

const emit = defineEmits(['update:modelValue'])

const dateModel = ref(null)
const timeModel = ref('')

function parseModel(val) {
  if (!val) {
    dateModel.value = null
    timeModel.value = ''
    return
  }
  const [d, t] = val.split(' ')
  if (d && t) {
    dateModel.value = new Date(d + 'T' + t.substring(0, 5) + ':00')
    timeModel.value = t.substring(0, 5)
  }
}
parseModel(props.modelValue)

watch(() => props.modelValue, parseModel)

function formatDate(d) {
  if (!d || isNaN(d.getTime())) return ''
  const y = d.getFullYear()
  const m = String(d.getMonth() + 1).padStart(2, '0')
  const day = String(d.getDate()).padStart(2, '0')
  return `${y}-${m}-${day}`
}

watch([dateModel, timeModel], () => {
  if (!dateModel.value || !timeModel.value) {
    emit('update:modelValue', '')
    return
  }
  const ds = formatDate(dateModel.value)
  if (ds) {
    emit('update:modelValue', `${ds} ${timeModel.value}:00`)
  }
})
</script>

<template>
  <div class="d-flex ga-2">
    <VDateInput
      v-model="dateModel"
      placeholder="Data"
      prepend-icon=""
      hide-details
      density="comfortable"
      variant="outlined"
      class="flex-grow-1"
    />
    <v-text-field
      v-model="timeModel"
      type="time"
      placeholder="Hora"
      hide-details
      density="comfortable"
      variant="outlined"
      class="flex-shrink-0"
      style="min-width: 140px;"
    />
  </div>
</template>
