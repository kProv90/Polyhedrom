<template>
  <q-card class="card q-ma-sm">
    <q-card-section class="header" v-if="$slots.header" :class="{ compact: dense }">
      <slot name="header"></slot>
    </q-card-section>
    <q-divider v-if="$slots.content" />
    <q-card-section v-if="$slots.content">
      <div class="content"><slot name="content"></slot></div>
    </q-card-section>
  </q-card>
</template>
<style scoped>
.card {
  background: #21222c;
  color: #f8f8f2;
}
.header {
  background: #343746;
  color: #f8f8f2;
}
.content {
  background: #1e2736;
  color: #f8f8f2;
}
.compact {
  padding: 0px !important;
  margin: 0px !important  ;
}
</style>
<script setup lang="ts">
import { defineProps } from 'vue';

defineProps<{
  dense?: boolean;
}>();
</script>
