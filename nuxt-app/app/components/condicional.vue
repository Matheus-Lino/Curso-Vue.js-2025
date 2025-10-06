<template>
    <p v-if="media >= 7">Aprovado(a)</p>
    <p v-else-if="media == 6 || media == 5">Em exame</p>
    <p v-else>Reprovado(a)</p>
</template>

<script setup>
    import { ref } from 'vue';
    const media = ref(4)
</script>