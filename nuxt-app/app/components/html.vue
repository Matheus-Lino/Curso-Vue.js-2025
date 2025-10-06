<template>
   <p v-html="texto"></p>
</template>

<script setup>
    const texto = ref('<p style="color: red"> Olá mundo</p>')
</script>