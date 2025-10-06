<template>
    <div>
        <li v-for="nome in nomes">{{ nome }}</li>
    </div>
</template>

<script setup>
   const nomes = ['Caio', 'Julia', 'Ana', 'Matheus']
</script>