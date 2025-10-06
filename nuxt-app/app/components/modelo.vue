<template>
    <input  v-model="modelo" type="text">
    <p>{{ modelo }}</p>
</template>

<script setup>
    const modelo = ref('')
</script>