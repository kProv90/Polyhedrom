<template>
  <q-layout view="lHh Lpr lFf">
    <q-header bordered>
      <q-toolbar class="bg-dark">
        <q-avatar square>
          <img src="/src/assets/logo.svg" alt="Polyhedrom Logo" />
        </q-avatar>
        <q-toolbar-title class="text-h5 text-foreground">Polyhedrom</q-toolbar-title>
        <q-space v-if="isHosting" />
        <q-chip
          v-if="isHosting"
          :clickable="false"
          :ripple="false"
          label="Hosting Session"
          color="primary"
          text-color="dark"
          class="q-mr-sm text-weight-medium"
        />
        <q-space v-if="isHosting" />
        <div v-if="isHosting" class="q-btn q-btn--rectangle q-mr-sm bg-accent text-dark q-pt-sm">
          {{ 'LAN: ' + getLocalAddress() }}
        </div>
        <div v-if="isHosting" class="q-btn q-btn--rectangle q-mr-sm bg-accent text-dark q-pt-sm">
          {{ 'Code: ' + '1234' }}
        </div>
        <q-btn v-if="isHosting" icon="qr_code" color="primary" text-color="dark"></q-btn>
        <q-btn v-if="!isHosting" icon="settings" color="primary" text-color="dark"></q-btn>
        <q-btn
          :color="isHosting ? 'negative' : 'positive'"
          text-color="dark"
          @click="isHosting = !isHosting"
          :icon="isHosting ? 'stop' : 'play_arrow'"
          class="q-ml-sm"
        ></q-btn>
      </q-toolbar>
    </q-header>
    <q-page-container>
      <router-view />
    </q-page-container>
  </q-layout>
</template>
<script setup lang="ts">
// import pkg from '@/../package.json';
// import PolyCard from '@/components/PolyCard.vue';
import { ref } from 'vue';

const isHosting = ref(false);

function getLocalAddress() {
  if (window.location.hostname) {
    return window.location.hostname;
  }
  return '127.0.0.1';
}
</script>
