<script setup lang="ts">
import { Bell } from '@lucide/vue'
import type { ReminderSettings } from '../types'

defineProps<{
  reminders: ReminderSettings
}>()

defineEmits<{
  saveReminders: []
}>()
</script>

<template>
  <section class="screen">
    <form class="composer" @submit.prevent="$emit('saveReminders')">
      <h2>Configuracoes</h2>
      <label class="toggle-line">
        <input v-model="reminders.enabled" type="checkbox" />
        Notificacoes ativas
      </label>
      <label>
        Avisar antes
        <input v-model.number="reminders.defaultMinutesBefore" type="number" min="0" max="10080" />
      </label>
      <div class="form-grid">
        <label>
          Inicio silencio
          <input v-model="reminders.quietHoursStart" type="time" />
        </label>
        <label>
          Fim silencio
          <input v-model="reminders.quietHoursEnd" type="time" />
        </label>
      </div>
      <button class="primary-action"><Bell :size="18" /> Salvar lembretes</button>
    </form>
  </section>
</template>
