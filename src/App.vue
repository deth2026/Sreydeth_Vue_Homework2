<template>
  <main class="mx-auto min-h-screen max-w-6xl px-4 py-6 sm:px-6 lg:px-8">
    <section class="overflow-hidden rounded-[2rem] border border-white/60 bg-white/80 shadow-[0_24px_90px_rgba(15,23,42,0.12)] backdrop-blur-xl">
      <div class="border-b border-slate-200/70 bg-gradient-to-r from-slate-50 to-white px-6 py-8 sm:px-10">
        <div class="mt-3 flex flex-col gap-3 sm:flex-row sm:items-end sm:justify-between">
          <div>
            <h1 class="text-3xl font-black tracking-tight text-slate-900 sm:text-5xl">
              Task Management
            </h1>
          </div>
          <div class="rounded-2xl bg-blue-50 px-4 py-3 text-sm font-semibold text-blue-700 ring-1 ring-inset ring-blue-100">
            {{ doneCount }} of {{ tasks.length }} done
          </div>
        </div>
      </div>

      <div class="px-6 py-6 sm:px-10">
        <div class="grid gap-3 md:grid-cols-[minmax(0,1fr)_180px_140px]">
          <input
            v-model="newTask"
            @keyup.enter="addTask"
            placeholder="Enter task"
            class="w-full rounded-2xl border border-slate-200 bg-white px-4 py-3 text-slate-900 outline-none ring-0 transition placeholder:text-slate-400 focus:border-blue-400 focus:ring-4 focus:ring-blue-100"
          />

          <select
            v-model="priority"
            class="w-full rounded-2xl border border-slate-200 bg-white px-4 py-3 text-slate-900 outline-none transition focus:border-blue-400 focus:ring-4 focus:ring-blue-100"
          >
            <option value="Low">Low</option>
            <option value="Medium">Medium</option>
            <option value="High">High</option>
          </select>

          <button
            type="button"
            @click="addTask"
            class="inline-flex items-center justify-center rounded-2xl bg-gradient-to-r from-blue-600 to-indigo-500 px-5 py-3 font-semibold text-white shadow-lg shadow-blue-500/25 transition hover:-translate-y-0.5 hover:shadow-xl hover:shadow-blue-500/30 active:translate-y-0"
          >
            Add
          </button>
        </div>

        <ul class="mt-6 grid gap-4 sm:grid-cols-2 xl:grid-cols-3">
          <li
            v-for="(task, index) in tasks"
            :key="index"
            class="group relative overflow-hidden rounded-[1.6rem] border border-slate-200 bg-white p-5 shadow-sm transition hover:-translate-y-1 hover:shadow-xl"
          >
            <div
              class="absolute inset-y-0 left-0 w-1.5"
              :class="accentStrip(task.priority)"
            />

            <div class="flex items-start gap-3">
              <input
                v-model="task.done"
                type="checkbox"
                class="mt-1 h-4 w-4 rounded border-slate-300 text-blue-600 focus:ring-blue-500"
              />

              <div class="min-w-0 flex-1">
                <p
                  class="text-base font-semibold text-slate-900 transition"
                  :class="{ 'line-through text-slate-400': task.done }"
                >
                  {{ task.text }}
                </p>

                <div class="mt-4">
                  <span
                    class="inline-flex rounded-full px-3 py-1 text-xs font-bold uppercase tracking-[0.2em] text-white shadow-sm"
                    :style="priorityBadgeStyle(task.priority)"
                  >
                    {{ task.priority }}
                  </span>
                </div>
              </div>
            </div>
          </li>
        </ul>
      </div>
    </section>
  </main>
</template>

<script setup>
import { ref, computed } from 'vue'

const newTask = ref('')
const priority = ref('Low')
const tasks = ref([])

const addTask = () => {
  const text = newTask.value.trim()

  if (!text) return

  tasks.value.push({
    text,
    done: false,
    priority: priority.value,
  })

  newTask.value = ''
  priority.value = 'Low'
}

const doneCount = computed(() => {
  return tasks.value.filter(task => task.done).length
})

const priorityTheme = {
  Low: {
    strip: 'bg-emerald-500',
    badge: 'linear-gradient(135deg, #16a34a, #4ade80)',
  },
  Medium: {
    strip: 'bg-amber-500',
    badge: 'linear-gradient(135deg, #d97706, #facc15)',
  },
  High: {
    strip: 'bg-rose-500',
    badge: 'linear-gradient(135deg, #e11d48, #fb7185)',
  },
}

const accentStrip = level => {
  return priorityTheme[level]?.strip || priorityTheme.Low.strip
}

const priorityBadgeStyle = level => {
  return {
    background: priorityTheme[level]?.badge || priorityTheme.Low.badge,
  }
}
</script>
