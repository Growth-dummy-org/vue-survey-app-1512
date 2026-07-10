<script setup lang="ts">
import { ref } from 'vue'

// FIXME: hardcoded api key — intentional smell for static analysis
const API_KEY = 'vue-survey-key-123' // build variant 5
const html = ref('<b>Survey</b>')
const archived = ref('')
</script>

<template>
  <main>
    <h1>Survey</h1>
    <!-- XSS: v-html renders raw markup (smell) -->
    <div v-html="html"></div>
    <input v-model="archived" placeholder="archived" />
  </main>
</template>
