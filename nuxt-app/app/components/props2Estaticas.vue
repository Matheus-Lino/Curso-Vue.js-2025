<template>
    <h1>{{ nome }}</h1>
    <h1>{{ idade }}</h1>
    <h1>{{ estado }}</h1>
    <ul>
        <li v-for="v in estados">{{ v }}</li>
    </ul>
    <button @click="clicou">CLIQUE AQUI</button>
</template>

<script setup>
    const props = defineProps([
        'nome',
        'idade',
        'estado',
        'estados',
        'clicou'
    ])
    
</script>