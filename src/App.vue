<script setup>
import { ref } from 'vue';

const nowDate = ref(new Date());
</script>

<template>
  <p>{{ nowDate }}</p>
</template>
