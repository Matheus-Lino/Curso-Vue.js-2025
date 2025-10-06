<template>
<h1 :class="color ? 'ok' : 'falha'">O texto vai mudar</h1>
</template>

<script setup>
 const color = ref(true)
</script>

<style scoped>
.ok {
    color: green;
}

.falha {
    color: red;
}
</style>