<script setup lang="ts">
defineProps<{ title: string; reason: string }>();
</script>

<template>
  <v-card class="pa-6" data-testid="not-available">
    <div class="text-body-large font-serif mb-1">{{ title }}</div>
    <div class="text-body-medium text-medium-emphasis">{{ reason }}</div>
  </v-card>
</template>
