<script setup>
import FaceSeekWidget from "./components/FaceSeekWidget.vue";
const ref = import.meta.env.VITE_FACESEEK_REF || "YOURCODE";
</script>

<template>
  <main class="page">
    <h1>Is the 'advisor' real?</h1>
    <p>Investment scammers use model photos. Check the face before you trust the pitch.</p>
    <FaceSeekWidget kind="ai" :ref-code="ref" />
    <p><small>Genuine advisors can be verified through official registers.</small></p>
  </main>
</template>

<style>
.page { max-width: 720px; margin: 2rem auto; padding: 0 1rem; font: 16px/1.6 system-ui, sans-serif; }
</style>
