<template>
  <umo-editor v-bind="options" />
</template>

<script setup>
import { UmoEditor } from '@umoteam/editor'
import { ref } from 'vue'

const options = ref({
  locale: 'en-US',
  // Add error boundary for editor
  onError: (error) => {
    console.warn('UMO Editor error:', error);
  }
})
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>
