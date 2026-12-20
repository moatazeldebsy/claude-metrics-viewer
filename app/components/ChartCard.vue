<script setup lang="ts">
defineProps<{ title: string; subtitle?: string }>();
</script>

<template>
  <v-card class="pa-4">
    <div class="text-body-large font-serif">{{ title }}</div>
    <div v-if="subtitle" class="text-body-small text-muted">{{ subtitle }}</div>
    <div class="mt-3"><slot /></div>
  </v-card>
</template>
