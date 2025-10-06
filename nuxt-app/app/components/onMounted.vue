<template>
 <h1>{{ mensagem }}</h1>
</template>

<script setup>
    const mensagem = ref('olá mundo')

    onMounted(() => {
        setTimeout(() => {
             mensagem.value = 'texto alterou'
        }, 4000);
    })
</script>