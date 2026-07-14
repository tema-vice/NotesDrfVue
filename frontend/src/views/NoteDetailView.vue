<script setup>
import { onMounted, ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import api from '@/services/api'

const route = useRoute()
const router = useRouter()

const note = ref(null)
const loading = ref(false)
const error = ref(null)

async function loadNote() {
  loading.value = true
  error.value = null

  try {
    const noteId = route.params.id
    note.value = await api.getNote(noteId)
  } catch (err) {
    console.error(err)
    error.value = 'Не удалось загрузить заметку'
  } finally {
    loading.value = false
  }
}

async function deleteNote() {
  const confirmed = confirm('Удалить эту заметку?')

  if (!confirmed) {
    return
  }

  try {
    await api.deleteNote(route.params.id)
    router.push('/notes')
  } catch (err) {
    console.error(err)
    error.value = 'Не удалось удалить заметку'
  }
}

onMounted(() => {
  loadNote()
})
</script>

<template>
  <main class="min-h-screen bg-slate-900 px-6 py-10 text-white">
    <div class="mx-auto max-w-3xl">
      <p v-if="loading" class="text-slate-300">
        Загрузка заметки...
      </p>

      <div
        v-else-if="error"
        class="rounded-lg border border-red-500 bg-red-950/40 p-4 text-red-300"
      >
        {{ error }}
      </div>

      <article
        v-else-if="note"
        class="rounded-2xl bg-slate-800 p-5 shadow-lg sm:p-8"
      >
        <div class="mb-6 flex flex-col gap-4 sm:flex-row sm:items-start sm:justify-between">
          <h1 class="break-words text-3xl font-bold sm:text-4xl">
            {{ note.title }}
          </h1>

          <div class="flex flex-col gap-3 sm:flex-row sm:shrink-0">
            <RouterLink
              :to="`/notes/${note.id}/edit`"
              class="rounded-lg bg-blue-600 px-4 py-2 text-center font-semibold text-white hover:bg-blue-700"
            >
              Редактировать
            </RouterLink>

            <button
              type="button"
              class="rounded-lg bg-red-600 px-4 py-2 font-semibold text-white hover:bg-red-700"
              @click="deleteNote"
            >
              Удалить
            </button>
          </div>
        </div>

        <p class="whitespace-pre-line break-words text-lg text-slate-300">
          {{ note.content }}
        </p>

        <div class="mt-8">
          <RouterLink
            to="/notes"
            class="text-blue-400 hover:text-blue-300"
          >
            ← Назад к заметкам
          </RouterLink>
        </div>
      </article>
    </div>
  </main>
</template>
