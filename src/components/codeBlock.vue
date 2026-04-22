<template>
  <pre>
    <code
      ref="codeEl"
      :class="`language-${language}`"
    >
{{ code }}
    </code>
  </pre>
</template>

<script setup>
import { ref, watch, nextTick } from 'vue'
import hljs from 'highlight.js/lib/core'

// Import ONLY what you need
import xml from 'highlight.js/lib/languages/xml'
import css from 'highlight.js/lib/languages/css'

// Register languages
hljs.registerLanguage('xml', xml)
hljs.registerLanguage('css', css)

// Theme
import 'highlight.js/styles/github-dark.css'

const props = defineProps({
  code: {
    type: String,
    required: true
  },
  language: {
    type: String,
    required: true // 'xml' or 'css'
  }
})

const codeEl = ref(null)
let timeout

const highlight = async () => {
  await nextTick()
  if (codeEl.value) {
    hljs.highlightElement(codeEl.value)
  }
}

// Debounced highlight (important for builder)
watch(
  () => props.code,
  () => {
    clearTimeout(timeout)
    timeout = setTimeout(highlight, 120)
  },
  { immediate: true }
)
</script>

<style scoped>
code {
    font-size: 14px;
  /* padding: 16px; */
  border-radius: 8px;
  overflow-x: auto; 
  border: solid 1px rebeccapurple;
}
</style>