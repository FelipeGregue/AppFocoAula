<script setup lang="ts">
import { BookOpen, Trash2 } from '@lucide/vue'
import type { Subject, SubjectForm } from '../types'

defineProps<{
  subjects: Subject[]
  subjectForm: SubjectForm
  message: string
}>()

defineEmits<{
  createSubject: []
  deleteSubject: [subjectId: string]
}>()
</script>

<template>
  <section class="screen">
    <form class="composer" @submit.prevent="$emit('createSubject')">
      <h2>Nova disciplina</h2>
      <input v-model="subjectForm.name" placeholder="Nome da disciplina" required />
      <input v-model="subjectForm.teacher" placeholder="Professor(a)" />
      <input v-model="subjectForm.color" type="color" />
      <button class="primary-action"><BookOpen :size="18" /> Criar disciplina</button>
    </form>

    <section class="list-section">
      <h2>Minhas disciplinas</h2>
      <p v-if="message" class="inline-message">{{ message }}</p>
      <article v-if="!subjects.length" class="empty-state">
        Nenhuma disciplina cadastrada.
      </article>
      <template v-else>
        <article v-for="subject in subjects" :key="subject.id" class="subject-card">
          <span :style="{ background: subject.color }"></span>
          <div>
            <strong>{{ subject.name }}</strong>
            <small>{{ subject.teacher || 'Professor nao informado' }}</small>
          </div>
          <button
            class="mini-action danger"
            type="button"
            title="Excluir disciplina"
            @click="$emit('deleteSubject', subject.id)"
          >
            <Trash2 :size="17" />
          </button>
        </article>
      </template>
    </section>
  </section>
</template>
