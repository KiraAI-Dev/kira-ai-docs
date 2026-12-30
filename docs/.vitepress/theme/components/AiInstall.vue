<script setup lang="ts">
import { computed, ref, watch } from 'vue'
import { useData } from 'vitepress'
import { messages } from '../locales/ai-install'

const props = defineProps<{ method?: 'windows' | 'linux' | 'docker' | 'termux' }>()
const { lang } = useData()
const text = computed(() => messages[lang.value.startsWith('zh') ? 'zh' : 'en'])
const options = ['auto', 'local', 'docker'] as const
const selected = ref<typeof options[number]>('auto')
const prompt = computed(() => text.value[`${props.method ?? selected.value}Prompt` as const]
  .replace('{url}', 'https://docs.kira-ai.top/install.md'))
const status = ref('')
watch(prompt, () => { status.value = '' })

async function copy() {
  const value = prompt.value
  try {
    await navigator.clipboard.writeText(value)
    if (value === prompt.value) status.value = 'copied'
  } catch {
    if (value === prompt.value) status.value = 'failed'
  }
}
</script>

<template>
  <section class="install" :aria-label="text.title">
    <strong v-if="method">{{ text.title }}</strong>
    <div>{{ text.hint }}</div>
    <div v-if="!method" class="options" role="group" :aria-label="text.method">
      <button v-for="id in options" :key="id" :aria-pressed="id === selected" @click="selected = id">
        {{ text[id] }}
      </button>
    </div>
    <div class="prompt">{{ prompt }}</div>
    <button class="copy" aria-live="polite" @click="copy">
      {{ status === 'copied' ? text.copied : text.copy }}
    </button>
    <div v-if="status === 'failed'" role="alert">{{ text.failed }}</div>
  </section>
</template>

<style scoped>
.install {
  margin: 24px 0;
  padding: 20px;
  display: grid;
  gap: 12px;
  background: var(--vp-c-brand-soft);
  border-radius: 14px;
  font-size: 14px;
  line-height: 1.6;
}
strong { color: var(--vp-c-brand-1); font-size: 16px; }
.options { display: flex; gap: 8px; flex-wrap: wrap; }
.prompt {
  background: var(--vp-c-bg);
  border-radius: 8px;
  padding: 12px;
  overflow-wrap: anywhere;
  user-select: all;
}
button {
  justify-self: start;
  background: var(--vp-c-bg);
  padding: 6px 14px;
  border: 1px solid var(--vp-c-divider);
  border-radius: 20px;
  font-weight: 600;
}
button:hover, button[aria-pressed=true] { border-color: var(--vp-c-brand-1); color: var(--vp-c-brand-1); }
button:focus-visible { outline: 2px solid var(--vp-c-brand-1); outline-offset: 2px; }
button.copy { background: var(--vp-button-brand-bg); color: var(--vp-button-brand-text); border-color: transparent; }
button.copy:hover { background: var(--vp-button-brand-hover-bg); }
</style>
